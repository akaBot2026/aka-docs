---
title: "請求書からの申請作成"
description: "Invoice Management で処理済みの請求書を複数選択し、請求書ごとに費用明細を持つ支払申請を作成したい。"
id: create-request
sidebar_label: 請求書からの申請作成
sidebar_position: 6
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 請求書からの申請作成

Invoice Management で処理済みの請求書を複数選択し、請求書ごとに費用明細を持つ支払申請を作成したい。

**利用する場面:**

- Invoice Management で、まだ支払申請に追加されていない請求書を支払いたい。
- 仕入先の複数の請求書を 1 つの支払申請にまとめたい。

請求書から費用明細が入力された状態で、申請が下書きとして作成されます。確認して残りを入力し、[申請を開始する](../requests/create-draft.md#申請を開始する) の手順で提出します。

## 始める前に

- **[請求書の閲覧範囲](find-invoice.md#請求書の閲覧範囲)** — アップロードした請求書は、アップロードした人の部門に属します。メール、AkaConnect、電子インボイスポータル、APA パイプラインからの請求書は、そのメールボックスまたはアカウントで選択した部門に属します。受領部門が選択されていない場合 (**All units**) は **Unallocated** で待機します ([請求書の割り当て](allocate-unit.md) を参照)。その部門と上位部門のメンバーが閲覧でき、管理者とオペレーターはすべての部門を閲覧できます。
- **請求書のステータスが Ready である** まだの場合は、[止まった請求書に対応する](review-check.md#止まった請求書に対応する) を参照してください。

## 手順

1. **Invoice Management** を開き、**No Payment Request Created** タブに移動します。

2. 支払う Ready の請求書の行頭にあるチェックボックス (2) を選択します (最大 50 件)。ヘッダーのチェックボックスを選択すると、ページ上のすべての請求書を選択できます。操作バーに「N selected」と表示されます。

   ![No Payment Request Created タブ: (2) 2 件の Ready の請求書のチェックボックスがオン、操作バーに 2 selected と Deselect が表示、(3) Create Payment Request ボタン](/static/img/create-request-select.webp)

3. **Create Payment Request** (3) をクリックします。**Select Request Type** ダイアログが開きます。

4. **Request Type** (4) を選択し、必要な概要項目 (申請の目的、支払先など) を入力します。

   ![Select Request Type ダイアログ: (4) Request Type 欄、Request Purpose 欄と Payee 欄、(5) Create Payment Request ボタン](/static/img/create-request-dialog.webp)

5. **Create Payment Request** (5) をクリックします。文書番号の付いた申請の下書きが作成され、入力した項目が反映された状態で **Create Process** の **Overview** ステップが開きます。申請の合計は、請求書の合計と等しくなります。

6. **Continue** をクリックして **Expense Details** に進みます。請求書ごとに、請求書番号、説明、合計が入力された費用明細が表示されます。内容を確認・編集し、通常の申請作成と同じように [申請に入力する](../requests/create-draft.md#申請に入力する) の手順を進め、[申請の提出](../requests/submit.md) の手順で提出します。

## 結果

- [申請を開始する](../requests/create-draft.md#申請を開始する) — 申請は作成フロー内で Draft ステータスになっており、文書番号が付いています。

## トラブルシューティング

- チェックボックスまたは Create Payment Request ボタンが無効になっている場合や、「Some invoices are still being processed」/「Invoice is already included in payment request …」と表示される場合は、[申請作成のルール](#申請作成のルール) を参照してください。
- 完了前にページを閉じても、下書きは作成済みです。**Payment Requests** → **My Requests** から開き直してください。

## 申請作成のルール

選択できるのは Ready の請求書だけで、1 つの申請につき最大 50 件です。請求書に対応した申請タイプのみ使用できます。

- 選択できるのは **Ready** ステータスの請求書だけです。別の支払申請 (却下された申請など) に含まれている請求書も、Ready であれば再度選択できます。提出時に Ready でない請求書がある場合は、「Some invoices have not finished processing」と表示されます。
- 1 つの申請に含められる請求書は最大 50 件です。50 件に達すると、残りのチェックボックスは無効になります。
- **Select request type** ダイアログには、費用明細で請求書を使う、公開済みの申請タイプだけが表示されます。該当するタイプがない場合、**Create payment request** ボタンは無効になり、「No request types support invoices」と表示されます。
- 進行中の申請に含まれている請求書では、支払申請を作成できません。「Invoice is already included in payment request …」と表示されます。
- 支払申請に含まれている請求書の内容はロックされ、編集できません (「Invoice is already included in a payment request and cannot be edited.」)。
