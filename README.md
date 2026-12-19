# 위아째낑-We're Checkin'

F1 중계, 온보드 영상, 라이브 타이밍을 여러 모니터에 배치하고 같은 장면에 맞춰 볼 수 있는 데스크톱 앱입니다.

**[화면으로 보는 사용 가이드](https://github.com/gomjirak0803/were-checkin-releases/tree/main/guide#readme)** · [PDF 받기](https://github.com/gomjirak0803/were-checkin-releases/raw/refs/heads/main/guide/Were-Checkin-Guide.pdf) · [검색용 HTML 받기 · ZIP](https://github.com/gomjirak0803/were-checkin-releases/raw/refs/heads/main/guide/Were-Checkin-Guide-HTML.zip)

처음에는 01~04에서 보드를 열고 서로 연결하는 방법을 익혀 보세요. 쿠팡플레이와 F1TV를 맞출 때는 [레이스·스프린트](https://github.com/gomjirak0803/were-checkin-releases/tree/main/guide#part-09) 또는 [연습 주행·퀄리파잉](https://github.com/gomjirak0803/were-checkin-releases/tree/main/guide#part-10)으로 바로 이동하세요.

**[세션별 화면 구성과 보드 연동표](https://github.com/gomjirak0803/were-checkin-releases/tree/main/guide#part-30)** · [드라이버 트래커](https://github.com/gomjirak0803/were-checkin-releases/tree/main/guide#part-15) · [피트 복귀 예측](https://github.com/gomjirak0803/were-checkin-releases/tree/main/guide#part-16) · [OT 배지](https://github.com/gomjirak0803/were-checkin-releases/tree/main/guide#part-17) · [황색기와 관련 차량](https://github.com/gomjirak0803/were-checkin-releases/tree/main/guide#part-18)

| 운영체제 | 다운로드 | 설치 파일 |
| --- | --- | --- |
| Windows x64 | **[최신 정식판](https://github.com/gomjirak0803/were-checkin-releases/releases/latest)** | `.exe` |
| macOS · Apple Silicon(M 시리즈) | **[Mac 정식판 · Apple Silicon](https://github.com/gomjirak0803/were-checkin-releases/releases/download/v1.0.2/Were-Checkin-1.0.2-arm64.dmg)** | `arm64.dmg` |
| macOS · Intel | **[Mac 정식판 · Intel](https://github.com/gomjirak0803/were-checkin-releases/releases/download/v1.0.2/Were-Checkin-1.0.2-x64.dmg)** | `x64.dmg` |

## Windows 설치

1. 위 링크에서 파일 이름이 `Were-Checkin-Setup-`으로 시작하는 **`.exe` 파일 하나**를 받으세요.
2. 데모나 기존 앱을 완전히 종료하고 설치 파일을 실행하세요. 데모를 사용했다면 첫 실행 시 같은 PC의 보드와 로그인 설정을 가져옵니다. 데모 원본은 유지됩니다.
3. 앱을 열고 사용할 모드를 선택하세요. 인증이 만료된 경우 다시 로그인해 주세요.

> **설치 전 확인**
>
> 1.0.2는 Windows 게시자 서명이 없어 알 수 없는 게시자 경고가 표시될 수 있습니다. 다운로드한 파일의 SHA-256을 릴리스에 적힌 값과 비교하세요. 값이 다르거나 출처가 불분명하면 실행하지 마세요.
>
> 이 버전은 지원이 종료된 Electron 35를 사용합니다. 앱을 제거한 뒤에도 사용자 설정과 로그인 정보가 PC에 남을 수 있습니다. 공용 PC에서는 사용을 피하세요.

## Mac 설치

 → **이 Mac에 관하여**에서 칩이나 프로세서를 확인하세요. **Apple M 시리즈**는 `arm64.dmg`, **Intel**은 `x64.dmg`로 끝나는 파일을 선택하세요.

두 빌드 모두 macOS 앱에 임시 서명을 적용했으며 Apple Developer ID 서명과 공증을 받지 않았습니다. macOS에서 실행을 차단하면 보안 설정을 그대로 유지하고 차단 문구를 알려 주세요.

1. [정식판 안내](https://github.com/gomjirak0803/were-checkin-releases/releases/latest)에서 DMG를 내려받고 SHA-256을 확인하세요.
2. 기존 앱은 **⌘Q**로 종료하세요. DMG를 열어 앱을 **응용 프로그램** 폴더에 복사하고 기존 앱이 있으면 **대치**를 선택하세요. 디스크 이미지를 추출한 뒤 앱을 실행하세요.
3. mac.1–mac.3 사용자는 `v1.0.2` 정식판을 한 번 직접 설치하세요. 기존 Preview 프로필(`Were Checkin Preview`)만 있는 경우 해당 설정이 이어지며, 정식 프로필(`Were Checkin`)이 이미 있으면 별도 병합 없이 정식 프로필을 사용합니다(수동으로 폴더를 합치지 마세요). 인증이나 API 키가 복원되지 않으면 다시 로그인하거나 키를 입력해 주세요. 이후에는 앱에서 새 버전을 확인하고 이 Mac에 맞는 DMG를 받을 수 있습니다.
4. **AI 자막 → 로컬 Whisper 관리 → 모델 다운로드**를 누르면 로컬 Whisper가 영어 자막을 만듭니다. M 시리즈는 Metal이 기본이며 CPU로 바꿀 수 있습니다. Intel은 CPU를 사용합니다. 외부 번역 API는 별도 키가 필요하며 요금이 발생할 수 있습니다.

Windows에서 보드를 옮기려면 앱을 종료한 뒤 데모의 `%APPDATA%\F1 Live Timing Demo Release\workspace-settings.json` 또는 정식판의 `%APPDATA%\Were Checkin\workspace-settings.json`만 본인 Mac에 복사하세요. F1TV 구독 계정으로 로그인하고 앱 버전 → **Windows 보드 배치 가져오기**에서 파일을 선택하세요. 기존 보드에 새 창이 추가됩니다. 로그인 정보와 API 키는 옮기지 않습니다.

## 처음 시청하기

| 하고 싶은 일 | 방법 |
| --- | --- |
| 타이밍만 바로 보기 | 첫 화면에서 **Live Timing**을 선택하고 **Open Live Timing**을 누르세요. 로그인 없이 시작할 수 있습니다. |
| 보드에 화면 배치하기 | **Open Board**로 보드를 열고 원하는 소스를 끌어 놓으세요. 네 모서리에 하나씩 놓으면 최대 4개 화면을 볼 수 있습니다. |
| 중계와 데이터 맞추기 | **싱크 센터**에서 레이스는 **공식 이벤트**, 연습 주행과 퀄리파잉은 **남은 시간**을 선택하세요. 쿠팡플레이가 보드에 있으면 해당 영상이 기준으로 고정됩니다. |
| 새 버전 확인하기 | 앱 이름 아래 버전 → **업데이트 확인**을 누르세요. Mac 정식판은 **DMG 받기** → **Finder에서 보기**로 이 Mac에 맞는 파일을 찾을 수 있습니다. 시청을 마친 뒤 ⌘Q로 종료하고 위 설치 절차에 따라 앱을 교체하세요. |

이 앱은 비공식 팬 프로젝트입니다. 영상 이용에는 해당 서비스의 계정과 시청 권한이 필요합니다. 구독 등급과 세션에 따라 제공되는 영상과 데이터가 다를 수 있습니다.

## 문제가 생겼다면

[GitHub Issues](https://github.com/gomjirak0803/were-checkin-releases/issues/new)에 앱 버전, 운영체제 버전, 발생 순서, 예상한 동작과 실제 결과를 적어 주세요. Mac에서는 칩 종류를, 화면 배치 문제라면 해상도와 배율도 알려 주세요.

**제보 내용은 공개됩니다.** 이메일, 계정 정보, API 키, 쿠키, 인증 토큰과 원본 로그는 올리지 마세요. 스크린샷에서도 개인정보를 가려 주세요.
