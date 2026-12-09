---
id: trigger-v5
title: "トリガー (v5.0.0.4+)"
sidebar_label: "トリガー (v5.0.0.4+)"
sidebar_position: 7
description: "akaBot Center v5.0.0.4 および v5.0.0.5+ におけるトリガー機能のユーザーガイド（複数値条件、有効なスケジュール検索、Agent Pool アラート、トリガー履歴）。"
displayed_sidebar: centerSidebar
---

# トリガー (v5.0.0.4+)

:::info 旧バージョンをご利用の場合
**v5.0.0.4 未満** の akaBot Center をご利用の場合は、[トリガー（旧バージョン）](./trigger.md) をご覧ください。
:::

**トリガー** を使用すると、自動化環境で発生したイベントに応じて akaBot Center が自動的にアクションを実行できます。たとえば、タスク失敗時のメール通知、失敗タスクの自動再試行、キューへの新規アイテム追加時のタスク即時起動、Agent Pool に待機中のアイテムが多くなりすぎた際のアラート送信などが可能です。

akaBot Center は次の 3 種類のトリガーをサポートしています。

| トリガー種別 | 監視対象 | 主な利用例 |
| --- | --- | --- |
| **Task** | タスクの状態遷移（`Running`、`Pending`、`Stopping`、`Failed`、`Successful`、`Stopped`）や、待機・実行時間の超過 | タスク失敗時のメール通知、自動再試行、滞留タスクの停止、後続タスクの起動、外部システムへの API 呼び出し |
| **Queue** | 特定のキューへの新規アイテム追加 | 新しいアイテムがキューに入った直後にタスクまたはプロセスを自動起動 |
| **Agent Pool** | 1 つ以上の Agent Pool におけるキューアイテム件数のしきい値到達 | 未処理や失敗アイテムが上限を超えた際に、アラートを頻繁に繰り返し送信せずにメールアラートを送信 |

## バージョン別の変更内容

| バージョン | 主な変更点 |
| --- | --- |
| **`v5.0.0.4`** | - **1 つの条件で複数値を選択可能（`Is one of`）：** 1 つの条件（State、Agent、Agent Group、Workflow、Source、Agent Pool）で最大 **2,000** 件の値を選択でき、重複するトリガーを作成する必要がなくなりました。<br />- **条件サマリーの見やすさ向上：** 一覧画面で条件を読みやすく表示し、詳細画面では `+N Show more` / `Show less` で展開・折りたたみできます。 |
| **`v5.0.0.5`** | - **有効なスケジュールの絞り込みと検索：** **Source = SCHEDULE** を選択すると有効なスケジュールのみが一覧表示され、名前で直接検索できます。無効になったスケジュールを参照している既存トリガーも、詳細・編集画面でそのまま確認できます。<br />- **タイムアウト通知の信頼性向上：** 遅延または取りこぼされたタイムアウト通知を自動的に回復します。**Pending** と **Running** の両方を監視している場合も、それぞれの状態を独立して追跡します。<br />- **メール送信の安定化とクールダウン保護：** トリガーメールは一度にまとめてではなく間隔を空けて送信され、メールサーバーが一時的に混雑している場合は自動的に再送されます。Agent Pool アラートは **Alert Cooldown (Minutes)** を順守するため、重複したメールは届きません。<br />- **安全な Queue トリガー実行：** 各新規キューアイテムは 1 回のトリガー実行のみで処理されるため、同じアイテムでタスクが重複起動することはありません。<br />- **再試行回数が 0 のときの正しい動作：** **Maximum of retries** に `0` を設定した場合、再試行タスクは作成されません（以前は `0` でも最大 10 回再試行されていました）。 |

## 権限

トリガーを表示・管理するには、組織単位（Organization Unit：OU）に所属している必要があります。トリガーと履歴は常に所属する OU 内に限定されます。

| 操作 | 必要な権限 |
| --- | --- |
| トリガー一覧・詳細・履歴の閲覧 | Trigger — **View** |
| トリガーの作成・複製 | Trigger — **Create** |
| トリガーの編集 | Trigger — **Edit** |
| トリガーの有効化・無効化 | Schedule — **Edit** |
| トリガーおよび履歴の削除 | Trigger — **Delete** |
| Trigger Source でのスケジュール参照・検索 | Schedule — **View** |

## トリガーの管理

![トリガー一覧画面](/static/img/center-trigger-list.png)

1. 左側のナビゲーションメニューで **Automation** **`(1)`** を開き、**Triggers** タブ **`(2)`** を選択します。
2. **Search** ボックス **`(3)`** でトリガー名を検索できます。
3. **`+ Create New`** **`(4)`** をクリックして新しいトリガーを作成します。
4. 各行の **Action** アイコン **`(5)`** から次の操作を行えます。
   - **表示（目のアイコン）：** 読み取り専用の詳細画面と **Trigger History** を開きます。
   - **その他（`...`）：** **Edit**（編集）、**Clone**（同じ設定で複製作成）、**Activated / Deactivated**（有効化・停止）、**Delete**（削除）を選択できます。
   - 左端のチェックボックスで複数行を選択し、一括削除することも可能です。
5. 一覧の列 **`(6)`** で **Name**、**Component**（`Task`、`Queue`、`Agent Pool`）、**Conditions**、**Activities**、**Status**（`Activated` / `Deactivated`）、**Created date** を確認できます。

## 条件（Conditions）の設定

Task トリガーは次の 2 通りのいずれかで動作します。

- **即時トリガー（Immediate）：** タスクが選択した完了系の状態（`Stopping`、`Failed`、`Successful`、`Stopped`）のいずれかに変わった時点で発動します。
- **タイムアウトトリガー：** タスクが `Running` または `Pending` の状態のまま、設定した **Timeout (m)** を超えた場合に発動します。

条件のルール：

- 複数の条件行は **And** で結合されます（1 行目が **When**、2 行目以降が **And**）。すべての行を満たした場合にのみトリガーが発動します。
- 1 つの条件内で複数の値を選択すると、ラベルが **Equal** から **Is one of** に変わり、選択した値の **いずれか** に一致すれば条件を満たします（1 条件あたり最大 **2,000** 件、**`v5.0.0.4`** 以降）。

### Task トリガー — 複数条件ビルダー

![Task トリガーの条件設定](/static/img/center-trigger-create-conditions.png)

1. 一意の **Name**（`2`〜`125` 文字）を入力し、**Component = Task** **`(1)`** を選択します。
2. 1 行目の条件 **`(2)`** で **State** を選択し、1 つ以上の状態を指定します（例：`Running` と `Pending` を選ぶと **Is one of `2 selected`** と表示されます）。
3. 処理中の状態（`Running` または `Pending`）を選択した場合は、**Timeout (m)** **`(3)`** に分数（例：`15` 分）を入力します。
   - 完了系の状態（`Stopping`、`Failed`、`Successful`、`Stopped`）を選択した場合は、任意で時間帯（**From**、**To**、**Time Zone**）を設定できます。
   - *注意：* 処理中の状態（`Running`、`Pending`）と完了系の状態を同じトリガーに混在させることはできません。
4. 赤色の **`+`** ボタン **`(4)`** をクリックして **And** 条件（**Workflow**、**Agent**、**Agent Group**、**Source** など）を追加するか、ゴミ箱アイコンで行を削除します。

| 条件 | 動作 | ルールと注意点 |
| --- | --- | --- |
| **State** | 1 つ以上のタスク状態（`Running`、`Pending`、`Stopping`、`Failed`、`Successful`、`Stopped`）を監視します。 | 処理中の状態（`Running`、`Pending`）と完了系の状態は混在できません。 |
| **Agent** | 選択した 1 つ以上の Agent で実行されるタスクに一致します。 | **Agent Group** とは併用できません。 |
| **Agent Group** | 選択した 1 つ以上の Agent Group に属するタスクに一致します。 | **Agent** とは併用できません。 |
| **Workflow** | 選択した 1 つ以上の Workflow に一致します。 | **Agent Group** を同時に選択した場合、すべての Workflow は選択した Agent Group のいずれかに属している必要があります。 |
| **Source** | タスクの起動方法で一致を判定します。**SCHEDULE**（スケジュールにより自動実行されたタスク）または別の **TRIGGER**（別のトリガーによって起動されたタスク）です。 | **Value** を空欄にすると、*すべて* のスケジュールまたは *すべて* のトリガーに一致します。 |

### Source での有効スケジュール絞り込みと検索 *(新機能：`v5.0.0.5`)*

![Source でのスケジュール検索](/static/img/center-trigger-source-schedule.png)

1. **Source** 条件を追加し、**`SCHEDULE`** **`(1)`** を選択します。
2. **Value** ドロップダウンを開き、**Search** ボックス **`(2)`** にスケジュール名を入力して検索します。
3. 一覧 **`(3)`** から 1 つ以上の有効なスケジュールを選択します（**Check all** / **Clear all** も利用可能）。

:::tip 無効化・削除された項目について
無効になったスケジュールを参照している既存トリガーを開いた場合でも、該当スケジュールはそのまま表示されます。削除済みの項目は `#id (deleted)` として表示されます。
:::

### Queue トリガー

- **Component = Queue** を選択します。
- 監視対象の **Queue** を 1 つ選択します（**When Queue Equal**）。Queue トリガーは **1 つ** のキューのみを監視し、新規アイテムが追加されると設定した **Start task** または **Start Process** を自動実行します。

### Agent Pool トリガー

![Agent Pool トリガーの作成](/static/img/center-trigger-agent-pool.png)

1. **Component = Agent Pool** **`(1)`** を選択します。
2. 監視対象の **Agent Pool**（複数選択可）と、集計対象とする **Queue Status**（`New`、`InProgress`、`Successful`、`Failed`）を選択します **`(2)`**。複数選択した場合は件数が合算されます。
3. **Queue Item Threshold**（発動に必要な最小件数、初期値 `5`）と **Alert Cooldown (Minutes)**（連続アラートの最小待機分数、初期値 `10`）を設定します **`(3)`**。
4. **Send Mail** アクティビティ **`(4)`** の **Notify** ボタンから通知メールを設定します。

## アクティビティ（Activities）の設定

![トリガーのアクティビティ設定](/static/img/center-trigger-activities.png)

1 つ以上のアクティビティを設定できます（1 行目が **Then**、2 行目以降が **And**）。トリガー発動時、設定されたすべてのアクティビティが実行されます。

1. **Send Mail** **`(1)`**：**Notify** をクリックし、**Send To**、**Subject**、**Body** を入力します（下記の動的プレースホルダーが利用可能）。
2. **Retry** **`(2)`**：**Maximum of retries**（`0`〜`10,000`）を入力します。**`v5.0.0.5`** 以降、`0` を設定すると再試行タスクは作成されません。
3. **Call API** **`(3)`**：**Config** をクリックし、**API** URL、**Method**（`GET`、`POST`、`PUT`、`DELETE`）、**Headers**、**Retry Count**、任意の **Data transformation script** を設定します。
4. **Start task** **`(4)`**：**Agent** と **Workflow** を選択します。赤色の **`+`** ボタンでアクティビティを追加できます。

### 利用可能なアクティビティ一覧

| アクティビティ | Task | Queue | Agent Pool | 設定項目 |
| --- | :---: | :---: | :---: | --- |
| **Send Mail** | 可 | — | 可 | **Send To**、**Subject**、**Body**（**Notify** ボタンから設定）。 |
| **Start task** | 可 | 可 | — | **Agent**（Task では必須、Queue では任意）および **Workflow**（必須）。 |
| **Stop task** | 可 | — | — | トリガーを発動させたタスクを停止します。 |
| **Stop specific task** | 可 | — | — | **Agent**、**Workflow**、またはその両方（いずれか 1 つ以上必須）。 |
| **Delete task** | 可 | — | — | トリガーを発動させたタスクを削除します。*（State に `Running` が含まれる場合は非表示。）* |
| **Retry** | 可 | — | — | **Maximum of retries**（`0`〜`10,000`、`0` は再試行なし）。 |
| **Schedule** | 可 | — | — | 対象の **Schedule** と操作（**Enable** または **Disable**）。 |
| **Start Process** | 可* | 可* | — | 公開済みの **Process Name**。*（Process Builder が有効な場合のみ表示。）* |
| **Call API** | 可 | — | — | **API** URL、**Method**、**Headers**、**Retry Count**、任意の **Data transformation script**（**Config** から設定）。 |

### メール用動的プレースホルダー

**Send Mail** の件名や本文に次のプレースホルダーを挿入すると、送信時に実際の値が自動入力されます。

**Task トリガー用：**

| プレースホルダー | 置換される内容 |
| --- | --- |
| `${jobId}` | タスクの ID |
| `${jobState}` | タスクの状態（例：`Failed`） |
| `${startTime}` / `${endTime}` | タスクの開始時刻 / 終了時刻 |
| `${workFlowId}` / `${workFlowName}` / `${workFlowVersion}` | Workflow の ID、名前、バージョン |
| `${agentId}` / `${agentName}` / `${agentGroupName}` | Agent の ID と名前、およびその Agent Group 名 |
| `${jobKey}`、`${errorAndOtherInfo}`、`${schedulesName}`、`${userName}` | タスク、スケジュール、ユーザーに関するその他の情報 |

**Agent Pool トリガー用：**

| プレースホルダー | 置換される内容 |
| --- | --- |
| `${agentPoolName}` / `${agentPoolKey}` | Agent Pool の名前とキー |
| `${queueName}` | Queue の名前 |
| `${status}` / `${totalItem}` | 集計対象の Queue Status と合計アイテム数 |

## トリガー詳細と履歴の確認

![トリガー詳細と履歴画面](/static/img/center-trigger-detail-history.png)

任意のトリガー行にある **表示（目のアイコン）** をクリックすると詳細画面が開きます。

1. **ヘッダー** **`(1)`**：**Name**、**Component**、および **Activated** スイッチを表示します。
2. **CONDITIONS** **`(2)`**：設定済みの条件を表示します。多数の値を選択している場合は **`+N Show more`** / **`Show less`** で展開・折りたたみできます。
3. **ACTIVITIES** **`(3)`**：設定済みのアクションを表示します。**Back** ボタンおよび **`...`** メニュー（**Edit**、**Clone**、**Activated / Deactivated**、**Delete**）を利用できます。
4. **Trigger History** **`(4)`**：過去の実行履歴を **Created date**、**Status**（`Successful`、`Failed`、`Pending` など）、**Automation** 詳細とともに表示します。チェックボックスで不要な履歴を削除できます。

## 入力検証ルール

トリガー保存時、akaBot Center は次のルールを検証します。

- **名前の一意性：** `2`〜`125` 文字で、同じ OU 内で重複しない名前にする必要があります。
- **条件の重複禁止：** 各条件種別（**State**、**Workflow**、**Agent**、**Agent Group**、**Source**）は 1 トリガーにつき 1 回のみ使用できます。
- **Agent と Agent Group の排他：** 同じトリガー内で **Agent** と **Agent Group** を同時に使用できません。
- **状態のグループ分け：** 処理中の状態（`Running`、`Pending`）と完了系の状態（`Stopping`、`Failed`、`Successful`、`Stopped`）は混在できません。
- **時間帯の順序：** **From** に **To** より後の時刻は設定できません。
- **Workflow と Agent Group の整合性：** 両方を選択した場合、すべての Workflow は選択した Agent Group のいずれかに属している必要があります。
- **最大選択数：** 各複数選択条件では最大 **2,000** 件まで選択できます。
- **Queue の上限：** **Queue** トリガーは **1 つ** のキューのみ監視できます。
- **Stop Specific Task：** **Agent** または **Workflow** のいずれか 1 つ以上が必須です。

## よくある質問とトラブルシューティング

### Source のドロップダウンにスケジュールが表示されないのはなぜですか？
**`v5.0.0.5`** 以降、**Source = SCHEDULE** は既定で **有効な** スケジュールのみを表示します。スケジュールが有効化されているか確認するか、ドロップダウン内の **Search** ボックスにスケジュール名を入力して検索してください。

### Retry トリガーで再試行タスクが作成されないのはなぜですか？
次の 3 点を確認してください。
1. **Maximum of retries** が `1` 以上になっているか（**`v5.0.0.5`** 以降、`0` は再試行なし）。
2. 対象 Agent が別の `Pending` または `Running` タスクを実行中でないか。
3. Agent と Workflow のライセンスが有効か（無効な場合は **Trigger History** に理由が記録されます）。

### Agent Pool の 2 回目の急増時にアラートメールがすぐ届かないのはなぜですか？
Agent Pool トリガーは **Alert Cooldown (Minutes)** を適用しており、直前のアラートメールが送信処理中の間も重複送信を防止します。前回の送信時刻は **Trigger History** で確認できます。

### 即時実行の Task トリガーが `Failed`（`SKIPPED` メッセージ付き）になるのはなぜですか？
システムが高負荷でタスクイベントが **30 分**（既定）を超えて遅延した場合、古いアクションの誤実行を防ぐため、*即時* トリガー（タスクの状態変化で発動するトリガー）は意図的にスキップされます。*タイムアウト* トリガー（タスクが一定の状態に長く留まった場合に発動するトリガー）は、このチェックではスキップされません。

### 祝日振替で延期されたスケジュールに対して Pending タイムアウトが発動しないのはなぜですか？
スケジュールの実行日が祝日に当たり、タスクが翌営業日へ延期された場合、そのタスクは新しい開始時刻になるまでタイムアウト判定の対象外となります。また、停止処理中のタスクも対象外です。

### メールサーバーが一時的に利用できない場合はどうなりますか？
トリガーメールはバックグラウンドで速度調整と自動再試行を行いながら送信されます。一時的なメールサーバー障害はタスク実行を妨げることなく自動的に再試行されます。
