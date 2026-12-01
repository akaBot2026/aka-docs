---
id: overview
title: Remote Runtime について
sidebar_label: Remote Runtime について
sidebar_position: 1
description: Akabot Remote Runtime の構成、対応するセッション、および必要なコンポーネントについて説明します。
displayed_sidebar: studioSidebar
---

# Akabot Remote Runtime について

Akabot Remote Runtime を使用すると、ある Windows コンピューターで設計または実行されるワークフローから、**Microsoft Remote Desktop** または **Citrix** セッション内のアプリケーションを自動化できます。

## 構成

| コンポーネント | インストール先 | 目的 |
|---|---|---|
| Remote Desktop または Citrix クライアント拡張機能 | Studio または Agent を実行し、リモート セッションを開くコンピューター | 指定および自動化要求をセッションに送信します。 |
| Remote Runtime | Remote Desktop ホストまたは Citrix VDA | ユーザーのリモート セッション内のアプリケーションを検索して自動化します。 |
| ブラウザー拡張機能 | リモート ホストまたは VDA | セッション内の Chrome および Edge の自動化を有効にします。 |

両側のコンポーネントが必要です。リモート ホストに Remote Runtime をインストールしても、Studio/Agent コンピューターにクライアント拡張機能はインストールされません。

## 対応するターゲット

Remote Runtime 3.3 は、Windows UIA および MSAA アプリケーション、Internet Explorer、Chrome、Edge に対応します。要素の指定、セレクターの編集、ターゲットの検証と強調表示、および UI オートメーション アクティビティの実行が可能です。

## コンポーネントをインストールする

1. Studio または Agent コンピューターにクライアント拡張機能をインストールします。[コマンド ラインから Akabot Platform をインストールする](../installation/install-akabot-platform-from-command-line.md#remote-desktop-and-citrix-extensions-remoteext)を参照してください。
2. 各 Remote Desktop ホストまたは Citrix VDA に Remote Runtime をインストールします。[コマンド ラインから Remote Runtime をインストールする](../installation/install-remote-runtime-from-command-line.md)を参照してください。
3. Citrix 7 2109 以降では、適用される Citrix ポリシーで `AKABOT` 仮想チャネルが許可されていることを確認します。
4. インストール後に新しいリモート セッションを開き、[Remote Runtime を使用する](./use-remote-runtime.md)に進みます。

## セキュリティと運用

- クライアントとサーバーは、Akabot の Remote Desktop または Citrix 仮想チャネルを通じて通信します。
- ブラウザーの Policy モードでは、すべてのユーザーに拡張機能がインストールされます。オフライン Policy モードは、ドメイン参加済みまたは MDM 登録済みのコンピューターでのみ使用できます。
- ランタイム ログは Akabot Remote Runtime のインストール先またはデータ領域に保存され、自動的にローテーションされます。管理者は Remote Runtime の HKLM 設定でサーバーのログ レベルを変更できます。
- 可能な限り、Platform のクライアント拡張機能と Remote Runtime を同じリリース系列にそろえてください。
