---
title: "マスターデータのレコード"
description: "マスターデータ (仕入先、銀行、費用タイプ、予算項目、プロジェクト) を追加または編集したい。"
id: manage-list
sidebar_label: マスターデータ
sidebar_position: 1
displayed_sidebar: autonomousPaymentAgentSidebar
---

# マスターデータのレコード

マスターデータ (仕入先、銀行、費用タイプ、予算項目、プロジェクト) を追加または編集したい。

**利用する場面:**

- 新しい仕入先からの請求書があるが、その仕入先がまだ登録されていない。
- 予算を配分する前に、新しい予算項目またはプロジェクトが必要である。
- プロジェクト別に予算を配分するために、新しいプロジェクトを作成したい。
- 共有マスターデータの項目を追加または編集したい。

共有マスターデータのカタログは 14 種類あり、同じ形式の画面で管理します。そのうち 12 種類は Configuration → Master Data にあります: 通貨、支払方法、請求書タイプ、書類タイプ、税タイプ、支払条件、仕入先、受取人口座、会社、費用タイプ、勘定科目表、銀行。予算項目とプロジェクトは Budget Management にあります。

## 手順

1. カタログを開きます。サイドバーで **Settings** → **Shared Master Data** に進み、カタログ (1) (Suppliers、Banks、Expense Types、Beneficiary Accounts など) を選択します。**Budget Items** と **Projects** は **Budget Management** にあります。

   ![仕入先のカタログ: (1) サイドバーの Shared Master Data にある Suppliers、(2) Search ボックス、(3) 操作メニューの横の Add supplier ボタン。列は Name、Tax ID、Phone、Address、Status](/static/img/supplier-list-payment-module.webp)

2. **Search** ボックス (2) で既存のレコードを探します (Suppliers と Beneficiary Accounts では数文字を入力します。Beneficiary Accounts はタイプでも絞り込めます)。

3. ツールバーの **Add …** (3) をクリックするか (例: **Add supplier** では Name、Tax ID、Address、Phone、Email と、受取人口座用の **Add new account**。**Add budget item** / **Add project** では Name、Description)、行の鉛筆アイコン **Edit record** をクリックします。入力後、**Save** をクリックします。

4. レコードを削除せずに選択リストから外すには、行の **Deactivate** を使います (再び有効にするには **Reactivate**)。Invoice 書類タイプは無効にできません。

5. Add ボタンの横のメニューには **Export to Excel** があります。カタログによっては、**Import from Excel** (従業員の受取人口座)、**Import document types** (Document Types、JSON ファイルから)、**Sync system data** (通貨、銀行、税タイプなどのシステムカタログ) もあります。

## トラブルシューティング

- 税番号、口座、費用タイプコードが重複している場合は、[重複のルール](#重複のルール) を参照してください。

## 重複のルール

税番号が重複する仕入先、口座番号と銀行が同じ受取人口座、コードが重複する費用タイプは作成できません。システムが既存のレコードを示します。

税番号が重複する仕入先は作成できません (「A vendor with tax ID … already exists: ….」)。口座番号と銀行が同じ受取人口座は作成できません (「Account … at … already exists.」。申請から保存する場合は「This payment contact already exists.」)。費用タイプコードは重複できず (大文字と小文字は区別されず、無効なタイプのコードも含みます)、保存後は変更できません。ほとんどのマスターデータの追加と編集には、オペレーターまたは管理者のロールが必要です (Budget Items と Projects を含むマスターデータのページは、この 2 つのロールでのみ利用できます)。申請者も、申請の作成時に受取人口座を追加できます。

## 関連ページ

- [予算配分](../budget/allocate.md) — Budget Management → Budget Allocation で年、月、部門 (およびプロジェクト) を選択し、Allocate をクリックして、予算項目と部門ごとに金額を入力します。
