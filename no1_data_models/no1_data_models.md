# 資料結構

## 使用者自訂資料結構

### 授權狀態 Entitlement

伺服器驗證後寫入的授權狀態，文件 id 為使用者的 Auth UID，client 唯讀。授權真相來源，取代純前端收據解析。帳號刪除時本文件一併刪除。

- **欄位:**
  - `tier`: Number - Not Null, 訂閱等級，LEVEL_0 為 0、LEVEL_1 為 1、後續層級遞增
  - `product_id`: String | Null - Nullable, 當前有效訂閱的產品識別碼
  - `expires_date`: Number | Null, Unix Timestamp ms - Nullable, 訂閱到期時間；Null 代表非續訂型無期限
  - `original_transaction_id`: String | Null - Nullable, Index, Apple 原始交易編號，續訂沿用同一值
  - `environment`: String - Not Null, 收據環境，Sandbox 或 Production
  - `status`: String - Not Null, 授權狀態，active、grace_period、billing_retry、expired、refunded、revoked 之一
  - `apple_signed_date`: Number | Null, Unix Timestamp ms - Nullable, Apple 對本次授權事件簽章的時間，作亂序覆寫防護的排序鍵；無從取得時為 Null
  - `updated_on`: Number, Unix Timestamp ms - Not Null, 伺服器最後更新此文件的時間

**與 no2_accounting_app PremiumContext 的關係**: client 讀取本文件判定授權落點。
- `tier` 對應 PremiumContext 的當前訂閱等級
- `expires_date` 對應離線授權快取的到期日
- client 僅讀，寫入權限限伺服器

### 交易反查索引 TransactionIndex

App Store Server Notifications 不帶 Auth UID，靠本索引以原始交易編號反查使用者。文件 id 為 Apple 原始交易編號。帳號刪除時歸戶於該使用者的條目一併刪除，原始交易編號釋出，可由未來帳號重新宣告歸戶。

- **欄位:**
  - `uid`: String, Auth UID - Foreign Key to Users, Not Null, Index, 對應的使用者
  - `updated_on`: Number, Unix Timestamp ms - Not Null, 最後更新時間

### 帳號刪除墓碑 AccountDeletion

帳號刪除起手寫入、永久保留的伺服器端紀錄，文件 id 為被刪使用者的 Auth UID，client 不可讀寫。三個用途：購買驗證於刪除窗與刪除後拒絕重寫授權；訂閱通知查無歸戶時據此確認歸戶已釋出、確認收訖；記錄撤銷已成功，重試不重打 Apple。

- **欄位:**
  - `requested_on`: Number, Unix Timestamp ms - Not Null, 刪除首次發起時間
  - `apple_revoked`: Boolean - Not Null, Apple 登入授權是否已撤銷成功
  - `original_transaction_id`: String | Null - Nullable, Index, 被刪帳號的原始交易編號，供通知比對與補網重試
  - `completed_on`: Number | Null, Unix Timestamp ms - Nullable, 刪除全程完成時間；Null 代表尚未完成

## 時間格式標準

- **儲存標準:**
  - 所有時間欄位以 Unix Timestamp ms 儲存
