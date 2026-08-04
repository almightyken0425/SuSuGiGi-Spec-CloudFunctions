# IAP 驗證邏輯規格: IapVerificationLogic

## 目的

- 提供購買後向 Apple 對帳並登記授權狀態的伺服器端入口
- 提供接收 App Store Server Notifications 並更新授權紀錄的入口
- 授權真相在 StoreKit，client 不讀取 Entitlement
- 本邏輯為登記語意，Entitlement 供資料分析維度

---

## verifyTransaction 驗證購買交易

- client 購買後登記呼叫，傳入 Apple 簽章交易，由伺服器對帳並寫入授權紀錄
- client 呼叫為 fire-and-forget，失敗不擋購買生效、不重試
- **性質:**
  - 非同步執行，需處理簽章驗證失敗與 Apple 服務錯誤
- **執行:**
  - **IF** 請求未通過 App Check 驗證:
    - 拒絕請求；此驗證由 Firebase 平台於進入本邏輯前執行
  - **IF** 呼叫者未登入:
    - 拒絕請求
  - **ELSE:**
    - 取呼叫者的 Auth UID
    - 驗證傳入交易的 Apple 簽章，取得解碼後交易
    - 取該交易的原始交易編號
    - **IF** 交易缺原始交易編號:
      - 拒絕請求，不寫入授權
    - 並行查該 UID 的 AccountDeletion 墓碑與 Auth 帳號是否存在
    - **IF** 墓碑存在 或 Auth 帳號已不存在:
      - 拒絕請求，不歸戶、不寫入授權
    - 向 Apple 查詢該交易對應的訂閱狀態
    - **IF** 查無該交易對應的訂閱狀態:
      - 拒絕請求，不歸戶、不寫入授權
    - **ELSE:**
      - 依 deriveEntitlement 推定要寫入的授權
      - 以原始交易編號向 TransactionIndex 登記歸戶，最後寫入者得該交易
      - 依 writeEntitlement 將授權寫入該 UID 的 Entitlement
- **回傳:**
  - 成功時回傳寫入後的訂閱等級與到期日
  - 交易缺原始交易編號、或查無訂閱狀態時，回報對應拒絕
- **理由:**
  - App Check 驗證請求來自合法 app 實例，阻擋偽造 client 直呼付費入口；handleStoreNotification 呼叫者為 Apple 伺服器不套此驗證，來源合法性由 Apple 簽章驗證承擔
  - 授權真相在 StoreKit、跟 Apple ID 走，本邏輯不做綁定拒絕；資料清除重生後的新 UID 補驗即改寫歸戶，通知路由跟著走
  - 帳號存在檢查為資料清除的競態防護：刪除後既發憑證最長仍有效一小時，放行會重寫剛刪除的授權紀錄
  - 墓碑另擋清除進行中：資料先刪、Auth 帳號最後刪，該窗內帳號仍存在，唯墓碑擋得住
  - 此處先擋是為了不讓已刪 UID 改寫通知路由；授權寫入本身另有 writeEntitlement 的交易級墓碑閘門兜底
  - 歸戶在對帳通過後才登記，失敗呼叫不改寫通知路由
  - 歸戶先於授權寫入，使 handleStoreNotification 的退款與撤銷永遠找得到歸戶對象
  - 查無對應訂閱狀態時無法確認訂閱事實，拒絕寫入、不歸戶，不臆測為有效訂閱

---

## handleStoreNotification 處理 App Store Server Notifications

- 接收 Apple 主動推送的訂閱狀態通知，更新對應使用者的授權
- **性質:**
  - 非同步執行，需驗證來源簽章
- **執行:**
  - 驗證通知的 Apple 簽章，取得解碼後通知與其中交易
  - 以原始交易編號查 TransactionIndex 取得對應 UID
  - **IF** 查無對應 UID:
    - **IF** 該原始交易編號存在於 AccountDeletion 墓碑:
      - 確認收訖並結束；歸戶已隨資料清除釋出，待未來身分重新登記
    - **ELSE:**
      - 回報稍後重試，待 client 補上歸戶
  - **ELSE:**
    - 向 Apple 查詢該交易對應的最新訂閱狀態
    - **IF** 查無該交易對應的訂閱狀態 且 通知非退款或撤銷:
      - 結束，不更新
    - **ELSE:**
      - 依 deriveEntitlement 推定要寫入的授權
      - 依 writeEntitlement 更新該 UID 的 Entitlement
- **理由:**
  - 通知不帶使用者識別，靠 TransactionIndex 歸戶
  - 退款、撤銷、續訂、寬限期皆經同一路徑重算授權
  - 查無對應訂閱狀態時，退款或撤銷仍依旗標重算降級；其餘狀態不確定則不更新，避免拿無關訂閱誤降已付費使用者
  - 歸戶已隨資料清除釋出的通知須確認收訖，否則 Apple 對每則通知重送數日、全數空轉

---

## deriveEntitlement 推定授權狀態

- 由 Apple 訂閱狀態推定要寫入的訂閱等級、到期日與授權狀態
- **性質:**
  - 純計算，不觸發網路或儲存
- **執行:**
  - 依產品識別碼對應訂閱等級
  - **IF** 訂閱已退款或撤銷:
    - **回傳:** 等級 LEVEL_0，狀態 refunded 或 revoked
  - **IF** 訂閱在有效期內或寬限期內:
    - **回傳:** 對應訂閱等級，狀態 active 或 grace_period，附到期日
  - **ELSE:**
    - **回傳:** 等級 LEVEL_0，狀態 expired
- **理由:**
  - 寬限期內 Apple 仍視為訂閱中，維持付費等級避免誤降已付費使用者
  - 退款與撤銷即時降為 LEVEL_0

---

## writeEntitlement 寫入授權

- 將推定後的授權寫入該 UID 的 Entitlement，守亂序覆寫防護與資料清除閘門
- 所有授權寫入的必經之路，故資料清除閘門落在此處而非各呼叫端
- **性質:**
  - 非同步執行，讀後寫須具單一性，避免併發競態
- **輸入:**
  - 推定後的授權、收據環境、原始交易編號、本次事件的 Apple 簽章時間
- **執行:**
  - 於寫入交易內讀取該 UID 的 AccountDeletion 墓碑
  - **IF** 墓碑存在:
    - 不寫入，回報未寫入
  - 讀取該 UID 已存的 Entitlement
  - **IF** 本次事件的 Apple 簽章時間早於已存的 apple_signed_date:
    - 略過寫入，保留較新狀態
  - **ELSE:**
    - 寫入授權；本次 Apple 簽章時間已知時一併記入 apple_signed_date
- **理由:**
  - App Store Server Notifications 可能亂序到達，以 Apple 簽章時間為序，較舊事件晚到不得覆寫較新授權
  - 簽章時間無從取得時不寫 apple_signed_date，避免抹除既有排序鍵而失去防護
  - 資料清除閘門與寫入同屬一個交易，擋掉檢查通過後、寫入前被刪除流程插隊而復活授權的競態
  - 閘門落在共用寫入點，日後新增的授權寫入路徑不必各自記得防護
