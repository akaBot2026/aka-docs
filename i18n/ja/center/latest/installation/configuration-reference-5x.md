---
id: configuration-reference-5x
title: "設定リファレンス (5.x)"
sidebar_label: "設定リファレンス (5.x)"
sidebar_position: 23
description: "akaBot Center 5.x（v5.0.0.5+ を含む）の application.yml および application-prod.yml でよく使用されるパラメーターの詳細リファレンス。"
displayed_sidebar: centerSidebar
---

# akaBot Center 5.x — 設定リファレンス

このページでは、**akaBot Center 5.x**（`v5.0.0.5+` を含む）の `application-prod.yml` および `application.yml`（`TOMCAT\webapps\ROOT\WEB-INF\classes\config` 配下）でよく設定されるパラメーターをまとめています。

:::info 4.x からのアップグレードの場合
必須の破壊的変更（`v4.x` から `v5.x`）、バックアップ／復元手順、起動前チェックリストについては、[新サーバーへの移行と 5.x へのアップグレード](./migrate-server-upgrade-5x.md) を参照してください。
:::

---

## 1. データベース・HikariCP・Liquibase

| パラメーター | 既定値 | 用途 | 調整の目安と注意点 |
| --- | --- | --- | --- |
| `spring.datasource.url` | MySQL localhost | Center データベースへの JDBC 接続 URL。 | 使用する DB 製品（MySQL、MariaDB、SQL Server、Oracle、PostgreSQL）に合わせて設定します。 |
| `spring.datasource.username` / `password` | `root` | Center および Liquibase が使用する DB 認証情報。 | アップグレード時のスキーマ変更権限が必要です。 |
| `spring.datasource.driverClassName` | `com.mysql.cj.jdbc.Driver` | JDBC ドライバークラス。 | MySQL URL は `com.mysql.cj.jdbc.Driver`、MariaDB URL（`jdbc:mariadb://`）は `org.mariadb.jdbc.Driver` と組み合わせてください。 |
| `spring.jpa.database` | `MYSQL` | Spring JPA の DB 種別。 | `MYSQL` *（MySQL・MariaDB 共通）*、`SQL_SERVER`、`ORACLE`、`POSTGRESQL` を指定します。 |
| `spring.jpa.database-platform` | `org.hibernate.dialect.MySQLDialect` | Hibernate 7 の SQL ダイアレクト。 | バージョン番号なしのダイアレクト（`SQLServerDialect`、`OracleDialect`、`MySQLDialect`、`MariaDBDialect`、`PostgreSQLDialect`）を使用してください。 |
| `spring.datasource.hikari.maximum-pool-size` | `100` | ノードあたりの最大同時 DB 接続数。 | `maximum-pool-size × ノード数` が DB サーバーの最大接続上限未満になるよう設定します。 |
| `spring.datasource.hikari.minimum-idle` | `10` | 常時維持する最小アイドル接続数。 | 本番環境では `10–20` を維持します。 |
| `spring.datasource.hikari.connection-timeout` | `60000` (ms) | プールから接続を取得する最大待機時間。 | `30000–60000` ms が目安です。 |
| `spring.datasource.hikari.leak-detection-threshold` | `960000` (ms) | 指定時間を超えて保持された接続のスタックトレースを警告出力（`0` で無効）。 | 大規模エクスポートで誤検知しないよう **`export-config.log.query-timeout-ms`（`900000` ms）より大きく**設定します。 |
| `spring.datasource.hikari.data-source-properties.oracle.jdbc.ReadTimeout` | *（コメントアウト）* `960000` (ms) | Oracle のソケット読み取りタイムアウト。 | Oracle 利用時はコメント解除し、`900000` ms より大きい値を推奨します。 |
| `spring.datasource.hikari.data-source-properties.oracle.net.CONNECT_TIMEOUT` | *（コメントアウト）* `10000` (ms) | Oracle の TCP 接続タイムアウト。 | Oracle 利用時はコメント解除（`10000` ms 推奨）。 |
| `application.liquibase.lock-wait-minutes` | `60` | 起動時の Liquibase ロック待機分数。 | HA 環境で大規模テーブルの初回オンラインインデックス作成時に有効です（`v5.0.0.5+`）。 |

---

## 2. 検索バックエンド（Lucene / Elasticsearch）

| パラメーター | 既定値 | 用途 | 調整の目安と注意点 |
| --- | --- | --- | --- |
| `spring.jpa.properties.hibernate.search.backend.type` | `lucene` | 全文検索バックエンド（`lucene` または `elasticsearch`）。 | スタンドアロンは `lucene`、HA クラスターでは全ノード共有のため `elasticsearch` を使用します。 |
| `spring.jpa.properties.hibernate.search.backend.directory.root` | `indexes/` | Lucene インデックスのローカル保存先。 | 十分な空き容量のある高速なローカル SSD を指定します。 |
| `spring.jpa.properties.hibernate.search.backend.hosts` | *（コメントアウト）* `localhost:9200` | `type: elasticsearch` 時の接続先ホスト。 | Elasticsearch のエンドポイントを設定します。 |
| `spring.jpa.properties.hibernate.search.backend.username` / `password` | *（空）* | Elasticsearch の認証情報。 | セキュリティ有効時に設定が必要です。 |

---

## 3. キャッシュと高可用性（HA）

| パラメーター | 既定値 | 用途 | 調整の目安と注意点 |
| --- | --- | --- | --- |
| `cache.mode` | `0` | キャッシュ・クラスター協調モード（`0` = Ehcache スタンドアロン、`1` = Redis HA）。 | HA クラスターでは **全ノード** で `1` を設定します。 |
| `jhipster.cache.redis.server` | `redis://localhost:6379` | Redis 接続 URI（パスワード内の `@` は `%40` に URL エンコード）。 | `cache.mode=1` 時に必須。`cluster: true` の場合はカンマ区切り。 |
| `jhipster.cache.redis.cluster` | `false` | Redis Cluster モードの有効化。 | Redis Cluster 接続時のみ `true` にします。 |
| `jhipster.cache.redis.expiration` | `3600` (秒) | Redis キャッシュの既定 TTL。 | メモリ調整が不要な場合は既定値のままにします。 |
| `application.web-socket.sync-event` | `false` | Redis 経由で HA ノード間の WebSocket UI 更新を同期します。 | **HA 環境（`cache.mode=1`）では `true` を設定**し、全ノードでリアルタイム更新を反映させます。 |

---

## 4. ActiveMQ とキュー処理

| パラメーター | 既定値 | 用途 | 調整の目安と注意点 |
| --- | --- | --- | --- |
| `server.activemq.producer-connections` | `8` | ノードあたりの ActiveMQ プロデューサー接続プール数（`v5.0.0.5+`）。 | 旧 `max-connections: 300` の代替（ブローカー上限枯渇防止のため旧キーは無視されます）。 |
| `server.activemq.consumer-connections` | `4` | Agent Pool・Queue Trigger コンシューマーの共有物理接続数（`v5.0.0.5+`）。 | ノードあたり数百のキューを同時稼働する場合のみ微増させます。 |
| `server.activemq.log-prefetch` | `20` | ログコンシューマー 1 スレッドあたりの最大先読みバッチ数（`v5.0.0.5+`）。 | ログ急増時の JVM メモリ枯渇を防ぐため旧 `1000` から抑制されています。 |
| `server.activemq.log-concurrency` | `4` | ノードあたりのログコンシューマースレッド数（`v5.0.0.5+`）。 | 大量ログかつ DB に余裕がある場合のみ `6–8` へ引き上げます。 |
| `server.activemq.get-transaction-timeout-ms` | `20000` (ms) | `Get Transaction Item` の最大処理時間（`v5.0.0.5+`）。 | `InProgress` 滞留を防ぐため、**Agent の 30,000 ms HTTP タイムアウト未満を維持**してください。 |
| `server.activemq.get-transaction-max-concurrent` | `50` | ノードあたりの `Get Transaction Item` 最大同時実行数（`v5.0.0.5+`）。 | 多数 Agent 同時アクセス時に HikariPool と ActiveMQ を保護します。 |
| `server.activemq.max-redeliveries` | `20` | DLQ 移行前の指数バックオフ再配信回数。 | 通常は既定値のままにします。 |
| `server.activemq.dlq-max-republish` | `1` | Expired 扱いとする前の DLQ 再投入上限回数。 | DLQ の無限ループを防止します。 |
| `application.queue.publish-reconcile.enabled` | `true` | ActiveMQ メッセージが未送信・消失した Agent Pool アイテムを自動再送（`v5.0.0.5+`）。 | Agent Pool の取りこぼし防止のため `true` を維持します。 |

---

## 5. メールと SMTP 配信

| パラメーター | 既定値 | 用途 | 調整の目安と注意点 |
| --- | --- | --- | --- |
| `spring.mail.host` / `port` | `mail.domain` / `587` | SMTP サーバーのアドレスとポート。 | 組織のメールリレー（`25`、`465`、`587`）に合わせます。 |
| `spring.mail.username` / `password` | — | SMTP 認証情報。 | `mail.smtp.auth: true` の場合に必須です。 |
| `spring.mail.properties.mail.smtp.auth` / `starttls.enable` | `true` / `true` | SMTP 認証と STARTTLS の有効化。 | メールリレーのセキュリティ要件に合わせます。 |
| `spring.mail.properties.mail.smtp.connectiontimeout` / `timeout` / `writetimeout` | `15000` / `30000` / `30000` (ms) | SMTP ソケットの明示的タイムアウト（`v5.0.0.5+`）。 | リレー応答停止によるスレッド占有を防ぐため**本番では必ず維持**してください。 |
| `jhipster.mail.from` | `akaBot@localhost` | 送信メールの `From` アドレス。 | SMTP リレーで許可されたドメインのアドレスを設定します。 |
| `jhipster.mail.base-url` | `http://localhost:9000` | 認証・通知メール内に記載される Center 公開 URL。 | **必ず本番の公開 Center URL**（例：`https://center.company.com`）を設定してください。 |
| `application.mail.rate-limit-per-minute` | `30` | 1 分あたりの最大送信数（`cache.mode=1` 時は Redis でクラスター全体制限）（`v5.0.0.5+`）。 | SMTP リレーの上限（Exchange / Microsoft 365 は通常 `30` 通/分）に合わせます。 |
| `application.mail.retry.max-attempts` | `5` | 一時的な SMTP `4xx` エラーに対する総試行回数（`v5.0.0.5+`）。 | 恒久的な `5xx` エラーは再試行せず即時失敗します。 |
| `application.mail.retry.backoff-millis` | `5000,15000,35000,65000` | 再試行間の非ブロッキング待機時間（合計 `120` 秒）。 | 1 分単位の SMTP 上限がリセットされるよう合計 `60` 秒超を維持します。 |
| `application.mail.retry.jitter-percent` | `20` | 再試行待機時間のランダム揺らぎ（`±20%`、範囲 `0–50`）。 | ノード間の同時再試行スパイクを防止します。 |

---

## 6. 認証・セキュリティ・MFA

| パラメーター | 既定値 | 用途 | 調整の目安と注意点 |
| --- | --- | --- | --- |
| `jhipster.security.authentication.jwt.base64-secret` | *（テンプレート値）* | JWT トークンの署名用シークレット。 | **環境固有の Base64 シークレット**（64 バイト以上）を生成し、HA の全ノードで同一値にします。 |
| `jhipster.security.authentication.jwt.token-validity-in-seconds` | `86400` (24時間) | 通常ログインセッションの有効期間。 | 厳格なポリシーでは短縮（例：8時間 = `28800`）します。 |
| `jhipster.security.authentication.jwt.token-validity-in-seconds-for-remember-me` | `2592000` (30日) | 「ログイン状態を保持」の有効期間。 | 社内規定に応じて短縮します。 |
| `mfa-config.display.enabled` / `required` | `false` / `false` | 多要素認証（MFA）の有効化／必須化。 | `enabled: true` で利用許可、`required: true` で全ユーザー必須とします。 |
| `mfa-config.otp-max-failure-count` | `3` | 一時ロックまでの連続 OTP 失敗上限。 | `3`〜`5` の範囲で調整します。 |
| `ldap-servers-list.configurations[*].enable` | `false` | Active Directory / LDAP ログインの有効化。 | `url`、`port`、`baseDn`、`userDn`、`notSyncUser`、`roleDefault` も設定します。[LDAP 設定](./configure-ldap.md) を参照してください。 |
| `oauth2.enable` | `false` | Azure AD OAuth2 SSO ログインの有効化。 | `true` 時は `client-id`、`client-secret`、`redirect-uri`、`tenantId` を設定します。 |
| `spring.cloud.aws.secretsmanager.enabled` | `false` | AWS Secrets Manager からのシークレット読み込み。 | AWS 上で Secrets Manager を構成している場合のみ有効化します。 |

---

## 7. トリガーと非同期スレッドプール（`v5.0.0.5+`）

| パラメーター | 既定値 | 用途 | 調整の目安と注意点 |
| --- | --- | --- | --- |
| `application.trigger.max-event-age-minutes` | `30` | 指定分数より古い即時トリガーイベントをスキップ（`0` で無効）。 | 高負荷遅延後の古いアクション誤実行を防止します。タイムアウトトリガーはスキップされません。 |
| `application.trigger.timeout-sweep.enabled` | `true` | 取りこぼしたタイムアウトトリガーの定期回復スキャンを有効化。 | HA・ActiveMQ 再起動時の回復のため `true` を維持します。 |
| `application.trigger.timeout-sweep.interval-ms` | `60000` (ms) | スキャン間隔（`30000–120000` ms）。 | HA 環境では 1 サイクルにつき 1 ノードのみ実行されます。 |
| `application.trigger.timeout-sweep.grace-seconds` | `300` (秒) | 期限超過後、通常のタイマーを優先させる猶予時間。 | より早い回復が必要な場合のみ短縮します。 |
| `application.trigger.timeout-sweep.lookback-hours` | `48` (時間) | これより前に状態遷移したジョブをスキャン対象外とします。 | デプロイ直後の古い滞留ジョブ一斉発火を防止します。 |
| `application.trigger-async.max-pool-size` / `queue-capacity` | `50` / `5000` | トリガー評価専用スレッドプール。 | Agent ハートビートを圧迫しないよう **`max-pool-size` は `hikari.maximum-pool-size` の 50% 以下**に抑えます。 |
| `application.outbound-io-async.max-pool-size` / `queue-capacity` | `20` / `10000` | Webhook および Agent Pool コールバック専用プール。 | メールプールと分離されており、メール急増の影響を受けません。 |
| `application.mail-async.max-pool-size` / `queue-capacity` | `4` / `2000` | メール送信専用の小規模プール。 | SMTP リレーが同時接続を拒否する場合（`421 4.3.2`）は `max-pool-size` を下げます。 |
| `application.queue-statistic-async.max-pool-size` / `queue-capacity` | `8` / `20000` | キュー統計更新専用プール。 | 満杯時は自動で合算再集計にフォールバックします。 |

---

## 8. データメンテナンス・Clean Data・保持期間・エクスポート

| パラメーター | 既定値 | 用途 | 調整の目安と注意点 |
| --- | --- | --- | --- |
| `application.clean-data.batch-size` | `2000` | Clean Data 実行時の 1 バッチあたり削除件数（`v5.0.0.5+`）。 | 削除中に DB I/O が急増する場合は `1000` へ下げます。 |
| `application.clean-data.sleep-ms` | `100` (ms) | バッチ間の待機時間。 | 負荷軽減が必要な場合は `300–500` ms へ引き上げます。 |
| `application.clean-data.search-sync-mode` / `log-search-sync-mode` | `PURGE` / `PURGE` | 削除後の検索インデックス同期方式（`PURGE`、`MASS_INDEX`、`NONE`）。 | 全件再構築を避け高速に同期するため `PURGE` を推奨します。 |
| `application.clean-data.max-duration-minutes` | `180` | 1 回のクリーンアップの最大実行時間。 | 膨大な過去データを一括整理する場合のみ延長します。 |
| `application.data-maintenance.pool-guard.max-active-percent` | `70` | HikariPool 使用率がこの割合を超えると一括削除を一時待機。 | 本番トラフィックを保護します。 |
| `retention.workflow.enable` / `cron` | `true` / `0 0 2 * * ?` | 毎日のワークフロー保持クリーンアップ（02:00）。 | 閑散時間帯の cron に合わせて調整します。 |
| `retention.workflow.default-days` / `default-log-only` | `30` / `true` | 既定の保持日数とログのみ削除フラグ。 | UI からワークフロー別に個別設定も可能です。 |
| `application.workflow-delete.batch-timeout-seconds` | `120` (秒) | ワークフロー非同期削除のバッチあたりトランザクションタイムアウト（`v5.0.0.5+`）。 | 低速ストレージ上で数百万件の関連データを削除する場合のみ引き上げます。 |
| `export-config.log.max-rows-per-file` | `1000000` | ログエクスポート 1 ファイルあたりの最大行数。 | 大容量 Excel を開く際の負荷を抑えたい場合は引き下げます。 |
| `export-config.log.query-timeout-ms` | `900000` (15分) | ログエクスポート 1 回あたりの総タイムアウト（`v5.0.0.5+`）。 | **`hikari.leak-detection-threshold` より小さく**維持してください。 |
| `export-config.log.max-concurrent` / `export-config.queue.max-concurrent` | `4` / `8` | ノードあたりの同時エクスポート上限（`v5.0.0.5+`）。 | DB 接続と JVM ヒープの枯渇を防止します。 |

---

## 9. 外部 HTTP・Webhook・連携機能

| パラメーター | 既定値 | 用途 | 調整の目安と注意点 |
| --- | --- | --- | --- |
| `network.http.connect-timeout-ms` / `response-timeout-ms` | `15000` / `60000` (ms) | Trigger `Call API` および Agent Pool コールバックのタイムアウト（`v5.0.0.5+`）。 | 応答が遅い外部 API を呼ぶ場合のみ `response-timeout-ms` を引き上げます（最大 `120000`）。 |
| `network.http.max-conn-per-route` / `max-conn-total` | `20` / `100` | 外部 HTTP 接続プール上限。 | 多数の外部 API を同時呼び出しする場合は引き上げます。 |
| `network.webhook-http.connect-timeout-ms` / `response-timeout-ms` | `5000` / `10000` (ms) | Webhook 通知用の短いタイムアウト（`v5.0.0.5+`）。 | 応答しない Webhook 先によるスレッド占有を防ぐため短く維持します。 |
| `application.webhook.circuit-breaker.failure-threshold` | `5` | 障害中の Webhook を一時停止するまでの連続失敗回数（`v5.0.0.5+`）。 | 停止時間は `60000` ms から最大 `600000` ms まで指数的に延長されます。 |
| `application.webhook.rate-limiter.limit-for-period` | `5` | Webhook 1 件あたり 1 秒間の最大送信数（`v5.0.0.5+`）。 | 上限超過分はキュー滞留を防ぎ即時破棄されます。 |
| `data-service.enabled` / `insight.enabled` / `app-connect.enabled` | `false` | オプションモジュール（Data Service、Insights、Integration Service）の有効化。 | 有効化時は対応する `frontend-url` / `backend-url` も設定します。 |

---

## 10. ログ・文字コード・System Monitor・UI 設定

| パラメーター | 既定値 | 用途 | 調整の目安と注意点 |
| --- | --- | --- | --- |
| `logging.level.ROOT` | `ERROR` | アプリケーションのルートログレベル。 | 本番では `ERROR`（または `WARN`）を維持し、`DEBUG` を常用しないでください。 |
| `spring.servlet.encoding.charset` / `force-response` | `utf-8` / `true` | HTTP レスポンスの文字コードを UTF-8 に強制します。 | Spring Boot 4（`v5.x`）で日本語・ベトナム語を正しく表示するため必須です。 |
| `spring.servlet.multipart.max-file-size` / `max-request-size` | `200MB` / `200MB` | パッケージおよび添付ファイルの最大アップロードサイズ（`application.yml`）。 | 200 MB 超のパッケージを扱う場合は引き上げ、Tomcat の `maxPostSize` も合わせて調整します。 |
| `application.system-monitor.enabled` | `false` | **System Monitor** 画面を有効化（`v5.0.0.5+`）。 | オプトイン：全ノードで `true` に設定し Tomcat を再起動します。[System Monitor ユーザーガイド](/docs/center/latest/user-guide/how-to-use-by-function/operation-functions/system-monitor/system-monitor-guide.md) を参照してください。 |
| `calendar-setting.make-up-workday.sync-cron` / `time-zone` / `lookahead-days` | `0 5 0 * * *` / `""` / `14` | 振替出勤日スケジュールの日次同期設定。 | OS と業務のタイムゾーンが異なる場合は `time-zone`（例：`Asia/Tokyo`）を指定します。 |
| `settings.audit-logs.default-filter-days` / `max-filter-days` | `30` / `60` | 監査ログ検索・エクスポートの既定および最大期間（日数）。 | DB 負荷保護のため適切な上限を維持します。 |
| `help.*` | akaBot サポート・ドキュメント URL | 画面上部 **Help** メニューのリンク先。 | 社内ポータルや独自ドキュメントへ差し替える場合に編集します。 |
