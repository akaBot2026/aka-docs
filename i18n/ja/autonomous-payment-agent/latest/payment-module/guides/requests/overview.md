---
title: "申請"
description: "支払申請を作成し、費用と証憑を追加し、予算を確認してから承認に提出します。"
id: overview
sidebar_label: 申請
sidebar_position: 1
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 申請

支払申請を作成し、費用と証憑を追加し、予算を確認してから承認に提出します。

## このセクションのページ

- [申請の作成](create-draft.md) — 新しい支払申請を作成し、下書きとして保存したい。
- [請求書からの費用追加](add-invoice-expense.md) — 請求書ファイル (XML、PDF、画像) または Invoice Management に登録済みの請求書があり、それぞれを入力済みの費用明細に変換したい。
- [証憑一式のインポート](import-bundle.md) — 複数の請求書と証憑があり、費用明細をまとめて作成したい。
- [共有の証憑](add-documents.md) — 申請内のすべての費用明細に適用される契約書、見積書、支払通知書を添付したい。
- [配分の一括適用](apply-expense-defaults.md) — 明細ごとに選択せずに、申請内のすべての費用明細で同じ Budget Item と Cost Center (および Project) を使いたい。
- [予算チェック](check-budget.md) — 下書き中の申請が配分された予算を超えていないか知りたい。
- [申請の提出](submit.md) — 申請の入力が終わり、承認に提出したい。
- [差し戻された申請](resubmit-returned.md) — 差し戻された申請を修正し、承認者に再提出したい。
- [申請の複製](clone-request.md) — 却下された申請は編集できないため、元の内容を使って作り直したい。

## アップロードの上限

請求書からの追加: 1 回のアップロードで最大 50 件。証憑一式のインポート: 最大 50 ファイル、合計 100 MB。アシスタントへのアップロード: 1 ファイル最大 10 MB。

**Add from invoices**: Upload タブは .xml、.pdf、.docx、画像ファイルに対応し、1 回につき最大 50 ファイルです。上限を超えたファイルはスキップされ、「A maximum of 50 invoices can be uploaded at a time; N files were skipped.」と表示されます。Select from list タブでも、一度に選択できる請求書は最大 50 件です。 **Import document bundle**: 対応形式は .pdf、.docx、.xml、.png、.jpg、.jpeg、.webp、.gif、.zip で、上限は 50 ファイル、合計 100 MB です。どちらかの上限を超えると Import ボタンが無効になります (「A maximum of 50 files can be imported at a time…」「The document bundle is larger than 100 MB…」)。 **AI Assistant**: 1 ファイル最大 10 MB で、申請に添付されていないファイルはユーザーごとに最大 50 件です。上限に達すると、空きを作るために他の会話の最も古いファイルから削除されます。すでに 50 ファイルある会話には、それ以上アップロードできません。ファイルは既定で 24 時間後に自動削除されます。PDF と画像の読み取りには AI モデルの設定が必要ですが、XML の請求書はモデルがなくても読み取れます。
