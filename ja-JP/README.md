# ALCOMD 拡張機能の公開

[English](../en-US/README.md) · [日本語](../ja-JP/README.md) · [한국어](../ko-KR/README.md) · [繁體中文](../zh-TW/README.md) · [简体中文](../zh-CN/README.md)

## 拡張機能を作成する

[Package] からリポジトリを作成します。サンプルはコンパイル不要でリポジトリを 1 件追加します。ID、名前、作者、ライセンス、リソースの URL を変更し、両方の JSON で同じ ID を使います。翻訳が元の文言より優先されるため、両方のサンプル翻訳を変更または削除します。

```text
extension/package.json
extension/resources/catalog.json
extension/LICENSE.md
source.json
website/
CHANGELOG.md
```

CHANGELOG.md の `## [0.1.0]` に変更点を書きます。**Release extension** を手動実行すると、公開せずに添付 3 点を検証できます。先にローカルでインストールし、有効化後にリソースを確認してから、対応する安定版タグ `v0.1.0` をプッシュします。

```text
<id>-0.1.0.alcomdextension
<id>-0.1.0.package.json
SHA256SUMS.txt
```

## 一覧を公開する

[Listing] または Package 付属の一覧を使います。Settings → Pages で GitHub Actions を選びます。siteUrl は末尾に / を付けた公開 HTTPS URL です。infoLink を変更するか、削除してボタンを隠します。website の画像と取得元を変更します。

```json
{
    "name": "Example",
    "description": "Extensions",
    "author": {
        "name": "Example"
    },
    "siteUrl": "https://owner.github.io/catalog/",
    "githubRepos": [
        {
            "id": "dev.example.extension",
            "repository": "owner/extension"
        }
    ],
    "extensionRepos": [
        {
            "id": "com.vrclearn.alcomd-vrchat-resources",
            "url": "https://alcomd.github.io/alcomd-vrchat-resources/com.vrclearn.alcomd-vrchat-resources/index.json"
        }
    ]
}
```

例は両方の取得元を示します。不要な配列を削除します。repository を省略すると現在の GitHub リポジトリを参照します。extensionRepos には作者の HTTPS インデックス URL を指定します。各インデックスには ID が 1 件だけ入り、一括インストールはありません。

単独の外部取得元は作者の URL を使います。GitHub または統合時は `<siteUrl><id>/index.json` です。同じ ID の各バージョンを統合し、同一の項目をまとめます。同じバージョンで URL やハッシュなどが異なると公開は停止します。修正後に **Build extension listing** を再実行します。

source.json がなければサイトのみスキップし、設定不正なら失敗します。サイトは main を毎日確認し、パッケージ公開には確認済みの Builder コミットを使います。変更時は新しいバージョンを使います。以前の登録が残ると同版の置換は拒否されます。

## source.json

| 項目 | 用途 |
|---|---|
| `name / description` | 一覧名と紹介文 |
| `author.name / email / url` | 発行者、ホバーで表示する公開メール、ホームページ |
| `siteUrl / infoLink.url / infoLink.text` | サイトのルート、ボタンのリンク先と表示名 |
| `bannerUrl / bannerDarkUrl / faviconUrl / faviconDarkUrl` | ライト・ダーク用のバナーとアイコン。website/ 配下のパスまたは HTTPS URL |
| `theme` | 省略するか `{}` を指定すると、既定の `#6CB6FF` と `vibrant` が適用されます。 |
| `theme.color` | 空でないテーマでは必須です。`#5AC4A3` のように 6 桁の 16 進数で指定します。 |
| `theme.variant` | 任意です。色だけを指定すると `tonal-spot` が適用されます。配色だけを指定するとビルドに失敗します。 |
| `localizations` | 言語タグ別の name、description |
| `githubRepos / extensionRepos` | 取得元は合計 1～32 件。id はマニフェストと一致させます。 |
| `stableOnly` | 取得元ごとに指定できます。true の場合は安定版のみをローカルの索引に公開します。 |

## extension/package.json

| 項目 | 用途 |
|---|---|
| `schema / api` | どちらも整数 1 |
| `id / version` | 小文字のドット区切り固定 ID と v なしの SemVer |
| `displayName / description / keywords` | 表示名、概要、キーワード |
| `author.name / email / url` | 作者名と公開メールは必須。URL は任意。 |
| `localizations` | 言語タグ別の displayName、description |
| `license / licensesUrl` | `MIT OR Apache-2.0` などの SPDX 式を指定するか、`extension/LICENSE.md` を同梱します。サンプルのライセンスを変更する際は両方を更新してください。詳細 URL は任意です。 |
| `installation_terms.title / text` | 任意のインストール規約の題名と本文 |
| `resources.catalog` | resources/catalog.json に repositories と templates の両配列を置き、合計 1 件以上とします。 |
| `repositories[].key / url` | 一意のキーと HTTPS URL |
| `templates[].key / archive` | 一意のキーと同梱テンプレートのパス |
| `backend.mode / targets` | on_demand または resident、プラットフォーム別の実行ファイル |
| `ui.pages / cli.commands / mcp.tools` | バックエンド必須。以下の固定パスを使います。 |

## ネイティブ拡張とリソースの併用

次の項目を追加します。ネイティブ専用なら resources を削除します。宣言した実行ファイルを同梱し、対応する環境と機能だけを記載します。プログラムは利用者の権限で動作します。

```json
{
    "backend": {
        "mode": "on_demand",
        "targets": {
            "windows-x86_64": "bin/windows-x86_64/app.exe",
            "linux-x86_64": "bin/linux-x86_64/app",
            "macos-aarch64": "bin/macos-aarch64/app"
        }
    },
    "ui": {
        "pages": "ui/pages.json"
    },
    "cli": {
        "commands": "cli/commands.json"
    },
    "mcp": {
        "tools": "mcp/tools.json"
    }
}
```

宣言ファイルは version 1 と pages、commands、tools の該当配列に 1～32 件を記述し、各 64 KiB 以下にします。ページには id、title、components、コマンドとツールには name、title、description、inputSchema、outputSchema が必要です。handler は任意です。

標準入出力の UTF-8 JSON の前に 4 バイトのリトルエンディアン長を付けます。5 秒以内に hello の params を result で返します。ログは標準エラー出力へ送ります。独自ビルドは検証済み 3 ファイルを一つにまとめ、artifact に成果物名を渡します。[Discord] と [Protocol] を参照してください。

[Package]: https://github.com/ALCOMD/Template-Extension-Package
[Listing]: https://github.com/ALCOMD/Template-Extension-Listing
[Protocol]: https://github.com/ALCOMD/ALCOMD/blob/main/specs/extensions/native-protocol-v1.md
[Discord]: https://github.com/ALCOMD/alcomd-discord-presence
