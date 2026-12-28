# DataformでGA4の日別マートを作る

## まず結論

Dataformでマートを作るときは、**BigQueryで集計できるSQLを書く → SQLXで出力先・依存関係・検査を定義する → 実行して元データと照合する**、の順に考える。この演習では、GA4の公開サンプルから、Looker Studioで使える1日1行のテーブルを作る。

## これは何か

SQLXは、BigQueryに渡す `SELECT` と、その結果をどう扱うかを指定する `config` を一つのファイルに書く形式。Dataformはコンパイルで参照先を解決してSQLと依存関係を組み立てる。実行すると、BigQueryがビューやテーブルを作り、検査クエリを実行する。

| 段階 | 何が分かるか |
| --- | --- |
| コンパイル | SQLXの設定が解決され、生成先と実行順が意図どおりか |
| BigQueryで検証・プレビュー | ソースや列名が存在するか、SQLが通るか、どれくらい読み取るか |
| 実行・照合 | 出力テーブルが作られ、期待する日付と指標が入ったか |

## 作りたいマートを決める

| 項目 | この演習の定義 |
| --- | --- |
| 入力の1行 | GA4からエクスポートされた1イベント |
| 出力の1行 | GA4のプロパティ日付で1日 |
| 指標 | エクスポート行数、`page_view` の件数、`session_start` の件数 |
| 対象期間 | 2021年1月1日〜7日 |
| 出力先 | BigQueryの `ga4_mart_dev.mart_ga4_daily` |

たとえば、同じ日に `session_start` が1行、`page_view` が2行あれば、日別マートには「イベント数3、ページビュー数2、セッション開始イベント数1」の1行が入る。この定義から、SQLは `GROUP BY report_date`、検査は「`report_date` がNULLにならず、一意であること」と決まる。セッション開始イベント数は、ここで数えたイベントの件数として扱う。

## 全体像

```text
GA4の公開サンプル（日別のイベントテーブル）
  ↓  日付とイベント名を取り出す
stg_ga4_events（ビュー、1イベント1行）
  ↓  ref() で参照し、日別に集計
mart_ga4_daily（テーブル、1日1行）
  ├─ Dataformで日付のNULL・重複を検査
  └─ Looker Studioで日別推移を表示
```

## 理解用イラスト

![Dataformの階層、2つのSQLX、品質検査、2日前の増分更新とconfigの設定をまとめた図](../40_図解/DataformでGA4のユーザー日別マートを作る-全体像.png)

図は、下の基本演習を**1ユーザー×1日**のマートに広げた定期運用例。ビューにユーザーの疑似IDを加え、マートを日付と疑似IDで集計する。コンパイルで参照先と処理順を解決し、実行で2日前のデータを追加・更新する。日付と疑似IDの組み合わせは、更新対象を特定するキーと、重複がないかを調べる検査の両方に使う。

## 実装する

### 1. プロジェクト共通の出力先を指定する

次の3ファイルを作る。Cloud ConsoleのDataformワークスペースでも、Dataform CLIで動かすローカルプロジェクトでも、同じ形で書ける。

```text
workflow_settings.yaml
definitions/
├── stg_ga4_events.sqlx
└── mart_ga4_daily.sqlx
```

`workflow_settings.yaml` に出力先を書く。`your-gcp-project` は自分の実行先に変更する。公開サンプルは `US` にあるため、通常出力用の `ga4_mart_dev` と検査用の `ga4_assertions_dev` も `US` に用意する。実行に使うアカウントには、ジョブの作成、入力の読み取り、出力先への書き込みが必要。

```yaml
defaultProject: your-gcp-project
defaultLocation: US
defaultDataset: ga4_mart_dev
defaultAssertionDataset: ga4_assertions_dev
dataformCoreVersion: 3.2.0
```

### 2. 入力SELECTを書き、中間ビューにする

まず次の `SELECT` 部分をBigQueryで確認する。ここで決めているのは「どのテーブルから何を読むか」。1イベント1行のまま、必要な2列だけを返す。

`definitions/stg_ga4_events.sqlx`

```sql
config {
  type: "view",
  description: "GA4日次エクスポートの演習期間。1イベント1行。"
}

SELECT
  PARSE_DATE('%Y%m%d', event_date) AS report_date,
  event_name
FROM `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_20*`
WHERE _TABLE_SUFFIX BETWEEN '210101' AND '210107'
```

`events_20*` の `*` に当たる部分が `210101` などなので、読む日次テーブルを1月1日〜7日に絞れる。ビューにはこのSQLが保存され、ビューを参照した時点でBigQueryが元テーブルを読む。ビューに分けると、日付変換や入力範囲を集計の前に確認できる。

### 3. 中間ビューを参照し、日別テーブルを定義する

`definitions/mart_ga4_daily.sqlx`

```sql
config {
  type: "table",
  description: "GA4イベントの日別集計。1日1行。",
  assertions: {
    nonNull: ["report_date"],
    uniqueKey: ["report_date"]
  },
  bigquery: {
    partitionBy: "report_date"
  }
}

SELECT
  report_date,
  COUNT(*) AS event_count,
  COUNTIF(event_name = 'page_view') AS page_view_count,
  COUNTIF(event_name = 'session_start') AS session_start_event_count
FROM ${ref("stg_ga4_events")}
GROUP BY report_date
```

- `ref("stg_ga4_events")` は、コンパイル時に `your-gcp-project.ga4_mart_dev.stg_ga4_events` への参照に変わる。同時に「ビューが先、マートが後」という依存関係が決まる。実際に行を読むのはBigQueryの `FROM`。
- `GROUP BY report_date` が出力を1日1行にする。`partitionBy` は、その結果をBigQueryで日付ごとに格納するための設定。
- `assertions` は、日付のNULLと重複を検出するビューを `ga4_assertions_dev` に作る。違反行が返ると検査が失敗する。

### 4. コンパイルし、BigQueryで実行する

1. Dataformでコンパイルし、中間ビュー、日別マート、2つの検査があることを確認する。
2. 開発ワークスペースでワークフロー全体を実行する。CLIをセットアップ済みなら、プロジェクトのフォルダーで `dataform compile`、次に `dataform run` を使う。
3. 出力先でビューとテーブルを開く。先にビュー、次に日別テーブルが作られ、最後に検査が通ったことを実行結果で確認する。

### 5. マートの数字を元データと照合する

1月1日の元テーブルを直接読み、マートの同日と3指標を比べる。`your-gcp-project` は同じ実行先に置き換える。

```sql
WITH expected AS (
  SELECT
    COUNT(*) AS event_count,
    COUNTIF(event_name = 'page_view') AS page_view_count,
    COUNTIF(event_name = 'session_start') AS session_start_event_count
  FROM `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_20210101`
)
SELECT
  (SELECT AS STRUCT * FROM expected) AS source_counts,
  (
    SELECT AS STRUCT event_count, page_view_count, session_start_event_count
    FROM `your-gcp-project.ga4_mart_dev.mart_ga4_daily`
    WHERE report_date = DATE '2021-01-01'
  ) AS mart_counts
```

2つの結果が一致し、マートの日付が1月1日〜7日の7日分そろえば、マートとして確認できる。品質検査はNULL・重複を検出するため、日付の不足や指標の正しさは別に確かめる。Looker Studioには `mart_ga4_daily` をつなぎ、日付に `report_date`、指標に `event_count` の合計を指定する。

## 定期更新に進むときの判断

この演習の `type: "table"` は、実行のたびに指定期間の結果からテーブルを作り直す。処理範囲と読み取り量が小さい間はこの方式で結果を確認しやすい。

長い履歴を毎日更新するなら、GA4の遅延到着を踏まえ、直近の数日を再集計して同じ日付の行を更新する設計を検討する。Dataformの増分テーブルでは、`config` 直下の `uniqueKey` が更新時の突き合わせに使われ、`assertions.uniqueKey` は結果の重複検査に使われる。初回に作る履歴範囲、毎回再集計する期間、欠損日の再処理方法を決めてから切り替える。

Google Cloud上で定期実行する場合は、Dataformのリリース構成で使うコードを指定し、ワークフロー構成で実行する処理と時刻を指定する。入力のGA4日次テーブルが利用可能になるタイミングも、実行時刻の判断材料になる。

## 次回の確認

購入イベント数を1列追加する。マート側に `COUNTIF(event_name = 'purchase') AS purchase_event_count` を追加し、コンパイル後に実行する。元テーブルの1日分で同じ条件を数え、追加した列と照合する。日別という行の粒度と、中間ビューを先に実行する依存関係は、この変更でも共通する。

## 関連トピック

- [BigQueryからLooker Studioへの運用設計](./BigQueryからLooker%20Studioへの運用設計.md)

## 参考リンク

- [GA4 BigQuery公開サンプル](https://developers.google.com/analytics/bigquery/web-ecommerce-demo-dataset)
- [Dataformのコンパイルと実行](https://docs.cloud.google.com/dataform/docs/configure-compilation)
- [Dataformのテーブル・ビュー・増分テーブル](https://docs.cloud.google.com/dataform/docs/create-tables)
- [Dataformの依存関係と参照](https://docs.cloud.google.com/dataform/docs/dependencies)
- [Dataformの定期実行](https://docs.cloud.google.com/dataform/docs/schedule-runs)
- [GA4 BigQuery Exportのスキーマと日次更新](https://support.google.com/analytics/answer/7029846?hl=ja)

## 更新履歴

- 2026-12-27 GA4の日別集計を例に、設計、SQLXの実装、実行、元データ照合までの演習に整理。
