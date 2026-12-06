> [!IMPORTANT]
> **このリポジトリはアーカイブ（読み取り専用）されています。**
>
> `pgextwin` における `wal2json` の Windows x64 向け最新バイナリ配布およびビルド管理は、中央リポジトリへ移行しました。今後の最新版取得・お問い合わせは以下の移行先をご利用ください。
>
> - **カタログサイト（日本語）**: https://pgextwin.github.io/catalog/ja/
> - **カタログサイト（English）**: https://pgextwin.github.io/catalog/en/
> - **中央リポジトリ**: https://github.com/pgextwin/build
> - **最新バイナリ（中央 Releases）**: https://github.com/pgextwin/build/releases （タグ形式: `wal2json/v<ver>-windows.<n>`）
> - **Windows CLI 配布元**: https://github.com/pgextwin/catalog/releases
> - **不具合報告・お問い合わせ窓口**: https://github.com/pgextwin/build/issues
>
> ※本リポジトリの過去の Release 資産・タグ・ソース履歴は、履歴参照およびライセンス・署名監査証跡の保全のため読み取り専用で残存しています。新規インストール・更新には上記の中央 Releases またはカタログサイトをご利用ください。

# wal2json — Windows x64 バイナリ

[English](README.md) | 日本語

[wal2json](https://github.com/eulerto/wal2json)の**非公式Windows x64バイナリ**を配布しています。WALの論理デコード結果をJSONとして出力するプラグインです。

## ダウンロードと対応環境

[最新の公開Release](https://github.com/pgextwin/wal2json/releases/latest)からダウンロードできます。[過去のReleases](https://github.com/pgextwin/wal2json/releases)も確認できます。PostgreSQL **14〜18**向けの公開状況は[pgextwinカタログ](https://pgextwin.github.io/website/ja/)に掲載しています。

**利用中のPostgreSQLメジャーバージョンに一致するZIP**を選んでください。異なるメジャー向けのファイルは混在させないでください。PostgreSQL 14は2026年11月12日にコミュニティサポートが終了します。過去の配布ファイルはその後も残る場合があります。

## インストール

1. 事前にバックアップを取り、[上流ドキュメント](https://github.com/eulerto/wal2json)で必要な環境を確認します。
2. 既存ファイルの入れ替え前にPostgreSQLを停止し、対応するZIPを展開します。
3. ZIPに含まれるファイルを、上流の説明に従ってPostgreSQLの該当ディレクトリへ配置してください。
4. wal2jsonは通常のSQL拡張機能とは異なり、`CREATE EXTENSION`は不要です。論理レプリケーション用の設定と利用手順は上流ドキュメントを確認してください。ファイルの配置と必要な設定を終えてからPostgreSQLを起動します。

ダウンロードしたZIPは、Releaseに掲載された`SHA256SUMS.txt`と照合できます。ReleaseによってはSPDX形式のSBOM、脆弱性レポート、署名付き証明も提供されています。本番環境に導入する前に、検証環境で動作を確認してください。

## 上流プロジェクトとライセンス

使い方、設定、制限事項は[上流のwal2json](https://github.com/eulerto/wal2json)を参照してください。本配布は上流の公式Windows版ではありません。再配布条件は同梱のライセンス表記に従います。
