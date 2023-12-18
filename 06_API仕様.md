## API仕様

### YouTube Data API v3

See. [YouTubeDataV3.yaml](https://github.com/shin-sforzando/yomutube/blob/main/api/YouTubeDataV3.yaml)

#### Quotaについて

YouTube Data APIは[公式ガイド](https://developers.google.com/youtube/v3/guides/quota_and_compliance_audits)によると、デフォルトで `10,000 unit/day` の割り当てがあり、呼び出すAPIによって消費量が異なる。

YomuTubeでは、下記のAPIを呼び出している。

- Popular Videosの一覧取得: `1 unit`

各動画から字幕リストを取得(`10 unit`)と字幕ファイルのダウンロード(`200 unit`)は[youtube-transcript-api](https://pypi.org/project/youtube-transcript-api/)で実行されているため、割り当てを消費しない認識。

### Vertex AI

Googleが開発したPaLM2を要約生成に使用。
LangChainから使用しているため、API設計はなし。
基本的には `gemini-pro` を使用するが、入力文字数制限が緩い `text-bison-32k` も選択できるようになっている。

#### gemini-pro

最大 `60回/min.` の呼び出し制限あり。

[プレスリリース](https://blog.google/technology/ai/gemini-api-developers-cloud/)によると2024年初頭までは無償、以降は入力文字数1,000文字につき `$0.00025` 、出力文字数1,000文字につき、 `$0.0005` の従量課金。

有償後、仮に「10,000文字を入力して2,000文字の要約」を得た場合、 `$0.0035` (= **0.5円**（1 USD=142.28円として）)となる。

#### text-bison-32k

最大 `5回/min.` の呼び出し制限あり。

[公式ドキュメント](https://cloud.google.com/vertex-ai/docs/generative-ai/pricing)によれば、入力文字数1,000文字につき `$0.0005` 、出力文字数1,000文字につき `$0.0005` なので、仮に「10,000文字を入力して2,000文字の要約」を得た場合は `$0.006` (= **0.85円**（1 USD=142.28円として）)となる。
