# Cloud Functions 規格指令

- 本 repo 是 Module Spec git。
- module id 是 `no3_cloud_functions`。
- 本 repo 承載後端行為規格。
- 本 module 沒有 Design 對側。

## 規格政策

- 修改前使用 `decision_framework_router`。
- 規格修改必須使用 `spec_writer`。
- Markdown 必須使用 `universal_writing_linter`。
- Logic 位於 `no3_logics`。
- Model 位於 `no1_data_models`。
- 本 module 不建立 View 規格。
- 不把實作細節寫入 Spec。

## 多層配對

- Logic 對應 `functions/src`。
- Model 對應 entitlement 文件。
- Impl 位於同 module 實作 git。
- Product Map 對應 cloud functions。
- 需求根因由 Product git 仲裁。
- 跨層分支必須逐字一致。
- 配對 commit 使用相同內容。

## 產品術語

- 付費等級沿用產品定義。
- entitlement 延續 App 概念。
- 後端驗證後寫入 Firestore。

## 指令檔維護

- `AGENTS.md` 是規則單一真相。
- `CLAUDE.md` 僅保留相容入口。
- 不在相容入口複製規則。
