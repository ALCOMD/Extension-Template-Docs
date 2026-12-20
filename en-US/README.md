# Publish an ALCOMD extension

[English](../en-US/README.md) · [日本語](../ja-JP/README.md) · [한국어](../ko-KR/README.md) · [繁體中文](../zh-TW/README.md) · [简体中文](../zh-CN/README.md)

## Start with a package

Create a repository from [Package]. The example adds one repository without compiling any code. Replace the ID, name, author, license and resource URL. Use the same ID in both JSON files. Update or remove the sample translations in both files so they do not override your text.

```text
extension/package.json
extension/resources/catalog.json
extension/LICENSE.md
source.json
website/
CHANGELOG.md
```

Write the release notes under `## [0.1.0]` in CHANGELOG.md. Run **Release extension** manually to verify the three files without publishing. After testing, push the matching stable tag `v0.1.0`. Install the archive locally first and check the resource after enabling it.

```text
<id>-0.1.0.alcomdextension
<id>-0.1.0.package.json
SHA256SUMS.txt
```

## Publish a directory

Create a repository from [Listing] or use the directory included in Package. Select GitHub Actions under Settings → Pages. Set siteUrl to the actual HTTPS root including the final slash. Change infoLink or omit it to hide the button. Replace website images and edit the sources below.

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

The example shows both source types. Remove any unused array. Omit repository to use the current GitHub repository. Enter the extension author’s HTTPS index URL in extensionRepos. Each index contains one ID. There is no directory-wide install link.

Direct sources keep the author's URL. GitHub or merged sources use `<siteUrl><id>/index.json`. Versions merge by ID. Identical entries collapse. Any difference within one version, including URL or hash, blocks deployment. Fix the source and rerun **Build extension listing**.

A missing source.json skips the website only. Invalid configuration fails. The site follows main and checks daily. Package publishing uses a reviewed Builder commit. Never reuse a version for changed content. A retained installation record can reject the replacement.

## source.json

| Field | Purpose |
|---|---|
| `name / description` | Directory title and introduction |
| `author.name / email / url` | Publisher, public contact email shown on hover, homepage |
| `siteUrl / infoLink.url / infoLink.text` | Site root, button destination and label |
| `bannerUrl / bannerDarkUrl / faviconUrl / faviconDarkUrl` | Light and dark banners and icons. Use paths under website/ or HTTPS URLs. |
| `theme` | Omit this field or use `{}` to keep the default `#6CB6FF` and `vibrant`. |
| `theme.color` | Required in a nonempty theme. Use a six-digit hex color such as `#5AC4A3`. |
| `theme.variant` | Optional. A color alone selects `tonal-spot`. A variant without a color fails the build. |
| `localizations` | Locale → name and/or description |
| `githubRepos / extensionRepos` | 1–32 source entries in total. Match id to the manifest. |
| `stableOnly` | Optional per source. Set true to publish only stable versions through a local index. |

## extension/package.json

| Field | Purpose |
|---|---|
| `schema / api` | Both are integer 1 |
| `id / version` | Stable lowercase dotted ID and SemVer without v |
| `displayName / description / keywords` | Display name, summary and keywords |
| `author.name / email / url` | Author and public email required. Homepage optional. |
| `localizations` | Locale → displayName and/or description |
| `license / licensesUrl` | Use an SPDX expression such as `MIT OR Apache-2.0` or include `extension/LICENSE.md`. Update both together when changing the example license. The details URL is optional. |
| `installation_terms.title / text` | Optional installation terms and title |
| `resources.catalog` | resources/catalog.json. Include repositories and templates arrays. At least one entry overall. |
| `repositories[].key / url` | Unique key and HTTPS repository URL |
| `templates[].key / archive` | Unique key and packaged template path |
| `backend.mode / targets` | on_demand or resident, platform → executable |
| `ui.pages / cli.commands / mcp.tools` | Requires backend. Fixed paths below. |

## Native and mixed extensions

Add the following fields to the manifest. Remove resources for a native-only extension. Ship each declared program. Only declare the platforms and interfaces you implement. Native programs run with the user's privileges.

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

Each declaration file needs version 1 and 1–32 entries under pages, commands or tools. Keep each file within 64 KiB. Use id, title and components for pages. Commands and tools need name, title, description, inputSchema and outputSchema. Handler names are optional.

Frame UTF-8 JSON with a four-byte little-endian length on stdin/stdout. Echo hello params as result within five seconds. Keep logs on stderr. For custom builds pass the three verified files as a single workflow artifact named by the artifact input. See [Discord] and [Protocol].

[Package]: https://github.com/ALCOMD/Template-Extension-Package
[Listing]: https://github.com/ALCOMD/Template-Extension-Listing
[Protocol]: https://github.com/ALCOMD/ALCOMD/blob/main/specs/extensions/native-protocol-v1.md
[Discord]: https://github.com/ALCOMD/alcomd-discord-presence
