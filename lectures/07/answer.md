# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
# aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
デモ１
以下のメモからクライアントへのビジネスメールを作ってください

次回打ち合わせのセットしたい
来週木曜と金曜でどうか
前回話してた提案資料もってきてほしい



デモ２
gmailを操作したいです

以下を実行してください
1. Gmailから、本日届いた注文メールを探す。
2. 各社の商品・数量・希望納期を読み取る。
3. 社内の商品・在庫表（デスクトップにおいてあるエクセルファイル）と照合する。
4. 各社に何を返すべきか整理する。
5. 各メールへの返信下書きをGmailに保存する。


```

- STEP 4 の apply の最後の行：36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：ED75QB4DCZZ7B
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T13:32:58.943000+00:00 2026/12/07/[$LATEST]8b41e8ebe6b44c63b08ff52917e162c3 Using model: us.amazon.nova-lite-v1:0
2026-12-07T13:33:00.541000+00:00 2026/12/07/[$LATEST]8b41e8ebe6b44c63b08ff52917e162c3 Bedrock response: {"output": {"message": {"content": [{"text": "日本の首都は東京です。東京は日本政府の所在地であり、政治、経済、文化の中心地でもあります。東京は世界有数の大都市で、多様な文化、歴史的遺産、そして現代的な都市生活が特徴です。東京には皇居があり、そこに天皇が住んでいます。皇居は一般に公開されている部分もあり、多くの観光客が訪れます。また、東京は23の特別区に分かれていますが、広義では首都圏に含まれる近隣の県域も含んで言及されることが多いです。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 128, "totalTokens": 135, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T13:33:00.563000+00:00 2026/12/07/[$LATEST]8b41e8ebe6b44c63b08ff52917e162c3 REPORT RequestId: 0fdba8b3-ab2d-4156-868c-fd3bf39d55b2    Duration: 3450.90 ms    Billed Duration: 3804 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 352.93 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：  - 動作：12月7日22時32分（日本時間）に「日本の首都はどこですか？」と質問し、「日本の首都は東京です」と回答が返った。ログで、使用モデルは us.amazon.nova-lite-v1:0、入力7トークン、出力128トークン、Lambdaの実行時間は3450.90ミリ秒と確認した。
- 公開範囲：URLを知っている人はログイン画面を開ける。画面からの新規登録はできず、招待された利用者がログインすると質問を送れる。チャットAPIは、認証情報のないリクエストを拒否する。
- 構成：画面のファイルをS3に保存し、CloudFrontから配信する。利用者のログインはCognitoが担当する。ログイン後に質問を送ると、API Gatewayを通じてLambdaが呼ばれ、LambdaがAmazon BedrockのNova Liteに質問を送り、回答を画面に返す。実行ログはCloudWatch Logsに記録される。
- 月額試算：100人が1日10回、月20日質問すると仮定すると、月20,000回になる。今回のログでは1回あたり入力7トークン、出力128トークンだった。毎回同じ長さと仮定すると、月の入力は140,000トークン、出力は2,560,000トークンになる。100万トークンあたり入力0.06米ドル、出力0.24米ドルで計算すると、入力0.0084米ドル＋出力0.6144米ドルで、Bedrockの推論費用は月約0.62米ドルとなる（無料利用枠適用前）。
- AI ツールを使った箇所と、自分で確かめた範囲：AWSのログイン設定、Terraformのコマンドの意味、ログの読み方をChatGPTに質問した。コマンドは自分で実行し、planで追加予定だった36件がapplyで実際に作成されたことを確認した。アプリにログインして質問を送り、回答と、ログに記録されたモデル名・トークン数も確認した。
- 気づき・疑問：最初は「destroy」という表示が気になったが、「0 to destroy」は削除予定が0件という意味だと分かった。実行前にplanで変更内容を確かめ、実行後にapplyの結果と照らし合わせる流れを理解できた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケットsimplechat-tfstate-<Account_ID>-us-east-1を削除しました。
