---
title: "承認"
description: "自分に割り当てられた承認タスクを処理します。承認、差し戻し、却下、委任、配分の調整、自動応答ができます。"
id: overview
sidebar_label: 承認
sidebar_position: 1
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 承認

自分に割り当てられた承認タスクを処理します。承認、差し戻し、却下、委任、配分の調整、自動応答ができます。

## このセクションのページ

- [申請の承認](approve-task.md) — 承認者が、Tasks to Do で自分に割り当てられたタスクを処理したい。
- [申請の差し戻しと却下](return-or-reject.md) — 申請者が修正して再提出できる場合は **Return**、最終的な決定とする場合は **Reject** を使います。どちらも、自分の対応を待っている申請の **Your Task** カードで実行できます。
- [タスクの委任](delegate-task.md) — 不在の確認者や、その承認の担当ではない確認者が、タスクを別の人に引き継ぎたい。
- [承認時の配分調整](adjust-allocation.md) — 承認する前に、申請の費用を別の予算項目、部門、プロジェクトに付け替えたい。
- [タスクの自動化](automate-reply.md) — 指定した条件に一致するタスクを、システムに自動で承認、却下、委任させたい。
- [ディスカッションと共有](discuss-request.md) — 申請について話し合う、または同僚に申請を見せたい。

## 承認操作のルール

差し戻しには理由が、委任には委任先の選択が必要です。却下の理由は任意です。承認には署名が必要な場合があります。

各操作では、Cancel ボタンと Confirm ボタンのあるダイアログが開きます。 **Return**: 「Reason」は必須です (「Please enter a reason for returning the request.」)。 **Reject**: 「Reason」は任意です。却下は最終決定で、やり直すには「Duplicate」を使います。 **Delegate**: 「Delegate to」の選択が必須です。自分自身、そのステップにすでに割り当てられている人、ユーザーディレクトリにいない人には委任できません。ステップで「Skip when approver is requester」が有効な場合は、申請の作成者にも委任できません。 **Approve**: 署名が必要なステップでは、署名用パスワードで署名します ([申請の承認](approve-task.md) を参照)。パスワードを 5 回間違えると 15 分間ロックされます。署名画像または署名用パスワードがない場合は承認できません。操作できるのは、現在のステップに割り当てられている人だけです。
