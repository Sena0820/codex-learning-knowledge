# AIからBigQueryを安全に分析するMCP ToolboxとCloud Runの構成

## まず結論

利用者のPCにあるAIアプリから、Cloud Run上のMCP Toolboxを経由し、専用サービスアカウントでBigQueryの承認済みビューだけを読む構成にする。本人が持つ広い権限と、AI経由の閲覧権限を分離できる。

まずは元テーブルを変更せず、公開列を絞って識別子をハッシュ化したビューで試す。利用が定着したら、同じビュー名を保ち、裏側を加工済みテーブルへ移行できる。

本ノートは設計と試作の整理である。Cloud Runへの配置、クライアントとの認証連携、実環境での速度・費用測定が完了したことを示すものではない。仕様・料金の確認日: 2026-10-24。

## これは何か

| 部品 | 提供元・種類 | 担当すること |
| --- | --- | --- |
| Claude / Codexなど | MCP対応のAIアプリ | 質問からSQLを作り、取得した結果を説明する。接続可否・認証方式はアプリごとに確認する |
| MCP | ツール接続のためのプロトコル | AIアプリと検索用ツールの呼び出し方をそろえる |
| MCP Toolbox for Databases | Google公開のオープンソースソフト。Apache 2.0ライセンス | データベース用のツールを公開し、SQL実行などを仲介する |
| Cloud Run | Google Cloudのコンテナ実行サービス | Toolboxをサーバーとして起動し、アクセスを受け付ける |
| BigQuery | Google Cloudの分析基盤 | データの保存、ビューの評価、クエリの計算を行う |

Toolboxは自分たちで配置・設定・更新するソフトであり、Cloud Runがその実行場所になる。GoogleのフルマネージドBigQuery MCPサービスとは区別する。[Toolbox公式リポジトリ](https://github.com/googleapis/mcp-toolbox)、[Cloud Runの概要](https://docs.cloud.google.com/run/docs/overview/what-is-cloud-run)

## どこで使うか

- 業務ユーザーがPCのAIアプリから、自然言語で共通の分析データを調べたいとき。
- 本人のBigQuery権限を維持しながら、AIへの入口では閲覧範囲を限定したいとき。
- 大量の過去データを書き換える前に、ビューで小さく利用を試したいとき。

## 全体像

```mermaid
flowchart LR
  subgraph PC[利用者のPC]
    U[利用者の質問] --> AI[Claude / Codex等<br/>SQLを作成]
  end
  AI -->|認証付きMCP接続| AUTH[利用者の本人確認<br/>利用許可の確認]
  subgraph RUN[Google Cloud Run]
    AUTH --> TB[MCP Toolbox for Databases]
  end
  TB -->|専用サービスアカウント| V[BigQuery<br/>AI用の承認済みビュー]
  V -->|ビュー経由で参照| RAW[元のGA4テーブル]
  V -. 分析結果 .-> TB
  TB -. 分析結果 .-> AI
```

1. 利用者がPCのAIアプリへ質問し、AIがSQLを組み立てる。
2. 接続時の本人確認に加え、その人がサービスを利用できるか判定する。
3. Toolboxが、Cloud Runに割り当てた専用アカウントでBigQueryへ問い合わせる。
4. BigQueryは承認済みビューを評価し、結果がToolboxからAIへ戻る。

データ全体をCloud Runへ移す必要はない。Cloud Runへ返るのはクエリ結果である。入口の認証は、選ぶAIアプリと対応する仕組みを組み合わせて実装する。

## 理解用イラスト

![PCからCloud Run上のToolboxを経てBigQueryの承認済みビューを読む構成](../40_図解/AIからBigQueryを安全に分析するMCP-ToolboxとCloud-Run-全体像.png)

図は役割を理解するための概念図。入口の認証方式や配置の完了を示すものではない。

## よくある疑問

### 本人がログインすると、本人の広い権限がAIに渡らないか？

本人の認証情報でBigQueryを直接呼ぶ構成では、その権限が使われる。ここでは本人のログインを入口での本人確認・利用許可に使い、BigQueryへは別のサービスアカウントで接続する。Cloud Runには実行用サービスアカウントを割り当て、アカウント鍵の配布を避ける。[Cloud RunのサービスID](https://docs.cloud.google.com/run/docs/securing/service-identity)

### 必要なBigQuery権限は？

| 設定先 | 誰・何に付けるか | 設定 |
| --- | --- | --- |
| AI用の個別ビュー | 実行用サービスアカウント | `roles/bigquery.dataViewer` |
| クエリ実行・課金プロジェクト | 同サービスアカウント | `roles/bigquery.jobUser` |
| 元データセット | AI用ビュー | 承認済みビューとして登録 |

元テーブルへの直接閲覧権限は付けない。元データセットとビューのデータセットは同じロケーションにする。データセット単位で閲覧権限を付ける場合は、後から追加されたテーブルも閲覧対象になるため、「ビューだけ」の要件と照合する。プロジェクトやグループから継承した広い権限も確認する。[承認済みビュー](https://docs.cloud.google.com/bigquery/docs/authorized-views)、[IAMロール](https://docs.cloud.google.com/bigquery/docs/access-control)

### ログイン設定もToolboxの配置だけで完了するか？

完了しない。Cloud Run IAMで呼び出す際の認証と、MCPクライアントのOAuth連携には別の設定がある。採用アプリが送れるトークン、検証する発行元・宛先、利用者の許可方法を合わせる必要がある。共通サービスアカウントで実行したBigQueryジョブは、実際の利用者とジョブを入口側のログで関連付ける。[ToolboxのMCP認証](https://mcp-toolbox.dev/documentation/configuration/toolbox_mcp_auth/)、[Cloud Runの認証](https://docs.cloud.google.com/run/docs/authenticating/service-to-service)

### ハッシュ化すると個人情報の問題はすべて解消するか？

解消しない。`TO_HEX(SHA256(user_pseudo_id))` は同じ入力を同じハッシュに変えるが、匿名化や法的な適合を保証しない。元の値の推測・照合や、別列からの再識別も考慮する。HMACなど鍵付きの方式とは異なる。[BigQueryのSHA256](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/hash_functions#sha256)

`event_params`、URL、`user_id`などにも識別子が入る可能性がある。公開ビューは必要な列を明示し、不要列やネストした値も点検する。ハッシュ化する列以外をすべて残す `SELECT * REPLACE(...)` だけで保護が完成したと判断しない。

### ビューにすると既存のDataformを変える必要があるか？

元データをそのまま読む論理ビューなら、既存の生成処理とは別に作成できる。日付別の `events_*` を参照すれば、新しい日付テーブルも対象になる。AI側のSQLはそのビューをFROMに指定し、日付を必ず絞る。ワイルドカードの制約やスキーマ差には注意する。[論理ビュー](https://docs.cloud.google.com/bigquery/docs/views-intro)、[ワイルドカードテーブル](https://docs.cloud.google.com/bigquery/docs/querying-wildcard-tables)

## 実務での見方

### 1. 実装するもの

中心はYAML設定とCloud Run・BigQueryの権限設定であり、接続用Pythonサーバーを一から書く必要はない。以下は接続・ツール定義だけの例で、入口の認証設定は含まない。名前・場所は例示である。

```yaml
kind: source
name: ai-analysis-source
type: bigquery
project: example-project
location: asia-northeast1 # 実データのロケーションに合わせる
readOnly: true
writeMode: blocked
allowedDatasets:
  - example-project.analytics_ai
maxQueryResultRows: 100
---
kind: tool
name: execute_readonly_sql
type: bigquery-execute-sql
source: ai-analysis-source
description: Query approved analysis views using read-only SQL.
```

Cloud Runの実行用サービスアカウントを使うため、利用者のBigQuery権限を使う `useClientOAuth: true` は設定しない。`readOnly` と `blocked` は読み取り専用実行を設定し、`allowedDatasets` は接続範囲を補助的に制約する。IAMでも閲覧先を限定する。[BigQuery Sourceの設定](https://mcp-toolbox.dev/integrations/bigquery/source/)

`bigquery-execute-sql` は、許可データセットの指定がある場合にドライランで参照先を確認し、承認済みビュー経由の参照を扱える。この例外判定には、SQLの参照名を `dataset.view` または `project.dataset.view` の形で修飾する必要がある。ただし公式資料は、人が確認する開発支援向けとし、本番エージェントへの利用を推奨していない。業務への本格展開では、固定SQL・パラメーター型ツールの採用も含めて適用範囲を判断する。[SQL実行ツールの仕様と用途](https://mcp-toolbox.dev/integrations/bigquery/tools/bigquery-execute-sql/)

配置時は、検証した公式コンテナの版またはダイジェストを固定し、設定ファイル・実行用サービスアカウント・ポートを指定する。起動例はアドレス `0.0.0.0`、ポート `8080`。入口の認証を有効にし、最大インスタンス数、同時処理数、タイムアウトを試作の規模に合わせる。[Cloud Runへの配置手順](https://mcp-toolbox.dev/documentation/deploy-to/cloud-run/)

### 2. 費用の分け方

| 費用 | この構成での扱い |
| --- | --- |
| Toolboxのライセンス | ソフト自体のライセンス料なし。設定・更新等の運用負担はある |
| Cloud Run | CPU・メモリ・リクエスト等の追加費用 |
| BigQuery | 元データの保存とクエリの計算費用。ビューのハッシュ計算も実行時に行う |
| その他 | AIアプリ、ログ、Secret Manager、通信、認証基盤など採用構成による |

東京・リクエストベース・割引前の例では、アクティブCPUは **0.000024 USD/vCPU秒**、メモリは **0.0000025 USD/GiB秒**、リクエストは **0.40 USD/100万件**。1 vCPU・0.5 GiB、最小インスタンス0、同時実行の重なりなしと仮定すると次の参考値になる。

| 月間HTTPリクエスト数 | 1回の処理時間 | Cloud Run概算 |
| --- | --- | --- |
| 1万回 | 10秒 | 約2.53 USD/月 |
| 10万回 | 30秒 | 約75.79 USD/月 |

起動・終了、無料枠、税、為替、通信、他サービスは含まない。実際の同時実行はリソースを共有する。BigQueryの結果をHTTP接続中に待つ時間も計算に含める。質問1回が複数のツール呼び出しになる場合もある。[Cloud Run料金表](https://cloud.google.com/run/pricing)

論理ビューは結果の実体を保存せず、作成・参照だけで元テーブルの長期保存区分をアクティブへ戻すことはない。一方、過去データを書き換えると、対象テーブルまたはパーティションの長期保存の判定に影響する。課金方式を確認して比較する。[BigQueryストレージ料金](https://cloud.google.com/bigquery/pricing#storage)

BigQueryの容量課金では、ジョブの `total_slot_ms / 3,600,000` でスロット時間を観測できる。ただし請求は予約・ベースライン・オートスケーリング・契約条件に依存し、ジョブの消費時間をそのまま請求額とはみなさない。[容量課金](https://docs.cloud.google.com/bigquery/docs/slots)、[JOBSビュー](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs)

### 3. 速度の見方

待ち時間は、AIのSQL生成、認証・中継、Cloud Runの起動や混雑、BigQuery計算、結果転送に分ける。同じSQLを仲介するだけでBigQueryの計算時間が必ず大幅に増えるとは限らないが、実測前に追加時間を断定しない。

最小インスタンス0は待機費用を抑えやすいが、初回起動待ちがあり得る。最小1は起動待ちを減らせる一方、待機費用が増え、再起動等による待ちを完全にはなくさない。同じSQL・同じ期間・同じ結果件数で「直接実行／中継」「初回／起動済み／同時利用」を比較する。[最小インスタンス](https://docs.cloud.google.com/run/docs/configuring/min-instances)

## 次回の確認

1. 採用AIアプリのMCP接続方式と、本人確認・利用者の許可方式を決める。
2. 専用アカウントで指定ビューは読め、元テーブル・別ビュー・書き込みは拒否されることを確認する。
3. 返却データに不要な識別子が残っていないか、少量の集計結果で点検する。
4. 日付指定が対象テーブルの絞り込みに効くかをジョブで確認する。LIMITだけではスキャン抑制にならない。
5. 利用者とBigQueryジョブを追跡できること、結果行数・対象期間・同時実行・費用の管理方法を確認する。
6. ビュー方式の追加計算を測り、必要になった段階で加工済みテーブルとの費用・保守性を比較する。

## 関連トピック

- [BigQuery分野まとめ](../10_分野まとめ.md)
- [Looker StudioとBigQueryのクエリ発行と費用最適化](./Looker%20StudioとBigQueryのクエリ発行と費用最適化.md)
- [MCPの仕組みと原文メッセージ](../../OpenAI/20_トピック/MCPの仕組みと原文メッセージ.md)

## 参考リンク

- [Google Cloud: BigQueryとMCP Toolboxの接続](https://docs.cloud.google.com/bigquery/docs/pre-built-tools-with-mcp-toolbox)
- [MCP Toolbox公式リポジトリ](https://github.com/googleapis/mcp-toolbox)
- [BigQueryの承認済みビュー](https://docs.cloud.google.com/bigquery/docs/authorized-views)
- [Cloud Runの料金](https://cloud.google.com/run/pricing)

## 更新履歴

- 2026-10-24: PC起点の図・イラスト、認証と権限、設定例、費用と速度の判断を一つのノートに整理。実環境の構築・性能測定は未実施。
