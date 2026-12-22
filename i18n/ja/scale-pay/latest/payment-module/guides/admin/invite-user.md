---
title: "ユーザーのアクセス権"
description: "同僚に Autonomous Payment Agent - Payment module へのアクセス権を付与したい。"
id: invite-user
sidebar_label: ユーザーのアクセス権
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# ユーザーのアクセス権

同僚に Autonomous Payment Agent - Payment module へのアクセス権を付与したい。

**利用する場面:**

- 新しい従業員が Autonomous Payment Agent - Payment module を使う必要がある。
- 同僚に Autonomous Payment Agent - Payment module へのアクセス権を付与したい。

メールアドレスでユーザーを追加または招待し、ロールと部門を割り当てます。

## 始める前に

- **[削除の制限](overview.md#削除の制限)** — 組織の所有者、現在の部門長、最後の管理者は無効にできません。最後の管理者のロールを下げることもできません。

## 手順

1. サイドバーの **Administration** で **Users** (1) を開きます。

   ![Users ページ: (1) サイドバーの Users、(2) Add user ボタン、(3) Invite ボタン。Name、Status、Last activity、Unit の表](/static/img/invite-user-list-payment-module.webp)

2. 1 人を追加するには、**Add user** (2) をクリックしてメールアドレスを入力し、**Next** (2) をクリックします。確認結果に応じて対応します。

   - すでに Autonomous Payment Agent - Payment module のユーザーである: 追加し直す必要はありません。
   - すでに会社のメンバーである: **Add** をクリックします。すぐに Autonomous Payment Agent - Payment module を利用できるようになり、メールは送信されません。
   - アカウントはあるが会社のメンバーではない: **Send invitation** をクリックします。相手にメールが届き、承諾すると参加できます。
   - アカウントがない: **First name**、**Last name**、**Temporary password** (6 文字以上。初回サインイン時に本人が変更します) を入力し、**Create account** をクリックします。パスワードは一度しか表示されないため、すぐにコピーしてください。

   ![Add user to Autonomous Payment Agent - Payment module ダイアログ: (2) Email 欄と Next ボタン](/static/img/invite-user-dialog-payment-module.webp)

3. 複数の人を招待するには、**Invite** (3) をクリックし、メールアドレスを 1 件ずつ入力します (Enter キーで追加)。**Role** (既定は Member) を選択して **Save** をクリックします。「Users invited」と表示され、招待された人は初回サインイン時に自分でパスワードを設定します。招待された人にはメールが届き、招待の Join company (akabot-identity) から参加します。

4. 保留中の行では、**Resend invitation** または **Revoke invitation** を使用できます。

5. 行の **Actions** メニューで、**Approval group**、**Unit**、**Role** (Member、Operator、Administrator。[ロールと権限](#ロールと権限) を参照) の設定、**Reset signing password**、**Disable** (再び有効にするには **Reactivate**) を行えます。

## トラブルシューティング

- 「Unable to verify this email. Please try again.」: メールアドレスを確認できませんでした。アドレスを確認して、もう一度お試しください。
- **Disable** またはロールの変更が拒否される: そのユーザーは組織の所有者、部門長、または最後の管理者です。[削除の制限](overview.md#削除の制限) を参照してください。

## ロールと権限

Autonomous Payment Agent - Payment module には、メンバー、オペレーター、管理者の 3 つのロールがあります。部門長には、自分の部門に関する追加の権限があります。下の表に、各ロールでできることを示します。

各ユーザーのロールは 1 つだけで、管理者が **Administration → Users → Actions → Role** で割り当てます (このページの手順を参照):

- **メンバー**: 申請の作成と提出、割り当てられた申請の承認、自分の部門の請求書の処理ができます。Autonomous Payment Agent - Payment module の新しいユーザーはメンバーになります (組織の所有者は常に管理者です)。
- **オペレーター**: メンバーのすべての権限に加え、すべての申請と請求書へのアクセス、申請を支払済みにする操作、設定と予算の管理ができます。
- **管理者**: オペレーターのすべての権限に加え、**Administration** (ユーザー、組織、承認グループ、請求書ソース、連携、勤務時間、AI 設定) にアクセスできます。

**部門長** はロールではなく、**Organization Structure** で部門の責任者に設定された人です。既存のロールはそのままで、その部門と下位部門に属する請求書について追加の権限が付きます。

ステップを承認できる人はロールでは決まりません。申請タイプ、部門、承認グループに基づいてそのステップに割り当てられた人は、メンバーであっても承認できます。

### 権限の一覧表

✓ = 可能 · — = 不可

#### 日常業務

| 操作 | メンバー | 部門長 | オペレーター | 管理者 |
| --- | --- | --- | --- | --- |
| Overview、Action Items、Reports | ✓ | ✓ | ✓ | ✓ |
| Overview の予算グラフ | — | — | ✓ | ✓ |
| 支払申請の作成、提出、複製 | ✓ | ✓ | ✓ | ✓ |
| ステップの承認、却下、差し戻し、委任 | 割り当て時 | 割り当て時 | 割り当て時 | 割り当て時 |
| 申請の閲覧 | 閲覧ルールに基づく (1) | 閲覧ルールに基づく (1) | すべて | すべて |
| 閲覧できる申請のフォロー、共有、コメント、照合の実行 | ✓ | ✓ | ✓ | ✓ |
| 他のユーザーのコメントの削除 | — | — | ✓ | ✓ |
| 承認済みの申請を **Paid** にする | — | — | ✓ | ✓ |
| 申請の作成時に新しい受取人を保存 | ✓ | ✓ | ✓ | ✓ |
| 個人プロフィール: 通知、署名、自動応答、AI アシスタントの表示設定 | ✓ | ✓ | ✓ | ✓ |
| AI アシスタントの使用 | ロールで有効なツール (2) | ロールで有効なツール (2) | ロールで有効なツール (2) | ロールで有効なツール (2) |

#### 請求書

| 操作 | メンバー | 部門長 | オペレーター | 管理者 |
| --- | --- | --- | --- | --- |
| 請求書のアップロード | ✓ | ✓ | ✓ | ✓ |
| 請求書の閲覧 | 自分の部門と、自分がアップロードした請求書 (3) | 加えて、自分が責任者の部門と下位部門 | すべての部門 | すべての部門 |
| 閲覧できる請求書での Retry、Override、抽出情報の編集 | ✓ | ✓ | ✓ | ✓ |
| **Unallocated** の請求書を部門に割り当て ([請求書の割り当て](../invoices/allocate-unit.md)) | — (閲覧のみ) | 自分が責任者の部門 | すべての部門 | すべての部門 |
| 割り当て済みの請求書を別の部門に移動 | — | — | ✓ | ✓ |
| ソースカードの **Sync Now** | — | — | ✓ | ✓ |
| 請求書から新しい仕入先を追加 | — | — | ✓ | ✓ |

#### 設定と予算 (デスクトップのみ)

| 操作 | メンバー | 部門長 | オペレーター | 管理者 |
| --- | --- | --- | --- | --- |
| **Budget Management**: Budget Items、Projects、Budget Allocations | — | — | ✓ | ✓ |
| **Configuration → Request Types**: フローの作成、編集、公開 | — | — | ✓ | ✓ |
| **Configuration → Shared Rules** (照合) | — | — | ✓ | ✓ |
| **Configuration → Shared Lists**: 追加、編集、無効化 (保存済みの受取人の編集を含む) | — | — | ✓ | ✓ |

#### 管理

| 操作 | メンバー | 部門長 | オペレーター | 管理者 |
| --- | --- | --- | --- | --- |
| **Users**: 招待、ロール・部門・承認グループの割り当て | — | — | — | ✓ |
| **Organization Structure**、**Approval Groups**、**Working Hours** | — | — | — | ✓ |
| **Invoice Configuration**: Incoming Invoices (ソース、メールボックス、接続)、Scheduled Lookup、Logs | — | — | — | ✓ |
| **Integrations** (Webhook、AkaConnect のアクション) | — | — | — | ✓ |
| **AI Settings**: アシスタントのモデル、ツール、スキル、トークン使用量の上限 | — | — | — | ✓ |
| 連携または定期照会の失敗通知の受信 | — | — | — | ✓ |

注:

1. [申請の閲覧範囲](../tracking/find-request.md#申請の閲覧範囲) を参照してください。作成者、承認またはフォローに割り当てられた人、関連する部門ツリーのメンバー、共有された人が閲覧できます。
2. 管理者は **AI Settings → Assistant** で各ツールを有効にし、使用できるロールを選択します。既定では、照合ツールはオペレーターと管理者のみ利用できます。アシスタントができるのは、ユーザーが画面上でできる操作だけです。
3. [請求書の閲覧範囲](../invoices/find-invoice.md#請求書の閲覧範囲) を参照してください。部門に所属していないユーザーが閲覧できるのは、自分がアップロードした請求書だけです。

### ロール変更の制限

- 組織の所有者は常に管理者で、ロールは変更できません。
- 最後の有効な管理者のロールを下げることも、無効にすることもできません ([削除の制限](overview.md#削除の制限) を参照)。
- Autonomous Payment Agent - Payment module へのアクセス権は ScaleX ポータルで決まります。ロール、部門、グループは Autonomous Payment Agent - Payment module で管理します。
- 権限のない操作は拒否され (403 エラー)、対応するメニュー項目は表示されません。
