# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：  `Plan: 36 to add, 0 to change, 0 to destroy.`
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
```
- STEP 4 の apply の最後の行：`website_bucket_name = "simplechat-web-81de7936a7517c80d5bd0f555d"`
- STEP 4 の `cloudfront_distribution_id`： `"E29HY1R4XAT16"`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```shell
(aie2026-exercises) @naga23ken ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $ aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 20m   --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
2026-12-07T00:22:11.337000+00:00 2026/12/07/[$LATEST]0c22d097b7f141c29d8f274448bb86f8 Using model: us.amazon.nova-lite-v1:0
2026-12-07T00:22:12.191000+00:00 2026/12/07/[$LATEST]0c22d097b7f141c29d8f274448bb86f8 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんな ことをお手伝いできるでしょうか？質問や話したいことがあれば、遠慮なく教えて下さいね。元気に過ごせていますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 37, "totalTokens": 39, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T00:22:12.197000+00:00 2026/12/07/[$LATEST]0c22d097b7f141c29d8f274448bb86f8 REPORT RequestId: 991d49b6-ccb9-473f-865b-c8adddf4bcfb    Duration: 2758.93 ms    Billed Duration: 3180 ms       Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 420.15 ms
2026-12-07T00:36:07.012000+00:00 2026/12/07/[$LATEST]c68ed2c030b64ed297b611f65d23ff18 Using model: us.amazon.nova-lite-v1:0
2026-12-07T00:36:11.329000+00:00 2026/12/07/[$LATEST]c68ed2c030b64ed297b611f65d23ff18 Bedrock response: {"output": {"message": {"content": [{"text": "LoRA（Low-Rank Adaptation）は、大規模な言語モデルやニューラルネットワークのパラメータを効率的に調整するための技術です。この技術は、特にパラメータの更新に伴う計算コストやメモリ使用量を抑えるために開発 されました。\n\nLoRAの基本的なアイデアは、モデルの学習中に使用されるパラメータの更新を低ランク行列（低ランク行列とは、ランクが低い行列のことで、行列のサイズが小さいことを意味 します）として表現することです。これにより、元のモデルのパラメータを変更することなく、新しいタスクやデータセットに適応することができます。\n\nLoRAの主な利点は、以下の通りです ：\n\n1. **効率的なパラメータ更新**：LoRAは、モデルのサイズが大きくても、低ランク行列を使用することで計算コストやメモリ使用量を大幅に削減できます。\n\n2. **モデルの再利用性** ：LoRAは、モデルの基本的な構造やパラメータを変更せずに、新しいタスクに適応できるため、モデルの再利用性が高くなります。\n\n3. **学習の速度**：低ランク行列を使用することで、学習の速度が向上し、新しいデータセットへの適応が迅速に行われる可能性があります。\n\nLoRAは、特に大規模な言語モデルやニューラルネットワークに適用されることが多いですが、他の種類の モデルやタスクにも応用が可能です。この技術は、機械学習や深層学習の分野で、モデルの柔軟性と効率性を向上させるための重要なツールとして注目されています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 49, "outputTokens": 373, "totalTokens": 422, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T00:36:11.332000+00:00 2026/12/07/[$LATEST]c68ed2c030b64ed297b611f65d23ff18 REPORT RequestId: 0e2823cb-6920-4f82-b07b-f5e318ac4f11    Duration: 6214.94 ms    Billed Duration: 6626 ms       Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 410.08 ms

```

- 気づき・疑問：
     - 手順通りの実施により、全く課題は発生せず実施できました。
     - この手順だけで、AWSの多くのコンポーネントを活用しています。一見簡単に見えますが、幅広いナレッジとAWSの操作スキルが必要だと思いました。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
     - 演習の手順に従い、デプロイまで実施しました。
     - 作成されたURLにアクセスし、動作の確認を行いました。
     - frondendのindex.htmlを変更し動作確認しました。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
     - 演習のとおり実施し確認しました。
     - frontend の index.html を修正し、差分のデプロイをしました。
     - トップページが書き換わっていることを確認しました。(最初の行にタイトル追加しただけですが…)
```shell
(aie2026-exercises) @naga23ken ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $ terraform plan -out=day7-upd01.tfplan
...中略...
Plan: 0 to add, 1 to change, 0 to destroy.
...中略...
(aie2026-exercises) @naga23ken ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $ terraform apply day7-upd01.tfplan
...中略...
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
...中略...
website_bucket_name = "simplechat-web-81de7936a7517c80d5bd0f555d"
```
- AI ツールを使った箇所と、自分で確かめた範囲：
     - AIツールはCodespaceとしていろいろ手順の確認などで使いました。
     - コマンドの内容などはできるだけ自分で調べました。
- 気づき・疑問：
     - このようにアプリケーションとして動かす場合、ここの機能も大切ですが、セキュリティなど含め全体の構成・設計が大事だということと、きちんとした理解が必要だと感じました。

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
- `terraform destroy` の最後の行： `Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
```text
Versions: 12 件を削除しました。
DeleteMarkers: 6 件を削除しました。
バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
```
