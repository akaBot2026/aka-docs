---
id: release-notes
title: リリースノート
sidebar_label: リリースノート
sidebar_position: 2
description: Google Workspace アクティビティ パッケージの新機能、改善、および修正。
displayed_sidebar: activitiesSidebar
---

# リリースノート

## v1.0.0

ビルド日: 2026 年 11 月 30 日

- Gmail、Google Calendar、Google Drive、Google Sheets 用 Integration Service パッケージの初回リリース。
- メールとカレンダー操作、Drive のファイル/フォルダー/権限/ラベル操作、スプレッドシート/シート/範囲操作を追加しました。
- 式エディター、ローカライズされた名前と検証、およびワークフロー テストを追加しました。
- Drive ファイルを base64 ではなく生のチャンクで転送し、コネクター入力をスキーマに対して検証するようにしました。
- **Add connection** が Agent のテナントと組織単位を使用して、正しいコネクターの事前認証ページを開くようにしました。

## **アクティビティのインストール方法**

- **Studio > Package Manager > Settings > User package sources** で、次のリポジトリを追加します: https://gitlab.com/api/v4/projects/75840319/packages/nuget/index.json

- 一覧からこのアクティビティを検索してインストールします。
