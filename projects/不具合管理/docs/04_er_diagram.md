# 会社設備トラブル管理アプリ 関連図

## 初期構成

初期リリースでは、まず単体の「設備トラブル管理」アプリで運用する。設備マスタや業者マスタは、運用が安定してから別アプリ化する。

```mermaid
erDiagram
    EQUIPMENT_TROUBLE {
        number record_no "受付番号"
        string title "件名"
        date occurred_date "発生日"
        string location "拠点"
        string area "フロア・エリア"
        string equipment_category "設備カテゴリ"
        string equipment_name "設備名"
        string equipment_id "設備管理番号"
        string operating_status_at_occurrence "発生時稼働状態"
        date operation_required_date "稼働必要日"
        string trouble_detail "トラブル内容"
        string priority "優先度"
        string status "ステータス"
        user supervisor "担当上長"
        user responder "対応者"
        date due_date "対応予定日"
        string response_detail "対応内容"
        string responding_manufacturer "対応メーカー"
        string response_type "対応区分"
        string hold_reason "計画保留理由"
        date review_date "再確認日"
        string supervisor_comment "上長コメント・方針"
        date completed_date "作業完了日"
        datetime closed_at "クローズ日時"
        number cost "費用"
    }
```

## 将来拡張構成

設備や業者の件数が増えた場合は、設備マスタ、業者マスタ、定期点検管理アプリを分けて、ルックアップまたは関連レコード一覧で連携する。

```mermaid
erDiagram
    EQUIPMENT_MASTER ||--o{ EQUIPMENT_TROUBLE : "設備管理番号で参照"
    VENDOR_MASTER ||--o{ EQUIPMENT_TROUBLE : "業者名で参照"
    EQUIPMENT_MASTER ||--o{ PERIODIC_INSPECTION : "設備管理番号で参照"

    EQUIPMENT_MASTER {
        string equipment_id "設備管理番号"
        string equipment_name "設備名"
        string equipment_category "設備カテゴリ"
        string location "拠点"
        string area "設置場所"
        date installed_date "導入日"
        string owner_department "管理部署"
        string status "利用状態"
    }

    EQUIPMENT_TROUBLE {
        number record_no "受付番号"
        string equipment_id "設備管理番号"
        string title "件名"
        date occurred_date "発生日"
        string priority "優先度"
        string status "ステータス"
        user supervisor "担当上長"
        user responder "対応者"
        string response_type "対応区分"
        date operation_required_date "稼働必要日"
        string hold_reason "計画保留理由"
        date review_date "再確認日"
        string supervisor_comment "上長コメント・方針"
        date completed_date "作業完了日"
        datetime closed_at "クローズ日時"
        number cost "費用"
    }

    VENDOR_MASTER {
        string vendor_name "業者名"
        string category "対応カテゴリ"
        string contact_person "担当者"
        string phone "電話番号"
        string email "メール"
        string note "備考"
    }

    PERIODIC_INSPECTION {
        number record_no "点検番号"
        string equipment_id "設備管理番号"
        date inspection_date "点検日"
        string inspection_result "点検結果"
        date next_inspection_date "次回点検日"
    }
```

## アプリ間連携案

| アプリ | 役割 | 連携方法 |
| --- | --- | --- |
| 設備トラブル管理 | トラブル受付・対応履歴管理 | 中心アプリ |
| 設備マスタ | 設備名、設置場所、管理番号の管理 | 設備管理番号をルックアップ |
| 業者マスタ | 外部業者の連絡先管理 | 業者名をルックアップ |
| 定期点検管理 | 点検予定・結果管理 | 設備管理番号で関連レコード表示 |

## 関連レコード表示案

設備マスタを作成する場合、設備マスタ側に以下の関連レコード一覧を配置する。

| 関連レコード | 表示条件 | 表示項目 |
| --- | --- | --- |
| トラブル履歴 | 設備マスタ.設備管理番号 = 設備トラブル管理.設備管理番号 | 発生日、件名、優先度、ステータス、作業完了日、クローズ日時、費用 |
| 点検履歴 | 設備マスタ.設備管理番号 = 定期点検管理.設備管理番号 | 点検日、点検結果、次回点検日 |

## 設計方針

- 最初からアプリを分けすぎず、単体アプリで運用を始める
- 設備管理番号の運用が定着したら設備マスタを追加する
- 業者依頼が増えたら業者マスタを追加する
- 対応メーカーは初期はドロップダウンとし、連絡先、保証、保守契約、対応設備を管理する段階でマスタ化する
- 集計したい軸は、文字列ではなくドロップダウン項目にする
- 誤登録や重複は削除せず、上長が「対応不要」と判断して履歴を残す
