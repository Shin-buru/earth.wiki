```mermaid
graph TD
    %% 申請フェーズ
    Start["マスタ登録・変更・削除申請"] --> Application["Web画面 / クラウド契約連携"]
    Application --> WF{"承認ワークフロー"}
    
    %% ワークフロー判定
    WF -- "否認/差戻し" --> Application
    WF -- "承認" --> MasterUpdate["統合マスタDB更新"]

    %% 統合マスタ内部処理
    subgraph IntegratedMaster ["統合マスタ管理基盤"]
        MasterUpdate --> Versioning["履歴・バージョン管理"]
        MasterUpdate --> TenantMgmt["テナントIDによるデータ隔離"]
        MasterUpdate --> ReadingTable["システム間読替表の更新"]
    end

    %% 同期判定
    ReadingTable --> SyncJudge{"連携方式の判定"}

    %% 自動連携
    subgraph AutoSync ["自動連携 - 保存後1秒以内"]
        SyncJudge -- "API連携" --> TargetSystems["対向システムへ自動反映"]
        TargetSystems --> SFDC["Salesforce"]
        TargetSystems --> Earth["業務システム Earth"]
        TargetSystems --> Biz["基幹システム Biz"]
        TargetSystems --> Others["FTC / クラウド契約管理 等"]
    end

    %% 手動・タスク連携
    subgraph TaskMgmt ["BPMS連携・手動更新"]
        SyncJudge -- "手動設定" --> BPMS["BPMSタスク起票"]
        BPMS --> ManualUpdate["担当者による各マスタ手動更新"]
        ManualUpdate --> Feedback["統合マスタへのフィードバック"]
        Feedback --> ReadingTable
    end

    %% 外部出力
    IntegratedMaster --> CSVDef["CSV出力定義 / スケジュール"]
    CSVDef --> CSVExport["定期CSV出力"]
    CSVExport --> GoogleDrive["外部ストレージ / 分析ツール"]

    %% 監査
    TargetSystems --> DiffCheck["登録差分チェック"]
    ManualUpdate --> DiffCheck
    DiffCheck -- "差分あり" --> BPMS
```