# CLAUDE.md

本 repo 為 SuSuGiGi 產品的 **Module Spec git**，module_id 為 `no3_cloud_functions`，承載 Cloud Functions 後端的行為規格。

後端職責：IAP 收據驗證、App Store Server Notifications 處理、寫 entitlement 進 Firestore 供分析維度、帳號刪除。

## 多層 git 配對

- **頂層 Product git：**
    - 位於 `../../`
    - 管理決策框架的上游各層
- **對側 Module Design git：**
    - 尚無
    - 後端無 UI，無設計工件
- **本 Module Spec git：**
    - 即本 repo
    - 位於 Product git 的 `no3_product_specs/no3_cloud_functions/`
- **對側 Module Impl git：**
    - 位於 Product git 的 `no5_product_development/no3_cloud_functions/`
    - Node.js 與 TypeScript 的 Firebase Cloud Functions

完整路徑與配對表由 `decision_framework_router` skill 的 `products_registry.md` 維護。

配對 commit 使用相同 subject 與 body，branch 名稱逐字一致。

---

## 撰寫規範

本 module 無 UI，規格以 Logic 層為主、Model 層視需要。

- Logic 層位於 `no3_logics/`，套用 `spec_writer` 的 logic 政策
- Model 層位於 `no1_data_models/`，套用 `spec_writer` 的 model 政策，承載寫進 Firestore 的 entitlement 文件形狀
- 無 View 層，後端無畫面
- 所有 .md 額外套用 `universal_writing_linter` 通用政策

修改前先 consult `decision_framework_router` skill 的上游 review 四問。

---

## 對側 git 對應路徑

Spec 變動時須檢查對應的 Impl 實作與上游 Product Map。本 module 無 Design 對側。

### Impl git 對側

- 邏輯對應：`no3_logics/<X>.md` 對應 Impl 的 `functions/src/`，承載收據驗證、ASSN webhook、entitlement 寫入、帳號刪除
- 資料模型對應：`no1_data_models/<X>.md` 對應寫進 Cloud Firestore 的 entitlement 文件形狀，以 uid 為 key

### 上游 Product git

- Product Map 對應：`../../no2_product_planning/no2_product_map/firebase/cloud_functions.md`
- 需求層：`../../no2_product_planning/no1_requirements/`，牽涉新問題時補條目

---

## 術語規範

本 module 特有詞彙延續頂層 Product git 與 `no2_accounting_app` 既有定義。

- 付費等級使用 `LEVEL_0`、`LEVEL_1`、`LEVEL_2`、`LEVEL_3`、`LEVEL_B` 形式
- LEVEL 的商業定義由頂層 Product git 的 `no1_product_initiation/no3_business_model.md` 承載
- entitlement 概念延續 `no2_accounting_app` 的 PremiumLogic，後端驗證後寫 entitlement 供分析維度，client 不讀取
