# 点検表管理 ドキュメント一覧

| 文書 | 内容 |
|---|---|
| [01_requirements.md](./01_requirements.md) | 背景、基本方針、対象範囲、機能要件、成功条件 |
| [02_app_design.md](./02_app_design.md) | 3アプリ構成、フィールド、キー、一覧・集計設計 |
| [03_process_and_permissions.md](./03_process_and_permissions.md) | ステータス、承認フロー、権限、例外、監査証跡 |
| [04_customine_design.md](./04_customine_design.md) | 一括提出、月次生成、振り分け、一括承認の処理設計 |
| [05_decisions_and_rollout.md](./05_decisions_and_rollout.md) | 未決事項、点検表棚卸し、導入手順、テスト観点 |

## 合意済みの基本方針

- 点検作業と点検表作成は従来どおりExcelおよび紙で行う
- Google Driveはひな形と作業中ファイルの保管に使用する
- kintoneは提出原本、承認記録、電子捺印済み確定版を管理する
- 利用者は複数ファイルをまとめて提出できる
- システム内部では1点検表を1レコードとして承認する
- 承認者は内容確認とkintone上の承認のみ行う
- 全承認完了後、捺印担当者が電子捺印済み確定版を登録する
- 月初に提出予定を生成し、未提出を含めて月次状況を管理する
