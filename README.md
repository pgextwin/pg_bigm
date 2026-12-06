> [!IMPORTANT]
> **このリポジトリはアーカイブ（読み取り専用）されています。**
>
> `pgextwin` における `pg_bigm` の Windows x64 向け最新バイナリ配布およびビルド管理は、中央リポジトリへ移行しました。今後の最新版取得・お問い合わせは以下の移行先をご利用ください。
>
> - **カタログサイト（日本語）**: https://pgextwin.github.io/catalog/ja/
> - **カタログサイト（English）**: https://pgextwin.github.io/catalog/en/
> - **中央リポジトリ**: https://github.com/pgextwin/build
> - **最新バイナリ（中央 Releases）**: https://github.com/pgextwin/build/releases （タグ形式: `pg_bigm/v<ver>-windows.<n>`）
> - **Windows CLI 配布元**: https://github.com/pgextwin/catalog/releases
> - **不具合報告・お問い合わせ窓口**: https://github.com/pgextwin/build/issues
>
> ※本リポジトリの過去の Release 資産・タグ・ソース履歴は、履歴参照およびライセンス・署名監査証跡の保全のため読み取り専用で残存しています。新規インストール・更新には上記の中央 Releases またはカタログサイトをご利用ください。

# pg_bigm — Windows x64

[日本語](README_ja.md) | English

pgextwin provides **unofficial Windows x64 binaries** of [pg_bigm](https://github.com/pgbigm/pg_bigm). pg_bigm adds bigram-based text search to PostgreSQL.

## Download and compatibility

Download the ZIP for your PostgreSQL major from the [latest published Release](https://github.com/pgextwin/pg_bigm/releases/latest) or [all Releases](https://github.com/pgextwin/pg_bigm/releases). Published PostgreSQL **14–18** packages are listed in the [pgextwin catalog](https://pgextwin.github.io/website/en/). PostgreSQL 14 community support ends November 12, 2026. Older files may remain available.

## Installation

1. Back up your installation and review [upstream pg_bigm documentation](https://github.com/pgbigm/pg_bigm).
2. Stop PostgreSQL before replacing files. Extract the ZIP matching your PostgreSQL major and copy the included lib/ and share/extension/ contents to the corresponding PostgreSQL directories.
3. Load pg_bigm with shared_preload_libraries or session_preload_libraries as appropriate for your use case; changing shared preload requires a server restart. Start PostgreSQL after installing the package.
4. Run CREATE EXTENSION pg_bigm; in each database that needs the extension.

More detailed Windows installation notes: [docs/windows_ja.md](docs/windows_ja.md).

Check SHA256SUMS.txt attached to the Release against your downloaded ZIP. Consult the Release for any SPDX SBOM, vulnerability report and signed attestations. Test before production deployment.

## License

The upstream project documents functionality, settings and limitations. This is an independent, unofficial Windows package; see the license notices included in the distribution.
