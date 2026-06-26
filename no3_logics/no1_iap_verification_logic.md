# IAP 驗證邏輯規格: IapVerificationLogic

## 目的

- 提供購買後向 Apple 對帳並寫入授權狀態的伺服器端入口
- 提供接收 App Store Server Notifications 並更新授權狀態的入口
- 授權真相來源為伺服器驗證結果，client 僅讀取 Entitlement

---

## verifyTransaction 驗證購買交易

- client 購買後呼叫，傳入 Apple 簽章交易，由伺服器對帳並寫入授權
- **性質:**
  - 非同步執行，需處理簽章驗證失敗與 Apple 服務錯誤
- **執行:**
  - **IF** 呼叫者未登入:
    - 拒絕請求
  - **ELSE:**
    - 取呼叫者的 Auth UID
    - 驗證傳入交易的 Apple 簽章，取得解碼後交易
    - 向 Apple 查詢該交易對應的訂閱狀態
    - 依 deriveEntitlement 推定要寫入的授權
    - 將授權寫入該 UID 的 Entitlement
    - 以原始交易編號寫入 TransactionIndex，對應該 UID
- **回傳:**
  - 寫入後的訂閱等級與到期日

---

## handleStoreNotification 處理 App Store Server Notifications

- 接收 Apple 主動推送的訂閱狀態通知，更新對應使用者的授權
- **性質:**
  - 非同步執行，需驗證來源簽章
- **執行:**
  - 驗證通知的 Apple 簽章，取得解碼後通知與其中交易
  - 以原始交易編號查 TransactionIndex 取得對應 UID
  - **IF** 查無對應 UID:
    - 結束，不更新
  - **ELSE:**
    - 向 Apple 查詢該交易對應的最新訂閱狀態
    - 依 deriveEntitlement 推定要寫入的授權
    - 更新該 UID 的 Entitlement
- **理由:**
  - 通知不帶使用者識別，靠 TransactionIndex 歸戶
  - 退款、撤銷、續訂、寬限期皆經同一路徑重算授權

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
