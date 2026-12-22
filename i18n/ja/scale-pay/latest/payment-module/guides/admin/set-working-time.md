---
title: "勤務時間"
description: "処理期限の計算に使う勤務時間と休日を調整したい。"
id: set-working-time
sidebar_label: 勤務時間
sidebar_position: 5
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 勤務時間

処理期限の計算に使う勤務時間と休日を調整したい。

**利用する場面:**

- 勤務時間または祝日が正しくないため、処理期限が誤って計算されている。
- 勤務日と祝日を変更したい。

勤務時間と休日は、対応期限と完了予定期限の計算に使われます。

## 手順

1. サイドバーの **Administration** で **Working Time** (1) を開きます (管理者のみ)。

   ![Working Time ページ: (1) サイドバーの Working Time、(2) Weekly Working Hours タブ (月曜から金曜が勤務日として選択され、時間帯は 08:00–12:00 と 13:00–17:00)、Add Time Slot ボタン、週のグリッド。右上に Save ボタン](/static/img/set-working-time-payment-module.webp)

2. **Weekly Working Hours** タブ (2) の **Working Days** で、月曜から日曜の中から勤務日を選択します。**Working Hours** で共通の時間帯 (既定は 08:00–12:00 と 13:00–17:00) を編集し、必要に応じて **Add Time Slot** (2) をクリックします。

3. 特定の曜日だけ時間を変えるには、下の週のグリッドを使います。空いている部分をドラッグして時間帯を追加し、ブロックをドラッグして移動し、端をドラッグして長さを変更します。ブロックをクリックして **From**/**To** を編集するか **Delete Time Slot** で削除し、**Done** をクリックすることもできます。

4. **Holidays and Make-up Workdays** タブのカレンダー (**Year** または **Month** 表示) で、**Add Day** をクリックするかドラッグして日を選択します。**Name**、**Date**、**Type** (Holiday または Make-up Workday) を入力し、**Apply** をクリックします。既存の日をクリックすると、編集または削除できます。

5. **Save** (右上) をクリックします。変更は、保存後に計算される処理期限にのみ適用され、計算済みの期限は変わりません。

## トラブルシューティング

- **Save** が無効になっている: ページ上部の赤いメッセージを確認してください (「At least one day of the week must have working hours.」、終了が開始より前の時間帯、時間帯の重複、名前のない日など)。エラーのあるタブには「This tab has an error」と表示されます。
