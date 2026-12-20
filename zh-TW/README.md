# 發佈 ALCOMD 擴充功能

[English](../en-US/README.md) · [日本語](../ja-JP/README.md) · [한국어](../ko-KR/README.md) · [繁體中文](../zh-TW/README.md) · [简体中文](../zh-CN/README.md)

## 建立擴充功能

用 [Package] 建立儲存庫。範例無須編譯即可新增一個套件庫。修改 ID、名稱、作者、授權條款及資源網址。兩份 JSON 必須使用相同 ID。翻譯優先於原文，請更新或移除兩份檔案中的範例翻譯。

```text
extension/package.json
extension/resources/catalog.json
extension/LICENSE.md
source.json
website/
CHANGELOG.md
```

在 CHANGELOG.md 的 `## [0.1.0]` 下填寫發行說明。手動執行 **Release extension** 可驗證三個附件而不發佈。先在本機安裝，啟用後檢查資源，再推送對應的穩定版標籤 `v0.1.0`。

```text
<id>-0.1.0.alcomdextension
<id>-0.1.0.package.json
SHA256SUMS.txt
```

## 發佈目錄

使用 [Listing] 或 Package 隨附的目錄。在 Settings → Pages 選擇 GitHub Actions。siteUrl 填入結尾含 / 的實際 HTTPS 網址。修改 infoLink 或刪除以隱藏按鈕。替換 website 圖片和下方來源。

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

範例列出兩種來源。刪除未用的陣列。省略 repository 即使用目前的 GitHub 儲存庫。extensionRepos 填入作者的 HTTPS 索引網址。每份索引只有一個 ID，沒有整個目錄的安裝按鈕。

單一外部來源保留作者網址。GitHub 或合併來源使用 `<siteUrl><id>/index.json`。依 ID 合併版本，完全相同的項目只保留一份。同一版本的網址、雜湊或其他欄位不同時會停止部署。修正後重新執行 **Build extension listing**。

缺少 source.json 只會略過網站，設定錯誤則失敗。網站每日檢查 main，套件發佈鎖定已審核的 Builder 提交。變更內容請使用新版本。保留的安裝記錄可能拒絕同版替換。

## source.json

| 欄位 | 用途 |
|---|---|
| `name / description` | 目錄名稱與簡介 |
| `author.name / email / url` | 發佈者、滑鼠懸停時顯示的公開電子郵件、首頁 |
| `siteUrl / infoLink.url / infoLink.text` | 網站根網址、按鈕連結與標籤 |
| `bannerUrl / bannerDarkUrl / faviconUrl / faviconDarkUrl` | 深淺橫幅和圖示，使用 website/ 相對路徑或 HTTPS 網址 |
| `theme` | 省略或填入 `{}` 時，使用預設種子色 `#6CB6FF` 和配色方案 `vibrant`。 |
| `theme.color` | 主題物件非空時必填。使用六位十六進位種子色，例如 `#5AC4A3`。 |
| `theme.variant` | 選填。只填顏色時使用調性點綴（`tonal-spot`）。只填配色方案會導致建置失敗。 |
| `localizations` | 各語言的 name、description |
| `githubRepos / extensionRepos` | 共 1 至 32 筆，id 須與資訊清單相同。 |
| `stableOnly` | 每個來源可選填。設為 true 時僅在本站索引收錄穩定版本。 |

## extension/package.json

| 欄位 | 用途 |
|---|---|
| `schema / api` | 皆為整數 1 |
| `id / version` | 以點分隔的小寫固定 ID 與不含 v 的 SemVer |
| `displayName / description / keywords` | 顯示名稱、簡介與關鍵字 |
| `author.name / email / url` | 作者及公開電子郵件必填，網址選填。 |
| `localizations` | 各語言的 displayName、description |
| `license / licensesUrl` | 填寫 SPDX 表達式（例如 `MIT OR Apache-2.0`）或提供 `extension/LICENSE.md`。更換範例授權時請一併更新兩處。詳細資訊連結為選填。 |
| `installation_terms.title / text` | 選用的安裝條款標題與內文 |
| `resources.catalog` | resources/catalog.json 需含 repositories 與 templates 兩個陣列，合計至少一筆。 |
| `repositories[].key / url` | 唯一鍵與 HTTPS 套件庫網址 |
| `templates[].key / archive` | 唯一鍵與封裝內的範本路徑 |
| `backend.mode / targets` | on_demand 或 resident、各平台執行檔 |
| `ui.pages / cli.commands / mcp.tools` | 需要後端，使用下列固定路徑。 |

## 原生及混合擴充功能

新增下列欄位。純原生擴充功能請移除 resources。附上所有宣告的程式，只宣告支援的平台及介面。程式以使用者權限執行。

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

每份宣告檔最多 64 KiB，version 為 1，pages、commands 或 tools 各含 1 至 32 筆。頁面使用 id、title、components。指令與工具必須有 name、title、description、inputSchema、outputSchema，handler 選填。

標準輸入輸出的 UTF-8 JSON 前加 4 位元組小端序長度。5 秒內將 hello 的 params 原樣回傳為 result。記錄寫入 stderr。自訂建置將三個驗證過的檔案放在同一份產物，名稱傳給 artifact。參閱 [Discord] 和 [Protocol]。

[Package]: https://github.com/ALCOMD/Template-Extension-Package
[Listing]: https://github.com/ALCOMD/Template-Extension-Listing
[Protocol]: https://github.com/ALCOMD/ALCOMD/blob/main/specs/extensions/native-protocol-v1.md
[Discord]: https://github.com/ALCOMD/alcomd-discord-presence
