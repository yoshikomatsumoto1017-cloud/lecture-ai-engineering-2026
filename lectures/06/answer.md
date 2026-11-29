# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：lossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})
- 気づき・疑問：設定ファイルに数行追加するだけで、外部のMCPサーバーを利用できることが分かった。また、ツールの呼び出しから回答が生成されるまでの流れを、実行結果から確認することができた。今後、利用できるツールが増えた場合に、AIがどのような基準でツールを選択するのかについても理解を深めたい。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：app/mcp_server.py に get_lecture_summary を追加し、MCPサーバーから公開した。
- 結果：ツール一覧に glossary_get_lecture_summary が追加されたことを確認した。また、第2回の講義について質問し、追加したツールが呼ばれることを確認した。
- 気づき・疑問：サーバー側に1行追加するだけで、エージェント側のコードや設定を変更せずに、新しいツールを利用できることが分かった。MCPを利用することで、機能の追加や管理がしやすくなることを実感した。
