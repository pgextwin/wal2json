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

# wal2json — Windows x64

[日本語](README_ja.md) | English

This repository provides **unofficial Windows x64 packages** of [wal2json](https://github.com/eulerto/wal2json). wal2json emits logical decoding changes in JSON format.

## Downloads and compatibility

Download the [latest published Release](https://github.com/pgextwin/wal2json/releases/latest), or [view all Releases](https://github.com/pgextwin/wal2json/releases). Published packages for PostgreSQL **14–18** are listed in the [pgextwin catalog](https://pgextwin.github.io/website/en/).

Select the ZIP for **your PostgreSQL major version**. Do not mix files built for different majors. PostgreSQL 14 community support ends on November 12, 2026; historical downloads may remain available afterward.

## Installation

1. Back up your installation and check the [upstream documentation](https://github.com/eulerto/wal2json) for prerequisites.
2. Stop PostgreSQL before replacing installed files. Unpack the ZIP matching your PostgreSQL major.
3. Only copy the files actually included in the package.
4.  wal2json is an output plugin, not a SQL extension: CREATE EXTENSION is not required. Consult upstream instructions for logical decoding setup. Start PostgreSQL after copying the files and applying any required settings.

Check the Release's SHA256SUMS.txt against the downloaded ZIP. Other available release materials can include SPDX SBOMs, vulnerability reports and signed attestations. Test in a non-production environment before deployment.

## Upstream and license

For usage, settings and limitations, refer to [wal2json upstream](https://github.com/eulerto/wal2json). This independent package is not an official upstream Windows distribution. The included license notices govern redistribution.
