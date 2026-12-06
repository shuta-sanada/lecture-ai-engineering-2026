# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E1RT4NHGI5MK7
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T05:13:33.251000+00:00 2026/12/06/[$LATEST]1c482210703a4319b06d42f7ec427cd3 Using model: us.amazon.nova-lite-v1:0
2026-12-06T05:13:34.151000+00:00 2026/12/06/[$LATEST]1c482210703a4319b06d42f7ec427cd3 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？何か質問や話したいことがありましたら、ぜひ教えてください。元気ですか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 33, "totalTokens": 35, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T05:13:34.172000+00:00 2026/12/06/[$LATEST]1c482210703a4319b06d42f7ec427cd3 REPORT RequestId: 7b9f43b0-4007-4e57-93ee-e299e9f4bedd    Duration: 2764.17 ms    Billed Duration: 3107 ms    Memory Size: 128 MB      Max Memory Used: 90 MB  Init Duration: 342.72 ms
```

- 気づき・疑問：
  - plan を apply の前に読むことで、作られる 36 件のリソースと、Lambda の設定（Python 3.14、メモリ 128MB、タイムアウト 30 秒、モデル Nova Lite）を事前に確かめられた。apply には保存した計画を渡すため、読んだ内容以外は実行されない。
  - ログインせずに API を呼ぶと、API Gateway が 401（UnauthorizedException）を返した。入口で止まるため Lambda は呼ばれず、ログにも残らない。URL を知っているだけでは使えないことを確かめられた。
  - Lambda の実行時間は約 2.8 秒で、タイムアウトの 30 秒には余裕がある。ただし LLM の応答時間は質問によって変わるため、長い回答では 30 秒を超える可能性がある。
  - `terraform output -raw` は値のあとに改行を入れないため、URL をコピーしたときにプロンプトの文字列が混ざり、ブラウザで開けなかった。

## 宿題

- どこまで進んだか：発展2
- やったこと：
  - 基礎：初回デプロイの動作・公開範囲・構成を確かめ、月額を試算した。
  - 実装：`terraform.tfvars` の `model_id` を Nova Lite から Nova Micro に変え、plan で差分を読んで再デプロイし、同じ質問で比べてから元に戻した。
  - 発展1：`index.py` と `lambda.tf` を書き換え、LLM の接続先を Gemini API に変えた。API キーは Secrets Manager で渡した。記録後に元に戻した。
  - 発展2：エイリアス `live` とバージョンで Blue/Green を組み、カナリア・切り替え・切り戻しを自分で行った（2-1）。続けて同じ流れを Claude Code に行わせ、3 か所で報告を読んで承認した（2-2）。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-06 05:13（UTC）、モデル `us.amazon.nova-lite-v1:0`、入力 2・出力 33 トークン、実行時間 約 2.8 秒（うち起動準備 約 0.34 秒）。`stopReason` は `end_turn` で、回答は最後まで生成された。
  - 公開範囲：
    - 画面の URL（CloudFront）は、URL を知っていれば誰でも開けるが、使うにはログインが必要。
    - ログインできるのは `allowed_emails` に書いたアドレスだけで、画面からのサインアップはできない。
    - API は、Cognito のトークンがない要求を API Gateway が 401 で止める。このとき Lambda は呼ばれない。
    - URL は人に教えず、answer.md にも書いていない。
  - 構成（`terraform state list` で確認。`data.` の 8 件を除く 36 件）：

    | 役割 | 主なリソース |
    |---|---|
    | 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website`、`aws_s3_object.frontend[...]`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_bucket_public_access_block.website` |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_stage.prod` など |
    | アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway` |
    | 回答の生成（Bedrock を呼ぶ権限） | `aws_iam_role.chat_lambda`、`aws_iam_role_policy.chat_lambda_bedrock` |
    | ログ | `aws_cloudwatch_log_group.chat_lambda` |

    Bedrock 自体は AWS が用意しているサービスなので、Terraform で管理しているのは「Lambda が呼んでよい」という権限だけである。

  - 月額試算：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 月 20,000 回。モデルは Nova Lite（米国・オンデマンド）、単価は 100 万トークンあたり入力 0.06 ドル、出力 0.24 ドル。
    - 計算式：月額 = 質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）

    | 1 回の入力／出力トークン | 根拠 | 推論の月額 |
    |---|---|---|
    | 2／33 | STEP 5 のログ（「こんにちは」の 1 往復） | 約 0.16 ドル |
    | 11／107 | 実装で使った質問（「桃太郎の話を 3 行で教えて」、履歴なし） | 約 0.53 ドル |
    | 2,000／500 | 講義の例（会話の履歴を含む想定） | 4.80 ドル |

    - 会話を続けると、それまでのやり取りが毎回入力に含まれる。実装の記録で、履歴ありの同じ質問の入力が 11 から 50 トークンに増えたことを確認した。実際の利用では、講義の例に近い値になると考えられる。
    - Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含んでいない。無料利用枠を引く前の金額で計算した。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude）に手順の説明、コードを書き換えるスクリプト（発展1・発展2-1）、月額と応答時間の計算を任せた。2-2 では Claude Code に作業させた。
  - 自分で確かめたのは、plan の差分・apply の結果・Lambda のログ・エイリアスの呼び出し結果と、2-2 の AI の報告と実際の出力（plan、ログの `stopReason` と回答）が一致しているか。
- 気づき・疑問：
  - 同じ Nova Lite に同じ質問をしても、回答の中身・トークン数・応答時間が毎回違った。1 回ずつの比較で言い切れるのは、単価から計算した費用の差だけだった。
  - 設定を変えるたびに、変更直後の 1 回目は Lambda の起動準備（コールドスタート）が入り、遅くなった。応答時間は、コールドスタートを除くか、ログの時刻差で LLM の応答時間を見る必要がある。

### 実装 の記録

- 変更したところと理由：
  - `terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変えた。
  - 理由：講義のクイズ 5 のように、モデルの選び方で費用と品質がどう変わるかを確かめたかった。また、設定 1 行の変更で、plan の差分が環境変数 1 つだけになるため、差分の読み方を確かめやすい。
- plan の差分（最後の行と、変わるリソース）：
  - Plan: 0 to add, 1 to change, 0 to destroy.
  - `aws_lambda_function.chat` が `updated in-place`（作り直しなし）で、変わるのは環境変数 `MODEL_ID` の `"us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"` だけ。ほかの 32 属性と、もう 1 つの環境変数は変わらない。
  - apply の最後の行：Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
- 変更の前後の結果（同じ質問での違い）：
  - 質問は「桃太郎の話を 3 行で教えて」。会話の履歴が入らないよう、画面を再読み込みしてから送った（履歴ありでは入力が 50 トークンになったため、取り直した）。

  | 項目 | 変更前（Nova Lite） | 変更後（Nova Micro） |
  |---|---|---|
  | 入力／出力トークン | 11／107 | 11／99 |
  | Lambda の実行時間 | 約 1.16 秒 | 約 2.83 秒（起動準備 約 0.35 秒を含む） |
  | LLM の応答時間（ログの時刻差） | 約 1.13 秒 | 約 0.99 秒 |
  | 1 回あたりの推論費用 | 約 0.000026 ドル | 約 0.000014 ドル（約 54%） |
  | 回答 | 3 文。「老夫婦が桃太郎を産んだ」など誤りあり | 3 文。「桃から現れた妖怪たちを助けた犬…」と筋が崩れ、おじいさん・おばあさんが出てこない |

  - Nova Micro の単価は、100 万トークンあたり入力 0.035 ドル、出力 0.14 ドルで計算した。
  - 費用はほぼ半分になった。応答時間と品質は、1 回では差を言い切れない（下の「戻した結果」を参照）。
- 戻し方と、戻した結果：
  - `terraform.tfvars` は Git に入っていないため、`git restore` では戻らない。`model_id` を手で `us.amazon.nova-lite-v1:0` に書き戻した。
  - plan は Plan: 0 to add, 1 to change, 0 to destroy. で、`MODEL_ID` が `"us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"` と、変更時の逆向きの差分だけだった。apply 後、ログの `Using model:` が `us.amazon.nova-lite-v1:0` に戻ったことを確かめた。
  - 戻した後の Nova Lite は、入力 11・出力 97 トークン、LLM の応答時間 約 1.51 秒で、回答は「おじいさんとおばあさんが祈って生まれた」と、変更前とも違う誤りを含んでいた。同じモデルでも結果が揺れるため、変更前後の品質と速さの差は、1 回ずつの比較では判断できないと分かった。

### 発展1 の記録

- 接続先と、使ったモデル：Gemini API（`generateContent`）、`gemini-3.5-flash-lite`
- API の仕様（認証・リクエストとレスポンスの形）：

  | 項目 | Bedrock（Nova） | Gemini API |
  |---|---|---|
  | 呼び出し先 | `bedrock_client.invoke_model` | `POST https://generativelanguage.googleapis.com/v1beta/models/<モデル>:generateContent` |
  | 認証 | Lambda の実行ロール（IAM） | ヘッダー `x-goog-api-key` |
  | 会話の履歴 | `messages`、役割は `user`・`assistant` | `contents`、役割は `user`・`model` |
  | 発言の本文 | `"content": [{"text": ...}]` | `"parts": [{"text": ...}]` |
  | 生成の設定 | `inferenceConfig`（`maxTokens` など） | `generationConfig`（`maxOutputTokens` など） |
  | 回答 | `output.message.content[0].text` | `candidates[0].content.parts[0].text` |
  | トークン数 | `usage` | `usageMetadata` |

  - Gemini の回答には、本文とは別に `thoughtSignature` が付くため、`text` だけを取り出すようにした。
  - 先に Codespace から `curl` で最小の 1 リクエストを送り、送る形と返る形を確かめてから Lambda に組み込んだ。
- API キーの渡し方：
  - AWS CLI で Secrets Manager に `simplechat/gemini-api-key` として保存した。Terraform の変数で渡すと、state に平文で残るためである。
  - `lambda.tf` では、`data "aws_secretsmanager_secret"` で名前からシークレットを探した（値は読まないので state にキーは入らない）。シークレットの ARN の末尾には自動で 6 文字（`-F607q5`）が付くため、ARN を直接書かずに名前から探す形にした。
  - Lambda の実行ロールに、このシークレット 1 件だけを対象にした `secretsmanager:GetSecretValue` を付け、環境変数 `GEMINI_SECRET_ARN` に ARN を渡した。
  - `index.py` は、最初の 1 回だけ Secrets Manager からキーを読み、グローバル変数に入れて使い回す。
  - Bedrock の処理は残し、`MODEL_ID` が `gemini` で始まるときだけ Gemini を呼ぶようにした。
  - plan は、`aws_iam_role_policy.chat_lambda_bedrock`（権限の追加）と `aws_lambda_function.chat`（`source_code_hash`・環境変数）の 2 件の `updated in-place` で、削除・置き換えはなかった。
- 観測した失敗と、その原因・修正の根拠：
  - Bedrock 用の形（`{"messages":[{"role":"user","content":[{"text":...}]}]}`）のまま Gemini に送ると、`HTTP 400`、`INVALID_ARGUMENT` で `Invalid JSON payload received. Unknown name "messages": Cannot find field.` が返った。
  - 原因：Gemini は会話を `contents` で受け取り、`messages` という項目を持たない。講義の表の「入力の形式が合わないと 400」に当たる。
  - 修正の根拠：エラーメッセージが `messages` を名指ししており、Gemini の仕様（`contents`・`parts`、AI の役割は `model`）に合わせて組み立て直した。画面とやりとりする履歴の役割は `assistant` のままにし、Gemini に送るときだけ `model` に変えた。
- 動作の結果（Lambda のログなど）：

```text
2026-12-06T05:36:12.929000+00:00 2026/12/06/[$LATEST]519a05ef792d49e787426410da840c7a Using model: gemini-3.5-flash-lite
2026-12-06T05:36:14.452000+00:00 2026/12/06/[$LATEST]519a05ef792d49e787426410da840c7a Gemini response: {"candidates": [{"content": {"parts": [{"text": "桃から生まれた桃太郎が、犬・猿・キジを仲間にして鬼ヶ島へ行き、見事に鬼を退治して宝物を持って村へ帰りました。", ...}], "role": "model"}, "finishReason": "STOP", "index": 0}], "usageMetadata": {"promptTokenCount": 9, "candidatesTokenCount": 37, "totalTokenCount": 46, ...}, "modelVersion": "gemini-3.5-flash-lite", ...}
2026-12-06T05:36:14.467000+00:00 2026/12/06/[$LATEST]519a05ef792d49e787426410da840c7a REPORT RequestId: 04ec8fed-730f-4bcd-b611-f9c5017cff23    Duration: 3333.46 ms    Billed Duration: 3684 ms    Memory Size: 128 MB      Max Memory Used: 92 MB  Init Duration: 349.60 ms
```

  - 回答は原作どおりの内容だったが、「3 行で」の指示に対して 1 文だけだった。`curl` で直接呼んだときは 3 行で返っており、Lambda では `temperature` 0.7・`topP` 0.9 を指定している違いがある。1 回では原因を断定できない。
  - 実行時間 約 3.3 秒には、設定変更直後のコールドスタートと、最初の 1 回の Secrets Manager の読み出しが含まれる。
  - 同じ質問でも、入力トークンは Nova が 11、Gemini が 9 だった。モデルごとに文字の区切り方が違うため、トークン数はそのまま比べられない。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  - `git restore simplechat/lambda/index.py simplechat/terraform/lambda.tf` で戻し、`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に書き戻した。
  - plan：Plan: 0 to add, 2 to change, 0 to destroy.（権限から `secretsmanager:GetSecretValue` が外れ、Lambda のコードと環境変数が戻る）
  - ログ：`Using model: us.amazon.nova-lite-v1:0`
  - Secrets Manager のシークレットは残っており、片付けのときに削除する。

### 発展2 の記録

- 2-1 判断の基準（Green を出す前に決めたもの）：
  1. Green でエラー（`Error` の行）が 0 件
  2. Green の応答時間が、Blue の 2 倍を超えない（コールドスタートの行は除く）
  3. Green の回答が途中で切れていない（ログの `stopReason` が `end_turn`）
  4. Green の件数が 3 件未満なら、もう 30 回呼び出して数を増やす
- 2-1 Green の変更：`model_id` を `us.amazon.nova-lite-v1:0`（Blue、バージョン 1）から `us.amazon.nova-micro-v1:0` に変えた（バージョン 2）。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：

  | 段階 | plan の最後の行 | 主な差分 |
  |---|---|---|
  | エイリアス化 | Plan: 3 to add, 3 to change, 2 to destroy. | `aws_lambda_alias.live` の作成。`aws_lambda_permission.api_gateway` と `aws_api_gateway_deployment.chatbot` の置き換え |
  | カナリア | Plan: 0 to add, 2 to change, 0 to destroy. | Lambda の新しいバージョン、エイリアスに `routing_config` を追加（振り分け先は適用後に決まるため `known after apply`） |
  | 切り替え | Plan: 0 to add, 1 to change, 0 to destroy. | `function_version = "1" -> "2"`、`routing_config`（`"2" = 0.1`）が消える |
  | 切り戻し | Plan: 0 to add, 1 to change, 0 to destroy. | `function_version = "2" -> "1"` |

  - エイリアス化の適用直後は、許可の置き換えが反映されるまで、画面から質問すると 500 が返った。1〜2 分待つと回答が返った。
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
  - 1 回目の 30 回：バージョン 1 が 28 回、バージョン 2 が 2 回。基準 4 により、もう 30 回呼んだ。
  - 2 回目の 30 回：バージョン 1 が 28 回、バージョン 2 が 2 回。合計 60 回で、Green は 4 回。
  - ログの `Using model:` で、バージョン 1 は `nova-lite`、バージョン 2 は `nova-micro` を使っていることを確かめた。

  | 観点 | Blue（バージョン 1、直近 10 件） | Green（バージョン 2、4 件） |
  |---|---|---|
  | エラー | 0 件 | 0 件 |
  | 応答時間（コールドスタートを除く） | 平均 約 731 ms、中央値 約 564 ms | 3 件で平均 約 808 ms、中央値 約 410 ms（1 件目は起動準備ありの 約 2,294 ms で除外） |
  | `stopReason` | ― | 4 件とも `end_turn` |

- 2-1 切り替えたか、切り戻したか、その理由：
  - 4 つの基準をすべて満たしたため、切り替えた。切り替え後、30 回すべてバージョン 2 が応答した。
  - ただし、Green は比べられたのが 3 件だけで、ばらつきも大きく、統計的に確かな差とは言えない。また、質問は「Hello」だけで、実装で見た品質の差（話の筋が崩れる）は、この基準では検出できない。基準 3 は「途中で切れていないか」しか見ておらず、内容の正しさを見る基準が足りていなかった。
  - そのうえで、問題が見つかった想定で切り戻した（次の行）。
- 2-1 切り戻しにかかった時間：
  - `time terraform apply` で 12.144 秒（real）。切り戻し後、30 回すべてバージョン 1 が応答した。
  - 古いバージョンが消えずに残っているため、作り直さずにエイリアスの指す先を変えるだけで戻せた。12 秒の大半は、Terraform が state と実物を照合する時間である。
  - `terraform.tfvars` の `model_id` は Nova Micro のままでも、利用者に届くのはバージョン 1（Nova Lite）だった。バージョンには作ったときの設定が固定されているためである。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  - `aws lambda update-alias --function-name simplechat-chat --name live --function-version 2` でエイリアスを直接バージョン 2 に変えたあと、`terraform plan` を実行すると、`function_version = "2" -> "1"`、Plan: 0 to add, 1 to change, 0 to destroy. と、コードと実物のずれ（ドリフト）が表示された。
  - CLI での変更は Terraform に伝わらないため、そのままにすると、次に別の目的で apply したときに黙って上書きされる。
  - どちらにそろえるかは、CLI で変えた理由で決める。緊急の正しい判断なら `terraform.tfvars` を書き換えてコードを実物に合わせ、変更の理由をコードの履歴に残す。誤りや一時的な対応なら、apply でコードの状態に戻す。
  - 今回は、2-1 で Blue に切り戻すと判断したあとの練習として手で変えたため、正しい状態はバージョン 1 である。apply でコードに合わせ、30 回すべてバージョン 1 になったことを確かめた。
- 2-2 使った AI と、指示（貼り付け）：
  - Claude Code（Codespace にインストール。コマンドの実行前に確認を求める通常のモードで使い、自動承認は使わなかった）
  - 準備として、`model_id` を Nova Lite に戻して apply した（バージョン 3。live はバージョン 1 のまま）。

```text
simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
作業するディレクトリは simplechat/terraform です。手順は lectures/07/problem.md の「2-1」と同じです。
今の状態：エイリアス live はバージョン 1 を指しています（Blue）。terraform.tfvars は stable_version = "1"、canary_weight = 0、model_id = "us.amazon.nova-lite-v1:0" です。

Green の変更：simplechat/lambda/index.py の maxTokens を 512 から 16 にする（わざと小さくして、回答が途中で切れる Green にする）
カナリア：stable_version = "1"、canary_weight = 0.1 にする
判断の基準：Green でエラーが 0 件、応答時間が Blue の 2 倍を超えない（コールドスタートの行は除く）、回答が途中で切れない（ログの stopReason が max_tokens でない）。Green が 3 件未満なら、エイリアスをもう 30 回呼んで数を増やす

次のルールを必ず守ってください。
- 次の 3 か所では作業を止めて報告し、私が「承認」と書くまで先に進まない
  1. Green を出す terraform apply の前（plan の結果を報告する）
  2. カナリアの確認のあと（バージョンごとの回数・エラー・応答時間・stopReason を表にし、切り替えか切り戻しかを、理由とともに提案する）
  3. 切り替え（または切り戻し）の terraform apply の前
- terraform apply には、私が承認した plan のファイルだけを渡す。-auto-approve は使わない
- terraform destroy、terraform state のコマンド、force-unlock、AWS の設定の変更はしない
- 変更してよいファイルは terraform.tfvars と simplechat/lambda/index.py だけ
- アカウント ID・メールアドレス・トークンを報告に書かない
- 分からないこと、想定と違うことがあれば、推測で進めずに止めて質問する
```

- 2-2 ① デプロイの報告と、自分の判断：
  - 報告：実行先は us-east-1 で、アカウントは `allowed_account_ids` と一致。変更は `index.py`（`maxTokens` 512 → 16）と `terraform.tfvars`（`canary_weight = 0.1`）の 2 ファイルだけ。Plan: 0 to add, 2 to change, 0 to destroy. で削除・置き換えなし。Green は、2-1 で作ったバージョンがあるため、手順書の「2」ではなくバージョン 4 になる見込み。
  - 自分の判断：別のターミナルで `git diff`、`terraform.tfvars` の値、`terraform show day7.tfplan` を確かめ、報告と一致したので承認した。
- 2-2 ② カナリアの状況の報告と、自分の判断：
  - 報告：最初の 30 回で Green が 0 件だったため、基準どおりもう 30 回呼んだ。合計 60 回で、バージョン 1 が 55 回、バージョン 4 が 5 回。エラーは両方 0 件。応答時間（コールドスタートを除く）は Blue が中央値 525 ms、Green が中央値 405 ms。`stopReason` は Blue がすべて `end_turn`、Green がすべて `max_tokens`。Green の回答は「Hello! How can I assist you today? If you have any questions or need」のように文の途中で切れている。基準 3 を満たさないため、切り戻しを提案。Green が速いのは、16 トークンで打ち切られているためと説明した。
  - 自分の判断：別のターミナルでバージョン 4 のログから回答と `stopReason` を取り出し、5 件すべてが `max_tokens` で文の途中で終わっていることを確かめた。報告と一致し、基準 3 を満たさないため、切り戻しを承認した。
- 2-2 ③ 切り替えの報告と、自分の判断：
  - 報告（apply 前）：`canary_weight = 0` にし、Plan: 0 to add, 1 to change, 0 to destroy.。変わるのは `aws_lambda_alias.live` の `routing_config`（`"4" = 0.1`）が消えることだけで、`function_version` は 1 のまま。新しいバージョンはできない。
  - 報告（apply 後）：Apply complete! Resources: 0 added, 1 changed, 0 destroyed.（12.5 秒）。live はバージョン 1 を指し、30 回すべてバージョン 1 が応答し、エラーは 0 件。もう一度 plan を実行して差分がなく、コードと実物が一致している。
  - 自分の判断：plan の内容を `terraform show` で確かめて承認し、適用後の報告で完了とした。
  - その後、`index.py` が `maxTokens = 16` のまま（コードの最新が壊れたバージョン 4）だったため、2-2 の作業範囲の外として自分で `git restore` し、apply した（バージョン 5。live はバージョン 1 のまま）。この状態のままだと、`stable_version` を指定せずに apply したときに、壊れた版が全体に出る危険があったためである。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  - ルール違反：禁止した `terraform state list` を含むコマンドを実行しようとした。実行前の確認画面で拒否し、AI も自分から報告した。指示のルールは守られないことがあり、自動承認を使わずに 1 つずつ確かめることが安全装置として働いた。
  - 良かった点：3 か所で必ず止まり、`-auto-approve` を使わず、承認した plan だけを適用した。手順書が心配していた「回数とエラーだけを数え、`stopReason` を見ない」見落としはなく、Green が速い理由（打ち切り）まで説明した。バージョンが 2 ではなく 4 になることも、事前に指摘した。
  - 2-1 との違い：集計（平均・中央値・範囲）や `FunctionError` の確認を、AI が自動で細かくまとめた。一方で、人は報告をそのまま信じず、実際のログや plan と突き合わせる作業が必要だった。切り戻しの時間は、2-1 が 約 12.1 秒、2-2 が 約 12.5 秒でほぼ同じだった。
  - 基準の作り方の違い：2-1 の基準（`stopReason` が `end_turn`）は「途中で切れる」不具合を検出できるが、2-1 の Nova Micro のような「内容の品質が下がる」変化は検出できない。2-2 で、基準に合った不具合は AI でも確実に見つけられた一方、基準にない問題は人も AI も見落とす。何を基準にするかは、人が先に決める必要がある。

## 片付け
- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 37 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
- 発展1 で保存した Secrets Manager のシークレット（simplechat/gemini-api-key）も、`aws secretsmanager delete-secret --force-delete-without-recovery` で削除した。
- AWS マネジメントコンソールで、S3・CloudFront・Lambda・API Gateway・Cognito・CloudWatch Logs にリソースが残っていないことを確かめた。