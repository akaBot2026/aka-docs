---
title: "申請の提出"
description: "申請の入力が終わり、承認に提出したい。"
id: submit
sidebar_label: 申請の提出
sidebar_position: 8
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 申請の提出

申請の入力が終わり、承認に提出したい。

**利用する場面:**

- 申請の下書きが完成し、提出したい。

申請を下書きから承認フローに進めます。

## 始める前に

- **[ステップの入力チェック](create-draft.md#ステップの入力チェック)** — 作成フローの各ステップには必須項目があります。未入力の項目があると、Continue をクリックしたときに「Please fix the highlighted fields.」と表示されます。
- **申請の下書きが提出可能な状態である** まだの場合は、[申請を開始する](create-draft.md#申請を開始する) と [申請に入力する](create-draft.md#申請に入力する) を参照してください。

## 手順

1. 申請の下書きを **4 Review** で開き、ステータスが「Ready to submit」(1) になっていることを確認します。まだの場合は「There are unresolved checks.」と表示されます。

   ![ステップ 4 Review: (1) Ready to submit ラベル、(2) 費用ごとの Checks セクション、(3) Submit request ボタン](/static/img/submit-review-payment-module.webp)

2. **Checks** セクション (2) を確認し、提出を妨げる問題をすべて解決します。必須の証憑の不足 (「Missing required supporting documents: …」)、照合の未完了 (「Not reconciled. Attach supporting documents and reconcile.」)、照合の実行中 (「Reconciliation in progress. Submit when reconciliation is complete.」) などです。

3. **Submit request** (3) をクリックします。

4. システムは条件を再確認し、申請を Invoice Management の請求書と紐付け、勤務スケジュールに基づいて「Committed completion date」を設定します。続いて最初の承認ステップを開始し、承認者に通知し、支払申請書を封印 (電子署名) します。

5. ページに「Request submitted」と表示され、申請の詳細ページが開きます。ここから封印済みの書類一式をダウンロードできます。申請タイプに自動承認または自動却下の分岐がある場合、提出と同時に承認または却下されることがあります。

## トラブルシューティング

- 「Unable to submit request」と表示される、または提出できない場合は、[提出の条件](#提出の条件) を参照してください。申請はすでに下書きではないため、2 回目の提出は拒否されます。

## 提出の条件

申請書が未完成、請求書が重複、必須の証憑が不足、照合が未完了、または予算を超過している場合 (Block レベル) は提出できません。

サーバーは具体的なエラーコードを返します。画面の Review ステップでも同じルールが適用されます。

- **申請書** (API エラーコード `FORM_INCOMPLETE`): 必須項目が未入力 (予算がプロジェクト別の場合は Chargeable Project を含む)、費用または受取人がない、複数行の配分が金額と一致しない、または 2 つの費用明細で同じ請求書を使用しています。
- **証憑** (API エラーコード `BUNDLE_INCOMPLETE`): 必須の証憑が不足しているか、必須の照合ルールを満たしていません。照合が必須の申請タイプでは、一度も照合していない (またはファイルがない)、照合中、照合に失敗、最後の照合後に編集された (以前の結果は無視されます) 費用がある場合も提出できません。Invoice Management の請求書は、請求書の証憑として添付済みとみなされます。
- **予算** (API エラーコード `BUDGET_OVERRUN`): 申請タイプの Budget Check が **Block** の場合のみ提出できません。 **Warning** では「Submit anyway」ボタン付きのダイアログが表示されるだけです。
- **仮払精算** (API エラーコード `CLAIM_EXCEEDS_ADVANCE`): 精算額が仮払金の残額を超えています。
- **無効な申請タイプ** (API エラーコード `REQUEST_TYPE_DISABLED`): 無効になっている申請タイプでは、新しい申請を提出できません。
- **合計金額**: 受取人の合計は費用の合計と一致している必要があります。一致しない場合、**Submit request** が無効になり、「The total beneficiary amount must equal the total expenses.」と表示されます。
- **下書きの保存時**: 1 つの費用に設定できる請求書は 1 件だけです (API エラーコード `MULTIPLE_INVOICES`)。請求書を共有の証憑にすることはできません (API エラーコード `SHARED_INVOICE`)。

下書きまたは差し戻された申請を提出できるのは、作成者だけです。

## 関連ページ

- [請求書からの申請作成](../invoices/create-request.md) — Invoice Management で Ready の請求書を選択して Create Payment Request をクリックし、Request Type を選択して Create Payment Request をクリックします。請求書ごとに、下書きの費用が作成されます。
