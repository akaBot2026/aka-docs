---
id: overview
title: 概要
sidebar_label: 概要
sidebar_position: 1
description: Autonomous Payment Agent で買掛金関連書類を照合し、支払申請の作成から支払確認までを管理する流れを説明します。
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 概要

Autonomous Payment Agent は、請求書と発注書・支払記録の照合から、支払申請の作成、支払確認まで、買掛金管理の一連の業務を自動化します。

専門的な知識は必要ありません。基本設定を済ませたら、業務に合わせてモジュールを選びます。書類の自動照合には **AP Matching**、支払申請の作成・承認と支払いの記録には **Payment** を使用します。

## モジュール

| モジュール | 用途 | 利用者 |
| --------------- | --------------------------------------------------------------------------------------- | --------------------------------- |
| **AP Matching** | 請求書、発注書、支払書類の自動マッピングと照合 | 買掛金管理チーム |
| **Payment** | 支払申請の作成から支払確認までの管理 | 従業員、承認者、経理担当者 |

## Autonomous Payment Agent の処理の流れ

### AP Matching

1. アカウントを登録してサインインします。
2. パイプラインに照合ルールとドキュメント処理のワークフローを設定します。
3. 請求書、発注書、支払書類をファイルのアップロードや外部ソースからの取り込みで登録します。
4. システムがドキュメントを自動で関連付けて照合します。
5. チームで照合結果を確認し、例外を処理して結果をエクスポートします。

### Payment

1. アップロードされたファイル、メール、電子インボイスポータル、AkaConnect、AP Matching モジュールから請求書を受領します。
2. 従業員が請求書を基に、または一から支払申請を作成し、証憑を添付します。AI アシスタントも利用できます。申請の作成時に予算の配分と確認が行われます。
3. 従業員が組織の承認ワークフローに申請を提出します。
4. 承認者が割り当てられた申請を確認し、承認または却下します。
5. 経理担当者が支払処理、照合、記録を行います。
6. 支払いが確認されると申請が完了します。

## 初めて利用する方へ

まずアカウントを登録してください。

- [アカウント登録](./user-guide/getting-started/account-registration.md) でアカウントを作成し、サインインします。

**買掛金関連書類を照合する方**は、次の順に進めてください。

1. [パイプラインの設定](./user-guide/main-features/pipeline-setting.md) で照合ルールと判定方法を設定します。
2. [ドキュメントのアップロード](./user-guide/main-features/documents.md) で請求書、発注書、支払書類を追加します。
3. [自動マッピングと照合](./user-guide/main-features/auto-mapping-matching.md) で請求書、発注書、支払書類を自動照合し、例外を処理します。

**支払いを申請する方**は、次の順に進めてください。

1. [請求書のアップロード](./payment-module/guides/invoices/upload.md) で支払対象の請求書を追加します。
2. [請求書からの申請作成](./payment-module/guides/invoices/create-request.md) で支払申請を作成します。[一から作成する](./payment-module/guides/requests/create-draft.md) 方法や [AI アシスタントで作成する](./payment-module/guides/assistant/create-draft.md) 方法もあります。
3. [予算の配分](./payment-module/guides/budget/allocate.md) で申請に使用する予算を割り当てます。
4. [支払申請の提出](./payment-module/guides/requests/submit.md) で承認を依頼します。
5. [申請の追跡](./payment-module/guides/tracking/find-request.md) で進捗を確認します。

**支払いを承認する方**は、次のページを参照してください。

1. [割り当てられた申請の承認](./payment-module/guides/approvals/approve-task.md) で担当する申請を確認し、承認または却下します。
2. [申請の追跡](./payment-module/guides/tracking/find-request.md) で申請とその履歴を検索します。
