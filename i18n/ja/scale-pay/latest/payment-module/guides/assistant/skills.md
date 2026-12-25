---
title: "アシスタントのスキル"
description: "自然言語で書かれた手順からなる、設定済みのレシピです。ユーザーはチャットボックスでスラッシュコマンドを使って呼び出し、管理者が管理します。"
id: skills
sidebar_label: アシスタントのスキル
sidebar_position: 3
displayed_sidebar: autonomousPaymentAgentSidebar
---

# アシスタントのスキル

自然言語で書かれた手順からなる、設定済みのレシピです。ユーザーはチャットボックスでスラッシュコマンドを使って呼び出し、管理者が管理します。

組み込みのスキルは 4 つあり、すべて既定で有効で、ウェルカム画面に表示されます: 「Create a request from an invoice」(/hoa-don)、「Create a request from a statement and invoices」(/ban-ke)、「Create a request using question and answer」(/nhap-tay)、「Report with tables and charts」(/bao-cao)。管理者は、組み込みのスキルの編集と復元、カスタムスキルの追加、編集、削除ができます。スキルは組織ごとに最大 50 個です。

スキルを使えるのは、その手順に必要なすべてのツールがユーザーのロールで許可されている場合だけです。管理者は AI Settings → Assistant → Assistant tools でツールを有効にします (38 個のツール。既定ではすべて無効)。[AI アシスタントの利用権限](../admin/enable-assistant-tools.md) を参照してください。データを変更する操作では確認カードが表示され、ユーザーが **Agree** をクリックした場合にのみ実行されます (**Cancel** では何も変更されません)。アシスタントが自動的に署名することはありません。署名や回答が必要な承認ステップは、ユーザーがアプリケーションで完了する必要があります。チャットボックスにドロップするファイルについては、[アップロードの上限](../requests/overview.md#アップロードの上限) を参照してください。

## 関連ページ

- [スキルの管理](../admin/manage-assistant-skill.md) — AI Settings で Assistant タブの Skills セクションを開き、Add skill または鉛筆アイコンをクリックして編集します。スキルの有効化、無効化、復元、削除は、それぞれの行で行えます。
- [アシスタントでの申請作成](create-draft.md) — AI アシスタントを開き、/hoa-don、/ban-ke、/nhap-tay のいずれかのスキルを選択します。請求書または明細書をドロップし、フォームに回答して、確認カードの Agree をクリックします。
