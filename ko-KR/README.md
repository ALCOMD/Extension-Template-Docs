# ALCOMD 확장 게시하기

[English](../en-US/README.md) · [日本語](../ja-JP/README.md) · [한국어](../ko-KR/README.md) · [繁體中文](../zh-TW/README.md) · [简体中文](../zh-CN/README.md)

## 확장 만들기

[Package]로 저장소를 만드세요. 예제는 컴파일 없이 저장소 하나를 추가합니다. ID, 이름, 작성자, 라이선스, 리소스 URL을 바꾸고 두 JSON 파일에 같은 ID를 쓰세요. 번역이 기본 문구보다 우선하므로 두 파일의 예제 번역을 수정하거나 삭제하세요.

```text
extension/package.json
extension/resources/catalog.json
extension/LICENSE.md
source.json
website/
CHANGELOG.md
```

CHANGELOG.md의 `## [0.1.0]` 아래에 변경 사항을 적으세요. **Release extension**을 수동 실행하면 게시하지 않고 파일 세 개를 검사합니다. 로컬 설치 후 활성화하여 리소스를 확인하고 정식 태그 `v0.1.0`을 푸시하세요.

```text
<id>-0.1.0.alcomdextension
<id>-0.1.0.package.json
SHA256SUMS.txt
```

## 목록 게시하기

[Listing] 또는 Package에 포함된 목록을 사용하세요. Settings → Pages에서 GitHub Actions를 선택하세요. siteUrl에는 / 로 끝나는 실제 HTTPS 주소를 적으세요. infoLink를 바꾸거나 삭제해 버튼을 숨기세요. website의 이미지와 아래 소스를 교체하세요.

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

예제는 두 소스를 모두 보여 줍니다. 사용하지 않는 배열은 지우세요. repository를 생략하면 현재 GitHub 저장소를 사용합니다. extensionRepos에는 작성자의 HTTPS 인덱스 URL을 넣으세요. 인덱스 하나에 ID 하나만 들어가며 일괄 설치는 지원하지 않습니다.

단일 외부 소스는 작성자 URL을 유지합니다. GitHub 또는 병합된 소스는 `<siteUrl><id>/index.json`을 사용합니다. ID별 버전을 합치고 동일 항목은 하나만 남깁니다. 같은 버전에서 URL이나 해시 등이 다르면 배포가 중단됩니다. 소스를 수정하고 **Build extension listing**을 다시 실행하세요.

source.json이 없으면 웹사이트만 건너뜁니다. 잘못된 설정은 실패합니다. 사이트는 매일 main을 확인하고 패키지는 검토한 Builder 커밋으로 게시합니다. 내용을 바꾸면 새 버전을 사용하세요. 이전 설치 기록이 있으면 같은 버전으로 교체할 수 없습니다.

## source.json

| 필드 | 용도 |
|---|---|
| `name / description` | 목록 제목과 소개 |
| `author.name / email / url` | 게시자, 마우스를 올리면 보이는 공개 이메일, 홈페이지 |
| `siteUrl / infoLink.url / infoLink.text` | 사이트 루트, 버튼 주소와 이름 |
| `bannerUrl / bannerDarkUrl / faviconUrl / faviconDarkUrl` | 밝은 테마와 어두운 테마의 배너와 아이콘. website/ 경로 또는 HTTPS 주소 |
| `theme` | 생략하거나 `{}`로 두면 기본값인 `#6CB6FF`와 `vibrant`를 사용합니다. |
| `theme.color` | 테마 객체가 비어 있지 않으면 필수입니다. `#5AC4A3`과 같은 6자리 16진수 색상을 입력하세요. |
| `theme.variant` | 선택 사항입니다. 색상만 지정하면 `tonal-spot`이 적용됩니다. 색상 없이 배색만 지정하면 빌드에 실패합니다. |
| `localizations` | 언어 태그별 name 또는 description |
| `githubRepos / extensionRepos` | 소스 총 1~32개. id는 매니페스트와 같아야 합니다. |
| `stableOnly` | 소스별로 true를 지정하면 안정 버전만 자체 인덱스에 게시합니다. |

## extension/package.json

| 필드 | 용도 |
|---|---|
| `schema / api` | 둘 다 정수 1 |
| `id / version` | 소문자 점 구분 고유 ID와 v 없는 SemVer |
| `displayName / description / keywords` | 표시 이름, 요약, 키워드 |
| `author.name / email / url` | 작성자와 공개 이메일 필수. 홈페이지 선택. |
| `localizations` | 언어 태그별 displayName 또는 description |
| `license / licensesUrl` | `MIT OR Apache-2.0` 같은 SPDX 표현식을 입력하거나 `extension/LICENSE.md`를 포함하세요. 예제 라이선스를 변경할 때는 두 곳 모두 수정하세요. 상세 URL은 선택 사항입니다. |
| `installation_terms.title / text` | 선택적 설치 약관 제목과 본문 |
| `resources.catalog` | resources/catalog.json에 repositories와 templates 배열을 모두 넣고 합계 한 개 이상 등록하세요. |
| `repositories[].key / url` | 고유 키와 HTTPS 저장소 주소 |
| `templates[].key / archive` | 고유 키와 패키지 안의 템플릿 경로 |
| `backend.mode / targets` | on_demand 또는 resident, 플랫폼별 실행 파일 |
| `ui.pages / cli.commands / mcp.tools` | 백엔드 필수. 아래 고정 경로를 사용하세요. |

## 네이티브 및 혼합 확장

다음 필드를 추가하세요. 네이티브 전용이면 resources를 제거하세요. 선언한 프로그램을 포함하고 지원하는 플랫폼과 인터페이스만 적으세요. 프로그램은 사용자 권한으로 실행됩니다.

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

선언 파일은 각각 64 KiB 이하로 작성하고 version 1과 pages, commands 또는 tools 배열에 1~32개 항목을 포함하세요. 페이지에는 id, title, components가 필요합니다. 명령과 도구에는 name, title, description, inputSchema, outputSchema가 필요하며 handler는 선택 사항입니다.

표준 입출력의 UTF-8 JSON 앞에 4바이트 리틀 엔디언 길이를 붙이세요. 5초 안에 hello의 params를 result로 돌려주세요. 로그는 stderr에 기록하세요. 사용자 빌드는 검증한 세 파일을 한 아티팩트로 올리고 이름을 artifact에 전달하세요. [Discord]와 [Protocol]을 참조하세요.

[Package]: https://github.com/ALCOMD/Template-Extension-Package
[Listing]: https://github.com/ALCOMD/Template-Extension-Listing
[Protocol]: https://github.com/ALCOMD/ALCOMD/blob/main/specs/extensions/native-protocol-v1.md
[Discord]: https://github.com/ALCOMD/alcomd-discord-presence
