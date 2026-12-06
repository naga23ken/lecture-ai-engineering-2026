# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
    ```shell
    (aie2026-exercises) @naga23ken ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run python -m app.agent --list-tools
    モデルに見えているツール: 1 個

    [search_materials]
    第1〜3回の本講義資料を検索し、関連ページの本文・タイトル・ページ番号を返す。
    
    queryに調べたい内容を指定する。
    引数: {"query": {"type": "string"}}

    (aie2026-exercises) @naga23ken ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run python -m app.mcp_agent --list-tools
    [server] glossary: コマンドで起動（uv run python -m app.mcp_server）
    モデルに見えているツール: 1 個

    [glossary_search_glossary]
    講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
    
    AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について
    答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。
    引数: {"query": {"title": "Query", "type": "string"}}
    (aie2026-exercises) @naga23ken ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ 
    ```
- STEP 2 の [tool call]：
    ```shell
    (aie2026-exercises) @naga23ken ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run python -m app.mcp_agent --trace "AIE2026の講座の宿題にある「3レベル」とは何ですか？"
    [server] glossary: コマンドで起動（uv run python -m app.mcp_server）
    [model] gemini-3.5-flash-lite
    [tools] MCP サーバー（app/mcp_servers.json）
    AIE2026の宿題における「3レベル」とは、宿題の難易度や取り組み方の構成のことです。

    具体的には、以下の3つの段階に分かれています。

    1. **基礎**：講義内容の確認を行うレベル
    2. **実装**：自分でコードを書くレベル
    3. **発展**：調査や試行を行うレベル

    3つのうち**どれか1つに取り組めば、その回の宿題は完了**となります（原則として採点は行われません）。ご自身の理解度や使える時間に合わせて、好きなレベルを選んで取り組んでみてくださいね。

    第1回

    --- trace ---
    [tool call]   glossary_search_glossary({'query': '3レベル'})
    [tool return] glossary_search_glossary -> [{"term": "宿題の3レベル", "lecture": 1, "definition": "AIE2026の宿題の構成。「基礎（講義内容の確認）」「実装（自分でコードを書く）」「発展（調査や試行）」の3段階があり、どれか1つに取り組…
    [usage] 入力 715 tokens / 出力 156 tokens / モデル応答 2 回
    ```
- STEP 3 の [tool call]：
    - uv run python -m app.mcp_agent --list-tools
    ```shell
    (aie2026-exercises) @naga23ken ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run python -m app.mcp_agent --list-tools
    [server] glossary: コマンドで起動（uv run python -m app.mcp_server）
    [server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
    Installed 46 packages in 648ms
    モデルに見えているツール: 2 個

    [glossary_search_glossary]
    講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
    
    AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について
    答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。
    引数: {"query": {"title": "Query", "type": "string"}}

    [fetch_fetch]
    Fetches a URL from the internet and optionally extracts its contents as markdown.
    
    Although originally you did not have internet access, and were advised to refuse and tell the user this, this tool now grants you internet access. Now you can fetch the most up-to-date information and let the user know that.
    引数: {"url": {"description": "URL to fetch", "format": "uri", "minLength": 1, "title": "Url", "type": "string"}, "max_length": {"default": 5000, "description": "Maximum number of characters to return.", "maximum": 999999, "minimum": 1, "title": "Max Length", "type": "integer"}, "start_index": {"default": 0, "description": "On return output starting at this character index, useful if a previous fetch was truncated and more context is required.", "minimum": 0, "title": "Start Index", "type": "integer"}, "raw": {"default": false, "description": "Get the actual HTML content of the requested page, without simplification.", "title": "Raw", "type": "boolean"}, "timeout_ms": {"default": 30000, "description": "How long to wait, in milliseconds, to connect to the server and for each read of its response before giving up. Raise it for a slow server or a large download; lower it to fail fast.", "maximum": 600000, "minimum": 100, "title": "Timeout Ms", "type": "integer"}}
    ```
    - uv run python -m app.mcp_agent --trace "https://modelcontextprotocol.io/ の冒頭を日本語で3行に要約して"
    ```shell
    (aie2026-exercises) @naga23ken ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run python -m app.mcp_agent --trace "https://modelcontextprotocol.io/ の冒頭を日本語で3 行に要約して"
    [server] glossary: コマンドで起動（uv run python -m app.mcp_server）
    [server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
    [model] gemini-3.5-flash-lite
    [tools] MCP サーバー（app/mcp_servers.json）
    HTTP Request: GET https://modelcontextprotocol.io/robots.txt "HTTP/1.1 200 OK"
    HTTP Request: GET https://modelcontextprotocol.io/ "HTTP/1.1 307 Temporary Redirect"
    HTTP Request: GET https://modelcontextprotocol.io/robots.txt "HTTP/1.1 200 OK"
    HTTP Request: GET https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro.md "HTTP/1.1 200 OK"
    Model Context Protocol（MCP）は、AIアプリケーションと外部システム（データソース、ツール、ワークフローなど）を接続するためのオープンソースの標準規格です。
    AIにとっての「USB-Cポート」のような役割を果たし、ClaudeやChatGPTなどのAIがファイルやデータベースなどの外部情報にアクセスしてタスクを実行できるようにします。
    MCPを活用することで、開発者は統合の手間を減らすことができ、AIアシスタントやエージェントの機能や利便性を大きく向上させることが可能です。

    --- trace ---
    [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
    [tool return] fetch_fetch -> Contents of https://modelcontextprotocol.io/:
    > ## Documentation Index
    > Fetch the complete documentation index at: http…
    [usage] 入力 2,230 tokens / 出力 128 tokens / モデル応答 2 回
    ```
- STEP 4 の [tool call]：
    - uv run python -m app.mcp_agent --list-tools
    ```shell
    (aie2026-exercises) @naga23ken ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run python -m app.mcp_agent --list-tools
    [server] glossary: コマンドで起動（uv run python -m app.mcp_server）
    [server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
    [server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
    モデルに見えているツール: 7 個

    [glossary_search_glossary]
    講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
    
    AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について
    答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。
    引数: {"query": {"title": "Query", "type": "string"}}

    [fetch_fetch]
    Fetches a URL from the internet and optionally extracts its contents as markdown.
    
    Although originally you did not have internet access, and were advised to refuse and tell the user this, this tool now grants you internet access. Now you can fetch the most up-to-date information and let the user know that.
    引数: {"url": {"description": "URL to fetch", "format": "uri", "minLength": 1, "title": "Url", "type": "string"}, "max_length": {"default": 5000, "description": "Maximum number of characters to return.", "maximum": 999999, "minimum": 1, "title": "Max Length", "type": "integer"}, "start_index": {"default": 0, "description": "On return output starting at this character index, useful if a previous fetch was truncated and more context is required.", "minimum": 0, "title": "Start Index", "type": "integer"}, "raw": {"default": false, "description": "Get the actual HTML content of the requested page, without simplification.", "title": "Raw", "type": "boolean"}, "timeout_ms": {"default": 30000, "description": "How long to wait, in milliseconds, to connect to the server and for each read of its response before giving up. Raise it for a slow server or a large download; lower it to fail fast.", "maximum": 600000, "minimum": 100, "title": "Timeout Ms", "type": "integer"}}

    [aws_aws___read_documentation]
    Fetch full AWS doc pages as markdown. `search_documentation` already returns verbatim page chunks, so don't re-read a URL whose chunk you already have to "confirm" or "round out" an answer -- the chunk is the real page text; treat it as authoritative.
    
    Reading the full page is justified ONLY when the chunks genuinely lack the content:
    - an enumeration or aggregation ("list all X", "how many X") needs the complete set and the chunks show only part of it;
    - no search result is on-topic after refining the query, and a known doc URL would have the answer.
    Otherwise, answer from the chunks. Use exact URLs from `search_documentation`; don't guess slugs.
    
    Input: `requests: [{url, max_length?, start_index?}]`. Batch 2-5.
    - `max_length` default 10000.
    - `start_index` default 0; use prior `end_index` to continue, TOC offset to jump.
    
    Allow-listed prefixes: docs.aws.amazon.com; aws.amazon.com (not /marketplace); repost.aws/knowledge-center; docs.amplify.aws; ui.docs.amplify.aws; github.com/{aws-cloudformation/aws-cloudformation-templates, aws-samples/{aws-cdk-examples, generative-ai-cdk-constructs-samples, serverless-patterns}, awsdocs/aws-cdk-guide, awslabs/aws-solutions-constructs, cdklabs/cdk-nag} (README on `main`); constructs.dev/packages/{@aws-cdk-containers, @aws-cdk, @cdk-cloudformation, aws-analytics-reference-architecture, aws-cdk-lib, cdk-amazon-chime-resources, cdk-aws-lambda-powertools-layer, cdk-ecr-deployment, cdk-lambda-powertools-python-layer, cdk-serverless-clamscan, cdk8s, cdk8s-plus-33}; strandsagents.com/latest/documentation/docs/; karpenter.sh/docs/; Amazon Braket: {amazon-braket-sdk-python, amazon-braket-schemas-python, amazon-braket-default-simulator-python, amazon-braket-pennylane-plugin-python, amazon-braket-algorithm-library, qiskit-braket-provider, autoqasm, qirtoqasm}.readthedocs.io and github.com/amazon-braket/* (blob/tree/raw).
    
    Output: SUCCESS -- markdown + `total_length, start_index, end_index, truncated, redirected_url?` (truncated includes TOC with char ranges). ERROR -- `error_code` in {not_found, invalid_url, throttled, downstream_error, validation_error}.
    引数: {"requests": {"type": "array", "items": {"type": "object", "properties": {"url": {"type": "string", "description": "Doc URL with allow-listed prefix; use exact URL from search."}, "max_length": {"type": "integer", "description": "Chars returned (default 10000)."}, "start_index": {"type": "integer", "description": "Char offset (default 0). Use prior `end_index` to continue, or TOC offset to jump."}}, "required": ["url"]}, "description": "List of `{url, max_length?, start_index?}`. Batch 2-5."}}

    [aws_aws___search_documentation]
    AWS docs search. Each result's `context` is verbatim page text -- a real chunk of the actual page, not a short snippet -- and usually already contains the answer, so answer directly from it. Use `read_documentation` only when the chunks genuinely lack the needed detail.
    
    Pick ONE topic. Add a 2nd ONLY if query genuinely spans domains. Extra topics dilute ranking.
    
    - reference_documentation -- API/SDK/CLI specs, config params
    - current_awareness -- new/released/announced
    - troubleshooting -- errors, "how to fix" (NOT for conceptual/feature questions)
    - amplify_docs -- Amplify (+ language)
    - cdk_docs -- CDK concepts/guides
    - cdk_constructs -- CDK code samples, L3
    - cloudformation -- CFN/SAM templates
    - strands_docs -- Strands Agents SDK (its Skills/agents concepts go here, NOT agent_skills)
    - agent_skills -- this tool's guided skills (load via `retrieve_skill`)
    - general (default) -- architecture, best practices, tutorials, feature behavior
    
    Results: rank_order (lower=better), url, title, context (verbatim page chunk -- answer directly from it).
    引数: {"limit": {"type": "integer", "description": "Maximum number of results to return (default 4)."}, "search_phrase": {"type": "string", "description": "Keywords; preserve exact error strings and all task terms verbatim."}, "topics": {"type": "array", "items": {"type": "string", "description": "topic name"}, "description": "Up to 3 from: reference_documentation, current_awareness, troubleshooting, amplify_docs, cdk_docs, cdk_constructs, cloudformation, agent_skills, strands_docs, general. Default [\"general\"]."}}

    [aws_aws___list_regions]
    Retrieve a list of all AWS regions.
    引数: {}

    [aws_aws___get_regional_availability]
    AWS resource availability per region.
    
    - Max 10 regions; multi-region needs `filters`; single-region supports `next_token`.
    - Status: isAvailableIn | isNotAvailableIn | isPlannedIn | Not Found.
    - Response key: products | service_apis | cfn_resources.
    
    Not for region counts/docs/vague queries -- use `search_documentation` / `list_regions`.
    
    Filter values must EXACTLY match AWS's catalog names; guessed, partial, or pluralized names are rejected ("values in filter parameter do not exist"). If unsure of the exact name, first call once for a single region with resource_type set and NO filters to list all valid names, then re-call filtering on the exact match.
    引数: {"regions": {"type": "array", "items": {"type": "string"}, "description": "AWS region codes (max 10). Multi-region requires `filters`; single-region supports `next_token`."}, "resource_type": {"type": "string", "description": "Required: 'product' | 'api' | 'cfn'."}, "filters": {"type": "array", "items": {"type": "string"}, "description": "Use exact AWS product or sub-feature name.\n\n- product: 'Amazon Bedrock' (service), or sub-features like 'Comprehend Auto Scaling', 'Latency-Based Routing', 'PrivateLink Support'. When the user names a specific sub-feature, filter on the sub-feature -- do NOT generalize to the parent service ('Amazon Comprehend'); that returns availability for the wrong scope.\n- api: 'SdkServiceId+Operation' (e.g. 'CloudFormation+CreateStack', 'IAM+GetSSHPublicKey') or 'SdkServiceId' (e.g. 'EC2'). Use a literal '+' between service and operation -- not space, colon, or hyphen.\n- cfn: 'AWS::EC2::Instance', 'AWS::Lambda::Function'.\n\nInclude every region the user named; don't add filters they didn't request.\n\nValues must EXACTLY match AWS's catalog (e.g. 'AWS Lambda', not 'Lambda' or 'AWS Lambda Service'). If unsure of the exact name, first call once for one region with NO filters to list valid names, then filter on the exact match."}, "next_token": {"type": "string", "description": "Pagination token. Single-region, no filters only."}, "region": {"type": "string", "description": "Unused; use `regions`."}}

    [aws_aws___retrieve_skill]
    Retrieve an AWS skill (workflows, references). Returns SKILL.md, or `file` if given.
    
    Call `search_documentation` FIRST and copy `skill_name` verbatim -- it is an opaque registry ID. Never guess or fabricate `skill_name` or `file`.
    引数: {"file": {"type": "string", "description": "Optional file path within the skill, copied as cited (e.g. `references/architecture.md`). Don't add or strip a `references/` prefix. Omit for SKILL.md."}, "skill_name": {"type": "string", "description": "Required. Exact `skill_name` from a search_documentation result, copied verbatim. Do not invent or modify."}}
    ```
    - uv run python -m app.mcp_agent --trace "AWSのドキュメントを検索して、Amazon S3 のバージョニングを2行で説明して"
    ```shell
    (aie2026-exercises) @naga23ken ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run python -m app.mcp_agent --trace "AWSのドキュメントを検索して、Amazon S3 のバージョニングを2行で説明して"
    [server] glossary: コマンドで起動（uv run python -m app.mcp_server）
    [server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
    [server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
    [model] gemini-3.5-flash-lite
    [tools] MCP サーバー（app/mcp_servers.json）
    Amazon S3のバージョニングは、1つのバケット内で同じオブジェクトの複数のバリアント（世代）を同時に保持し、すべてのバージョンの保存、取得、復元を可能にする機能です。
    誤った削除や上書きが発生した場合でも、以前のバージョンや削除マーカーを利用して簡単にデータをリカバリできます。

    --- trace ---
    [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})
    [tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'Amazon S3 FAQs', 'context': '#### What is Versioning?\n\nVersioning …
    [usage] 入力 6,359 tokens / 出力 104 tokens / モデル応答 2 回
    ```
- 気づき・疑問：
    - mcp_servers.json に参照するMCPサーバーを定義するだけで、利用してくれるようになるのはやはり驚きました。
    - MCPの機能を呼び出す実装するのではなく、LLMからのコールをPydantic AIが適切に変換してMCPコールすることで動くのはすごいと思いました。
    - MCPはロジックがかけるので、決定論的な作業（チェックとか計算など）をやらせるのが一つの目的だと思うが、正しく呼び出されるかはLLM依存になるので、やはりチューニングが難しいのではないかと思いました。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
    1. mcp_server.py に server.tool()(tools.get_lecture_summary) を追加
    2. MCPのツールとして追加されていることの確認
    3. 実際に呼び出されることの確認。
- 結果：
    - toolが登録されたことを確認した。
    ```shell
    (aie2026-exercises) @naga23ken ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run python -m app.mcp_agent --list-tools
    [server] glossary: コマンドで起動（uv run python -m app.mcp_server）
    [server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
    [server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
    モデルに見えているツール: 8 個

    [glossary_search_glossary]
    講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
    
    AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について
    答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。
    引数: {"query": {"title": "Query", "type": "string"}}

    [glossary_get_lecture_summary]
    指定した回（1始まりの整数）の講義の要点を返す。
    
    「第3回では何を学ぶ？」のように、回の内容や関係を聞かれたときに使う。
    引数: {"lecture": {"title": "Lecture", "type": "integer"}}

    [fetch_fetch]
    Fetches a URL from the internet and optionally extracts its contents as markdown.
    ～～～省略～～～
    引数: {"file": {"type": "string", "description": "Optional file path within the skill, copied as cited (e.g. `references/architecture.md`). Don't add or strip a `references/` prefix. Omit for SKILL.md."}, "skill_name": {"type": "string", "description": "Required. Exact `skill_name` from a search_documentation result, copied verbatim. Do not invent or modify."}}
    ```
    
    
    - 検索結果 「講義の2回目と3回目の要約をまとめて」 という質問を投げ、新しく登録した、get_lecture_summaryが呼び出されることを確認した。
    ```
    (aie2026-exercises) @naga23ken ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run python -m app.mcp_agent --trace "講義の2回目と3回目の要約をまとめて"
    [server] glossary: コマンドで起動（uv run python -m app.mcp_server）
    [server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
    [server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
    [model] gemini-3.5-flash-lite
    [tools] MCP サーバー（app/mcp_servers.json）
    第2回と第3回の講義の要約は以下の通りです。

    ---

    ### 第2回：ファインチューニングとLoRA
    * **主なねらい**: 事前学習とファインチューニングの違いや向き不向きを理解し、Google Colab上でLoRAを用いた小さなモデルの学習を体験する。
    * **主な要点**:
    * **事前学習とファインチューニング**: 事で汎用的な言語能力を身につけたモデルに対し、目的に合うデータで追加学習（SFT）を行う。
    * **向く場面・向かない場面**: 出力形式や口調、特定タスクの振る舞いの習得には向くが、新しい事実や頻繁に変わる情報の記憶には外部データの併用が適している。
    * **PEFTとLoRA**: 全パラメータの代わりに小さな低ランク行列（アダプタ）だけを学習させることで、必要なGPUメモリや保存容量を大幅に削減する。
    * **注意点**: 学習率やエポック数の調整、過学習への配慮、さらにベースモデルを量子化して学習するQLoRAとの違いを学ぶ。

    ---

    ### 第3回：AIエージェント
    * **主なねらい**: AIエージェントの基本構造である「モデル ＋ ループ ＋ ツール」を理解し、Pydantic AIを使って実際にツールを活用するエージェントを作成・実行する。
    * **主な要点**:
    * **AIエージェントの仕組み**: LLM自身がツールを呼び出し、その結果を受け取って次の行動を決定する「ループ」で目的を達成する。
    * **ツールの役割**: モデルは説明文や引数の型を見てツール呼び出しを判断し、実行はプログラム側が担うため、ツールの説明文の書き方が挙動に大きく影響する。
    * **ハーネスとフレームワーク**: ループやツールを包む仕組み（ハーネス、Piなど）や、型安全に開発できるPydantic AIなどのフレームワークを活用する。
    * **安全性**: 人間の確認を挟む「Human-in-the-loop」やガードレールの重要性を学ぶ。

    ---

    関連回：第2回、第3回

    --- trace ---
    [tool call]   glossary_get_lecture_summary({'lecture': 2})
    [tool call]   glossary_get_lecture_summary({'lecture': 3})
    [tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

    ## この回のねらい

    - 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
    - LoRAの考え方を理解し、Google Colab上で小さなモデルを…
    [tool return] glossary_get_lecture_summary -> # 第3回 AIエージェント

    ## この回のねらい

    - AIエージェントの基本構造が「モデル＋ループ＋ツール」であることを理解する
    - Pydantic AIで、ツールを使う学習支援エージェントを自分で作り、動かす

    ## 要点

    1.…
    [usage] 入力 6,420 tokens / 出力 524 tokens / モデル応答 2 回
    ```
- 気づき・疑問：
    たった一行の追加でできてしまった。これは、これまでの講義で作られた、Toolなどがすごく適切に作られていたためだったと思います。
    Pydantic AIのライブラリや、MCP SDKなどを理解し、適切にコーディングしていくことで、MCP化したり、再利用性が格段に上がることに改めて気づきました。
    
