# WBS

```mermaid
graph TD
    subgraph Back-End
        Pulumi --- GCP[Google Cloud<br>担当: 鈴木]
        Pulumi --- Firebase[Firebase<br>担当: 鈴木] 
    end

    subgraph Front-End
        Flutter --- Web[Web<br>担当: 鈴木]
    end

    subgraph Documentation
        01[業務要件定義書<br>担当: 鈴木] --- 05[WBS<br>担当: 鈴木]
        01[業務要件定義書<br>担当: 鈴木] --- 03[機能要件定義書<br>担当: 鈴木]
        01[業務要件定義書<br>担当: 鈴木] --- 04[非機能要件定義書<br>担当: 鈴木]
        02[システム概要書<br>担当: 鈴木] --- 06[システム構成図<br>担当: 鈴木]
        06[システム構成図<br>担当: 鈴木] --- 07[画面設計書<br>担当: 鈴木]
        06[システム構成図<br>担当: 鈴木] --- 08[DB設計書<br>担当: 鈴木]
        06[システム構成図<br>担当: 鈴木] --- 09[IF定義書<br>担当: 鈴木]
        06[システム構成図<br>担当: 鈴木] --- 10[テスト設計書<br>担当: 鈴木] --- 11[テスト報告書<br>担当: 鈴木]
        06[システム構成図<br>担当: 鈴木] --- 12[ソースコード解説<br>担当: 鈴木] --- 13[運用マニュアル<br>担当: 鈴木]
    end

    YomuTube --- Back-End
    YomuTube --- Front-End
    YomuTube --- Documentation
```
