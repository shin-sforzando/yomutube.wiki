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
        01[WBS<br>担当: 鈴木]
    end

    YomuTube --- Back-End
    YomuTube --- Front-End
    YomuTube --- Documentation
```
