## 体制表

```mermaid
graph TB

subgraph PM [Project Management]
  TechLead([開発責任<br>担当: 鈴木])
  ResourceManagement([人員管理<br>担当: 鈴木])
  ScheduleManagement([スケジュール管理<br>担当: 鈴木])
  BudgetManagement([予算管理<br>担当: 鈴木])
  DocumentManagement([文書管理<br>担当: 鈴木])
  OperationManagement([運用管理<br>担当: 鈴木])
  QC([品質管理<br>担当: 鈴木])

  subgraph Development
    subgraph Front-End
      Flutter --- Web[Web<br>担当: 鈴木]
    end

    subgraph Back-End
      subgraph GCP
        CloudFunctions[CloudFunctions<br>担当: 鈴木]
        subgraph Firebase
          Hosting[Hosting<br>担当: 鈴木]
          Firestore[(Firestore<br>担当: 鈴木)]
          Crashlytics[Crashlytics<br>担当: 鈴木]
          Analytics[Analytics<br>担当: 鈴木]
        end
      end
      
      Pulumi[Pulumi<br>担当: 鈴木] --- GCP
    end
  end

  subgraph QA [Quality Assurance]
    TestDesign([テスト設計<br>担当: 鈴木]) --- CI/CD --- TestReport([テスト報告<br>担当: 鈴木])

    subgraph CI/CD
      GitHubActions[GitHub Actions<br>担当: 鈴木]
    end
  end

  TechLead === Development
  TechLead --- ResourceManagement
  TechLead --- ScheduleManagement
  TechLead --- BudgetManagement
  TechLead --- DocumentManagement
  TechLead --- QC === QA
  TechLead --- OperationManagement
end

subgraph Documents
  01_WBS
  02_システム概要
  03_ユーザーストーリー
  04_開発要件一覧
  05_システム構成
  06_API仕様
  07_DB設計
  08_画面設計
  09_ソースコード解説
  10_テスト設計
  11_テスト報告
  12_運用マニュアル
end

%% Links
DocumentManagement --- Documents
ResourceManagement -.-> 01_WBS
Development -.-> 02_システム概要
Development -.-> 03_ユーザーストーリー
Development -.-> 04_開発要件一覧
Pulumi -.-> 05_システム構成
CloudFunctions -.-> 06_API仕様
Firestore -.-> 07_DB設計
Web -.-> 08_画面設計
Development -.-> 09_ソースコード解説
TestDesign -.-> 10_テスト設計
TestReport -.-> 11_テスト報告
OperationManagement -.-> 12_運用マニュアル
```

## 工程表

```mermaid
gantt
  title 工程表
  dateFormat YYYY-MM-DD
  tickInterval 2week
  
  section 設計
    要件定義 :2023-09-01, 9d
    概要設計 :9d
    詳細設計 :12d
  section 開発
    環境構築 :2023-10-01, 9d
    バックエンド :18d
    フロントエンド :18d
  section テスト
    結合テスト :2023-11-15, 9d
    限定公開 :2023-12-01
    修正対応 :2023-12-15
  section 納品
    納品準備 :2023-12-15, 7d
    一般公開 :milestone, 2023-12-24
```
