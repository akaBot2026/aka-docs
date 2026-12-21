---
title: "AI アシスタントの利用権限"
description: "管理者は、ユーザーが AI アシスタントを使えるようにし、使用できるツール (ファイルの読み取り、情報の照会、下書きの作成、承認など) を選択できます。"
id: enable-assistant-tools
sidebar_label: AI アシスタントの利用権限
sidebar_position: 6
displayed_sidebar: autonomousPaymentAgentSidebar
---

# AI アシスタントの利用権限

管理者は、ユーザーが AI アシスタントを使えるようにし、使用できるツール (ファイルの読み取り、情報の照会、下書きの作成、承認など) を選択できます。

**利用する場面:**

- ユーザーの画面の右上に AI Assistant ボタンが表示されない。
- スキルに必要なツールが有効になっていないと、アシスタントが報告している。
- アシスタントによるファイルの読み取り、下書きの作成、申請の提出、申請の承認を許可またはブロックしたい。

既定では、アシスタントにツールはなく、誰にも表示されません。ツールを有効にしても、各ユーザーのロールの権限は引き続き適用されます。

## 手順

1. サイドバーの **Administration** で **AI Settings** (管理者のみ、デスクトップのみ) を開き、**Assistant** タブを選択します。

2. **Assistant tools** を展開します (Requests and tasks、Read files、Lookup、Reports、Notification center、Compose requests、Approvals のグループに分かれています)。**Search tools** 欄 (2) で絞り込みます。ツール名にカーソルを合わせると、機能と対象のロールを確認できます。

   ![展開した Assistant tools セクション (38 個のツール): (2) Search tools 欄、(3) Select all tools チェックボックスと Sensitive ラベル、Requests and tasks、Read files、Lookup、Reports、Notification center、Compose requests、Approvals の各グループ、(4) Discard changes の横の Save ボタン](/static/img/enable-assistant-tools.webp)

3. 個々のツール、グループのチェックボックス、または **Select all tools** (3) を選択します。**Sensitive** (3) ラベルの付いたツールはデータを変更するもので、常にチャットパネルでユーザーに確認を求めます。**Reconcile requests** は、オペレーターと管理者専用です。

4. **Save** (4) をクリックします (「Assistant tools saved.」)。未保存の選択を破棄するには **Discard changes** をクリックします。

## 結果

**AI Assistant が有効** — 自分のロールで使うアシスタントツールを管理者が 1 つ以上有効にしたため、AI Assistant ボタンが表示されています。

**確認方法:** ページ上部の ✨ 「AI Assistant」ボタン (または画面の隅のフローティングバブル) を確認します。表示されない場合、アシスタントは有効になっていません。

既定ではツールが有効になっていないため、管理者が AI Settings → Assistant → Assistant Tools でツールを有効にするまで、アシスタントは誰にも表示されません。管理者以外はツールを有効にできないため、管理者に依頼してください。

## トラブルシューティング

- 「Failed to load assistant tools」: アシスタントのサービスが応答していないか、ツールを管理する権限がありません。**Retry** をクリックしてください。
- ツールを有効にしても、誰かの権限が増えることはありません。アプリは、操作ごとに各ユーザーの権限を確認します。

## 関連ページ

- [スキルの管理](manage-assistant-skill.md) — 管理者は、アシスタントが会社の手順に従うように、スキル (/ コマンド) を追加、編集、無効化、復元できます。
- [アシスタントのスキル](../assistant/skills.md) — 自然言語で書かれた手順からなる、すぐに使えるレシピです。ユーザーはチャットパネルでスラッシュコマンドを使って実行し、管理者が管理します。
