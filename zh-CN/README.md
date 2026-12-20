# 发布 ALCOMD 扩展

[English](../en-US/README.md) · [日本語](../ja-JP/README.md) · [한국어](../ko-KR/README.md) · [繁體中文](../zh-TW/README.md) · [简体中文](../zh-CN/README.md)

## 创建扩展

用 [Package] 创建仓库。示例无需编译即可添加一个软件包仓库。替换 ID、名称、作者、许可证和资源网址，两份 JSON 的 ID 应一致。译文优先于原文，请同步修改或删除两份文件里的示例翻译。

```text
extension/package.json
extension/resources/catalog.json
extension/LICENSE.md
source.json
website/
CHANGELOG.md
```

在 CHANGELOG.md 的 `## [0.1.0]` 下写发布说明。手动运行 **Release extension** 验证三件附件，不会发布。先在本地安装并启用，确认资源可用，再推送对应的稳定版标签 `v0.1.0`。

```text
<id>-0.1.0.alcomdextension
<id>-0.1.0.package.json
SHA256SUMS.txt
```

## 发布目录

使用 [Listing] 或 Package 自带的目录。在 Settings → Pages 选择 GitHub Actions。siteUrl 填写以 / 结尾的实际 HTTPS 根地址。修改 infoLink 或删除它来隐藏按钮。替换 website 图片并设置下列来源。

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

示例列出两种来源。删除不用的数组。省略 repository 就使用当前 GitHub 仓库。extensionRepos 填写作者的 HTTPS 索引地址。每份索引只有一个 ID，目录没有总安装入口。

单一外部源保留作者网址。GitHub 或合并来源使用 `<siteUrl><id>/index.json`。按 ID 合并版本，完全相同的条目只保留一份。同版本的网址、摘要等任一字段不一致会阻止部署。修正后重新运行 **Build extension listing**。

缺少 source.json 仅跳过网站，配置错误则失败。网站每天检查 main，包发布固定到审核过的 Builder 提交。内容变更请用新版本，已有安装记录可能拒绝同版替换。

## source.json

| 字段 | 用途 |
|---|---|
| `name / description` | 目录名称与简介 |
| `author.name / email / url` | 发布者、悬停时显示的公开联系邮箱、主页 |
| `siteUrl / infoLink.url / infoLink.text` | 网站根地址、按钮链接及文字 |
| `bannerUrl / bannerDarkUrl / faviconUrl / faviconDarkUrl` | 深浅横幅和图标，使用 website/ 相对路径或 HTTPS 地址 |
| `theme` | 省略或填写 `{}` 时，使用默认种子色 `#6CB6FF` 和配色方案 `vibrant`。 |
| `theme.color` | 主题对象非空时必填。使用六位十六进制种子色，例如 `#5AC4A3`。 |
| `theme.variant` | 可选。只填颜色时使用调性点缀（`tonal-spot`）。只填配色方案会导致构建失败。 |
| `localizations` | 各语言的 name、description |
| `githubRepos / extensionRepos` | 共 1 至 32 项，id 须与清单一致。 |
| `stableOnly` | 每个来源可选。设为 true 时仅在本站索引收录稳定版。 |

## extension/package.json

| 字段 | 用途 |
|---|---|
| `schema / api` | 均为整数 1 |
| `id / version` | 小写点分隔固定 ID 和不带 v 的 SemVer |
| `displayName / description / keywords` | 显示名称、简介和关键词 |
| `author.name / email / url` | 作者与公开邮箱必填，主页选填。 |
| `localizations` | 各语言的 displayName、description |
| `license / licensesUrl` | 填写 SPDX 表达式（如 `MIT OR Apache-2.0`）或提供 `extension/LICENSE.md`。更换示例许可时同步修改两处。详情链接可选。 |
| `installation_terms.title / text` | 可选的安装条款标题及正文 |
| `resources.catalog` | resources/catalog.json 需含 repositories 和 templates 两个数组，合计至少一项。 |
| `repositories[].key / url` | 唯一键及 HTTPS 软件包仓库地址 |
| `templates[].key / archive` | 唯一键及包内模板路径 |
| `backend.mode / targets` | on_demand 或 resident、各平台程序路径 |
| `ui.pages / cli.commands / mcp.tools` | 需要后端，使用下列固定路径。 |

## 原生和混合扩展

添加以下字段。纯原生扩展请移除 resources。附带全部声明的程序，只声明支持的平台和接口。程序以用户权限运行。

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

每份声明文件最多 64 KiB，version 为 1，pages、commands 或 tools 数组含 1 到 32 项。页面使用 id、title、components。命令和工具必填 name、title、description、inputSchema、outputSchema，handler 可选。

标准输入输出的 UTF-8 JSON 前加 4 字节小端长度。5 秒内将 hello 的 params 原样作为 result 返回。日志写入 stderr。自定义构建将三份已核验附件放在同一个工作流产物中，名称传给 artifact。参阅 [Discord] 和 [Protocol]。

[Package]: https://github.com/ALCOMD/Template-Extension-Package
[Listing]: https://github.com/ALCOMD/Template-Extension-Listing
[Protocol]: https://github.com/ALCOMD/ALCOMD/blob/main/specs/extensions/native-protocol-v1.md
[Discord]: https://github.com/ALCOMD/alcomd-discord-presence
