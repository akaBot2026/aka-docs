---
id: schedule-cloud
title: "スケジュール (Center Cloud)"
sidebar_label: "スケジュール (Center Cloud)"
sidebar_position: 6
description: "akaBot Center Cloud でのスケジュールの作成と管理、Quartz cron 式 (Advanced の繰り返し設定)、および Holiday settings について説明します。"
displayed_sidebar: centerSidebar
---

# スケジュール (Center Cloud)

**akaBot Center Cloud** の **Schedule** では、割り当てられたエージェント上で、計画した時刻または一定の間隔でワークフローを自動的に実行できます。**Schedule** ページでは、スケジュールの作成、編集、有効化、無効化、削除ができます。また、**Holiday settings** で組織全体の休日を設定できます。

**cron 式について知りたい場合:** [Advanced の繰り返し設定 (cron 式)](#4-advanced-の繰り返し設定-cron-式) を参照してください。**オンプレミス版の Center をご利用の場合:** [オンプレミス版との違い](#5-オンプレミス版との違い) を参照してください。

Schedule ページを開くには、左側のナビゲーションメニューで **Automation > Schedule** をクリックします。ページには 2 つのサブタブがあります。

- **Schedule**: すべてのスケジュールを表示し、管理します。
- **Holiday settings**: スケジュールで使用する休日を管理します。

![Center Cloud Schedule listing page](/static/img/center-cloud-schedule-list.png)

## 1. スケジュール一覧の概要

**Schedule** テーブルには、設定済みのすべてのスケジュールが一覧表示されます。**+ Create New** ボタンとフィルターコントロール (**Search**、**Choose agent**、**Choose workflow**) も表示されます。

| 列 | 説明 |
| --- | --- |
| **Checkbox** | 1 つ以上のスケジュールを選択して、まとめて **Delete** します。ヘッダーのチェックボックスを選択すると、現在のページのすべてのスケジュールが選択されます。 |
| **Action** | 各スケジュールのクイックアクションです。**View** (目のアイコン) をクリックすると詳細を表示できます。**`...`** をクリックすると、アクションメニュー (**Edit**、**Clone**、**Start Now**、**Disabled**、**Delete**) が開きます。 |
| **Name** | スケジュールの名前です (並べ替え可能)。 |
| **Agent Group** | ワークフローに関連付けられたエージェントグループです。 |
| **Workflow** | スケジュールによって実行されるワークフローです。 |
| **Version** | akaBot Center Cloud に公開され、実行されるパッケージのバージョンです。 |
| **Status** | スケジュールの現在のステータスです (`Scheduled`、`Disabled`、`Complete` など)。 |
| **Start Time** | 設定されたスケジュールの開始日時です。 |
| **End Time** | 設定されている場合、スケジュールの終了日時です。 |
| **Next Run Time** | 次回の実行予定日時です。 |
| **Last Run Time** | 直近の実行日時です。 |
| **Trigger Details** | 繰り返しルールを人が読める形で要約したものです。 |
| **Created By** | スケジュールを作成したユーザーです。 |

### スケジュールの検索とフィルター

| フィルター | 説明 |
| --- | --- |
| **Search** | キーワード (スケジュール名) でスケジュールを検索します。 |
| **Choose agent** | 特定のエージェントに割り当てられたスケジュールで絞り込みます。 |
| **Choose workflow** | 特定のワークフローに関連付けられたスケジュールで絞り込みます。 |

---

## 2. スケジュールの作成と編集

Schedule 一覧ページで **+ Create New** をクリックすると、**Create a new schedule** ダイアログが開きます。

### 基本情報

| 項目 | 必須 | 説明 |
| --- | --- | --- |
| **Name** | はい | スケジュールの一意の名前です。 |
| **Workflow** | はい | **Choose workflow** ドロップダウンから、実行するワークフローを選択します。 |
| **Time Zone** | はい | スケジュールの評価に使用する IANA タイムゾーンを選択します (例: `(UTC+7:00) Asia/Bangkok`)。 |

基本項目を入力したら、以下の 4 つのタブを設定し、**Save** をクリックします (変更を破棄する場合は **Cancel** をクリックします)。

### タブ 1: Trigger

**Recurrence** のオプションを選択して、スケジュールを実行するタイミングを定義します。繰り返しモードでは、Center Cloud が **"When will the sessions start?"** のプレビューを表示し、選択した **Time Zone** での次の 2 回の実行日時を示します。

![Center Cloud Create a new schedule - Trigger tab](/static/img/center-cloud-schedule-create-trigger.png)

| Recurrence | 項目 | 説明 |
| --- | --- | --- |
| **Once** | `Start Date*`、`At` (`HH:mm`) | 指定した日時に、ワークフローを 1 回だけ実行します。 |
| **Minutes** | `Start Date*`、`End Date`、`Every [N] minute(s)` | 開始日から終了日までの間、*N* 分ごとに繰り返し実行します。 |
| **Hourly** | `Start Date*`、`End Date`、`Every [N] Hours` | 開始日から終了日までの間、*N* 時間ごとに繰り返し実行します。 |
| **Daily** | `Start Date*`、`End Date`、`At` (`HH:mm`) | 指定した時刻に、1 日 1 回実行します。 |
| **Weekly** | `Start Date*`、`End Date`、`Every day at` (`HH:mm`)、曜日のチェックボックス (`Monday`–`Sunday`) | 選択した曜日の指定時刻に実行します。 |
| **Monthly** | `Start Date*`、`End Date`、`At` (`HH:mm`)、`On` (`Day` または `The` の序数 + 曜日)、月のチェックボックス (`January`–`December`) | 選択した月の、特定の日付、または「第 1 月曜日」のような相対的な曜日に実行します。 |
| **Advanced** | `Start Date*`、`End Date`、`Cron Expression*` | Quartz cron 式に従って実行します。詳細は、後述の [Advanced の繰り返し設定 (cron 式)](#4-advanced-の繰り返し設定-cron-式) を参照してください。 |

### タブ 2: ExecutionTarget

スケジュールされたワークフローを実行する個別のエージェントを選択します (`Name`、`Machine name`、`Status`)。

![Center Cloud Create a new schedule - ExecutionTarget tab](/static/img/center-cloud-schedule-create-execution-target.png)

### タブ 3: Parameters

**Add** をクリックし、**Parameter Name**、**Type**、**Value** を指定して、このスケジュール用のワークフロー入力パラメータを定義または上書きします。

![Center Cloud Create a new schedule - Parameters tab](/static/img/center-cloud-schedule-create-parameters.png)

### タブ 4: Holiday settings

スケジュールされた実行が、設定済みの休日に当たる場合の動作を設定します。

![Center Cloud Create a new schedule - Holiday settings tab](/static/img/center-cloud-schedule-create-holiday-settings.png)

- **When executing a scheduled task on Holiday, Agents will:** (休日にスケジュールされたタスクを実行する場合、エージェントは次のように動作します。)
  - **Continue with the scheduled task** *(デフォルト)*: 日付が休日に設定されていても、通常どおり実行します。
  - **Skip the task on holiday**: 設定済みの休日には実行をスキップします。**Also skip** を使用すると、スキップする曜日を追加で選択できます。
  - **Delay the task until the next workday**: 実行を次の営業日まで延期します。**Also Delay** を使用すると、延期する曜日を追加で選択できます。
    - **At (hh:mm)**: 延期された実行を開始する時刻です。たとえば、スケジュールが 07:00 に実行されるよう設定されていて、**At** が 09:00 に設定されている場合、休日のために延期された実行は 09:00 に開始されます。

---

## 3. Holiday settings

休日は **Automation > Schedule > Holiday settings** で一元的に管理し、スケジュールのダイアログの **Holiday settings** タブでスケジュールごとに適用します。

![Center Cloud Holiday settings listing page](/static/img/center-cloud-schedule-holiday-settings-list.png)

- 設定済みの休日を **Year** で絞り込みます。
- テーブルの列: `Checkbox`、`Action`、`Date`、`Day`、`Name`。

### 休日の作成

1. **Automation > Schedule > Holiday settings** に移動し、**+ Create New** をクリックします。
2. **Create a holiday** ダイアログで、次の項目を入力します。
   - **Holiday name\***: 休日の表示名です (例: `New Year's Day`)。
   - **From date\***: 休日の日付または日付の範囲です。
3. **Save** をクリックします。

![Center Cloud Create a holiday dialog](/static/img/center-cloud-schedule-holiday-create.png)

---

## 4. Advanced の繰り返し設定 (cron 式)

**Recurrence** を **Advanced** に設定すると、**Cron Expression** を使用して、独自の繰り返しスケジュールを定義できます。あわせて、**Start Date** (`DD/MM/YYYY`)、任意の **End Date**、**Time Zone**、**Holiday settings** を設定します。

たとえば、`0 0 9 ? * MON-FRI` は、選択した **Time Zone** で、月曜日から金曜日の 09:00:00 にワークフローを実行します。

![Center Cloud Create a new schedule with Advanced Recurrence](/static/img/center-cloud-schedule-advanced-cron.png)

### 4.1. cron 式の形式

akaBot Center Cloud は、バックエンドで **Quartz Scheduler (`CronTrigger`)** を使用します。有効な cron 式は、**必須の 6 つのフィールド** と **任意の 1 つのフィールド (`Year`)** で構成され、1 つの半角スペースで区切ります。

```text
<Seconds> <Minutes> <Hours> <Day of Month> <Month> <Day of Week> [Year]
```

:::important 6 つまたは 7 つのフィールドを使用してください。5 フィールドの Unix cron は使用しないでください。
- `Seconds` は **最初のフィールド** で、**必須** です。特定の分に実行するスケジュールでは、`0` を指定します (例: `0 0 9 ? * MON-FRI`)。
- **5 フィールドの Unix cron 式 (例: `0 9 * * 1-5`) は入力しないでください。** プレビュー (*"When will the sessions start?"*) は `Seconds = 0` とみなして 5 フィールドの式を受け付けますが、Center Cloud は入力内容を `Seconds` を追加せずに **そのまま** バックエンドに送信するため、5 フィールドの式は Quartz バックエンドで失敗する可能性があります。
:::

| 位置 | フィールド | 必須 | 指定できる値 | 使用できる特殊文字 |
| --- | --- | --- | --- | --- |
| 1 | **Seconds** (秒) | はい | `0–59` | `, - * /` |
| 2 | **Minutes** (分) | はい | `0–59` | `, - * /` |
| 3 | **Hours** (時) | はい | `0–23` (24 時間形式) | `, - * /` |
| 4 | **Day of Month** (日) | はい | `1–31` | `, - * ? / L W` |
| 5 | **Month** (月) | はい | `1–12` または `JAN–DEC` | `, - * /` |
| 6 | **Day of Week** (曜日) | はい | `SUN–SAT` *(推奨)* または `1–7` (`1 = SUN`、`7 = SAT`) | `, - * ? / L #` |
| 7 | **Year** (年) | いいえ | `1970–2099` | `, - * /` |

### 4.2. 手順: cron 式を使用したスケジュールの作成

この例では、平日の 09:00 にワークフローを実行し、休日の扱いも設定します。

1. *(任意)* **Automation > Schedule > Holiday settings > + Create New** で、組織の休日を追加します。
2. **Automation > Schedule > + Create New** に移動します。
3. **Name** を入力し、**Workflow** (**Choose workflow**) を選択して、対象の **Time Zone** を選択します (例: `(UTC+7:00) Asia/Bangkok`)。
4. **Trigger** タブで次の操作を行います。
   - **Recurrence** を **Advanced** に設定します。
   - **Start Date** (および任意の **End Date**) を設定します。
   - **Cron Expression** に `0 0 9 ? * MON-FRI` を入力します。
   - **When will the sessions start?** に表示される次の 2 回の日時を確認します。
5. **ExecutionTarget** タブで、対象のエージェントを選択します。
6. **Holiday settings** タブで、**Skip the task on holiday** を選択します (休日の後もバッチを実行する必要がある場合は **Delay the task until the next workday** を選択します)。
7. **Save** をクリックします。

### 4.3. よく使う cron 式のサンプル

すべてのサンプルは、**Seconds** を含む **6 フィールドの Quartz 形式** で、スケジュールの **Time Zone** で評価されます。

| ユースケース | cron 式 | 推奨する Holiday 設定 | 動作 |
| --- | --- | --- | --- |
| 15 分ごと (24 時間 365 日の監視) | `0 0/15 * * * ?` | **Continue with the scheduled task** | 毎時 `:00`、`:15`、`:30`、`:45` に実行します。休日も実行します。 |
| 30 秒ごと | `0/30 * * * * ?` | **Continue with the scheduled task** | 毎分の `:00` 秒と `:30` 秒に実行します (`Seconds` フィールドの例です)。 |
| 平日 (月〜金) の営業時間 (08:00〜17:00) に毎時 | `0 0 8-17 ? * MON-FRI` | **Skip the task on holiday** | 平日の 08:00〜17:00 に毎時実行します。設定済みの休日はスキップします。 |
| 平日 (月〜金) の 09:00 に毎日 | `0 0 9 ? * MON-FRI` | **Skip the task on holiday** | 月〜金の 09:00:00 に実行します。設定済みの休日はスキップします。 |
| 毎日 08:30 (休日は延期) | `0 30 8 * * ?` | **Delay the task until the next workday** | 毎日 08:30:00 に実行します。休日に当たる場合は、次の営業日に延期します。 |
| 平日 (月〜金) の 09:00 と 14:30 の 1 日 2 回 | 2 つのスケジュールを作成します: `0 0 9 ? * MON-FRI` と `0 30 14 ? * MON-FRI` | **Skip the task on holiday** | 営業日の `09:00:00` と `14:30:00` にのみ実行します (`0 0,30 9,14 ? * MON-FRI` を 1 つにまとめると、09:00、09:30、14:00、14:30 の 4 回実行されます)。 |
| 毎週月曜日の 07:00 | `0 0 7 ? * MON` | **Delay the task until the next workday** | 毎週月曜日の 07:00:00 に実行します。月曜日が休日の場合は、次の営業日に実行します。 |
| 毎月 1 日の 06:00 | `0 0 6 1 * ?` | **Delay the task until the next workday** | 毎月 1 日の 06:00:00 に実行します。1 日が休日の場合は、次の営業日に実行します。 |
| 月末 (毎月の最終日の 18:00) | `0 0 18 L * ?` | **Delay the task until the next workday** | `L` により、28/29/30/31 日の月末を自動的に調整します。最終日が休日の場合は延期します。 |
| 毎月第 1 月曜日の 09:00 | `0 0 9 ? * MON#1` | **Delay the task until the next workday** | 毎月第 1 月曜日の 09:00:00 に実行します。3 文字表記の `MON#1` を使用するため、プレビューと Quartz の結果が一致します。 |
| 四半期 (1 月、4 月、7 月、10 月の 1 日の 00:00) | `0 0 0 1 1,4,7,10 ?` | **Continue with the scheduled task** | 各四半期の初日の 00:00 に実行します。 |

### 4.4. 確実に設定するためのルール

**Advanced** のスケジュールを保存する前に、**Cron Expression** ボックスの下に表示される **"When will the sessions start?"** のプレビューを確認してください。

:::warning 守るべきルール
1. **Day of Month または Day of Week のどちらかに `?` を使用する:** 使用しない方のフィールドに `?` を指定します (例: 毎月 15 日は `0 0 9 15 * ?`、平日は `0 0 9 ? * MON-FRI`)。
2. **曜日は数字ではなく 3 文字の曜日名 (`SUN`–`SAT`) を使用する:** Quartz は曜日を `1 = SUN ... 7 = SAT` で数えますが、UI のプレビューは Unix の数え方 (`0` / `7 = SUN`、`1 = MON ... 6 = SAT`) を使用します。たとえば、`0 0 9 ? * 2#1` は UI では月曜日ではなく第 1 **火曜日** としてプレビューされますが、`0 0 9 ? * MON#1` は、UI のプレビューとバックエンドのスケジューラーの両方で第 1 **月曜日** として評価されます。
3. **保存する前にプレビューを確認する:** *"The first session will start at ..."* と *"The second session will start at ..."* が、選択した **Time Zone** での想定どおりの実行日時と一致していることを確認してください。
:::

:::note Center Cloud の入力ボックスの制限事項
- **`W` は使用できません。** `W` を入力すると (例: `0 0 9 15W * ?`)、検証エラー `Invalid characters, got value: 15W` が表示されます。
- **`Year` フィールドはプレビューでは無視されます。** 将来の年を指定しても (例: `0 0 9 ? * MON-FRI 2027`)、プレビューには現在の年の日付が表示されます。スケジュールが有効となる期間を制限するには、代わりに **Start Date** と **End Date** を使用してください。
:::

### 4.5. 特殊文字のリファレンス

| 文字 | 意味 | 使用できるフィールド | 例 |
| --- | --- | --- | --- |
| `*` | すべての値 ("all") | すべてのフィールド | `0 * * * * ?` (毎分) |
| `?` | 特定の値を指定しない (Day of Month と Day of Week の一方を指定する場合、もう一方に必須) | Day of Month、Day of Week | `0 0 9 ? * MON-FRI` |
| `-` | 値の範囲 (両端を含む) | すべてのフィールド | `MON-FRI`、`9-17` |
| `,` | 特定の値のリスト | すべてのフィールド | `MON,WED,FRI`、`0,30` |
| `/` | 開始値からの増分 (`start/step`) | すべての数値フィールド | `0 0/15 * * * ?` (`:00` から 15 分ごと) |
| `L` | 月の最終日、または月の最後の指定曜日 (`<day>L`) | Day of Month、Day of Week | `0 0 18 L * ?` (毎月の最終日の 18:00) |
| `#` | 月の第 N 回目の曜日 (`<day>#<N>`) | Day of Week | `0 0 9 ? * MON#1` (毎月第 1 月曜日の 09:00) |
| `W` | 指定した日に最も近い平日 (月〜金) | Day of Month *(Center Cloud の入力ボックスでは使用できません。4.4 の制限事項を参照してください)* | `0 0 9 15W * ?` |

---

## 5. オンプレミス版との違い

オンプレミス版の akaBot Center ([スケジュール](./schedule.md) を参照) と比べて、Center Cloud のスケジュールには次の違いがあります。

- **ExecutionTarget** には個別の **エージェント** のみが一覧表示されます。**Agent Pool** のターゲットタイプはありません。Center Cloud でワークフローをエージェントプールで実行するには、[エージェントプール](../../../agent-pool.md) を参照してください。
- 休日の管理は **Holiday settings** タブで行います。**Holiday** のエントリのみサポートされます。**Make-up Workday** およびカレンダーの一括インポート/エクスポートは Center Cloud では利用できません。
- 無効な cron のトークンについては、入力ボックスのすぐ下に詳細なパーサーメッセージが表示されます。
