<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../branding/xtrim-dark.png">
    <img src="../../branding/xtrim-light.png" width="112" height="112" alt="Xtrim Pro">
  </picture>
</p>

<h1 align="center">Xtrim Pro</h1>

<p align="center" dir="ltr"><a href="../../README.md">English</a> · <a href="../../docs/lang/zh-Hans.md">简体中文</a> · <a href="../../docs/lang/zh-Hant.md">繁體中文</a> · <a href="../../docs/lang/ja.md">日本語</a> · <strong>한국어</strong> · <a href="../../docs/lang/ru.md">Русский</a> · <a href="../../docs/lang/tr.md">Türkçe</a> · <a href="../../docs/lang/vi.md">Tiếng Việt</a> · <a href="../../docs/lang/ar.md">العربية</a> · <a href="../../docs/lang/fa.md">فارسی</a></p>

Mac에서 프록시와 VPN을 전환하고 실시간 트래픽을 보면서 네트워크 병목을 찾으세요.

Apple Silicon · macOS 14 이상

<a href="https://github.com/Zichao-xu/Xtrim-Pro/releases/latest/download/Xtrim-macOS.dmg"><strong>Mac용 다운로드(DMG)</strong></a> · <a href="https://github.com/Zichao-xu/Xtrim-Pro/releases/latest">릴리스 노트 및 체크섬</a> · <a href="https://github.com/Zichao-xu/Xtrim-Pro/issues">문제 신고</a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../docs/images/hud-dark.png">
  <img src="../../docs/images/hud-light.png" alt="최근 30초 동안의 송수신 속도, 핸드셰이크 및 연결 복구 기록">
</picture>

<p align="center"><a href="../../docs/images/hud-motion.mp4">10초 데모 보기</a> · 가상 데이터 사용</p>

## 시작하기

> **설치 전 확인** — 현재 빌드는 Apple Developer ID 서명과 Apple 공증을 받지 않았습니다. 로컬 제어 인터페이스가 호출자를 인증하지 않아 같은 Mac의 다른 사용자나 프로세스도 연결을 제어할 수 있습니다. 신뢰할 수 있는 개인용 Mac에서만 사용하세요.

**Pro v61에서 AXIS 개별 프로필이나 메시를 사용하려면 [Mac용 Xtrim v65 명령줄 도구](https://github.com/Zichao-xu/Xtrim/releases/download/v65/xtrim-darwin-arm64.zip)를 별도로 설치하세요.** 업데이트할 때는 기존 연결을 끊고 Pro를 먼저 종료하세요. [체크섬](https://github.com/Zichao-xu/Xtrim/releases/download/v65/SHA256SUMS)을 확인하고 압축을 푼 폴더에서 `sudo ./xtrim install`을 실행하세요. mihomo만 사용한다면 이 단계는 건너뛰세요.

1. DMG를 열고 **Xtrim.app**을 응용 프로그램 폴더로 드래그하세요. 처음 실행할 때 안내에 따라 백그라운드 서비스 설치를 허용하세요.
2. 아래에서 연결 방식을 선택하세요. 프록시 설정이나 AXIS 네트워크를 직접 준비해야 합니다.
3. VPN에서 연결한 다음 원하는 사이트나 기기에 접속해 보세요. 정상 작동을 확인한 후 필요하면 자동 연결을 켜세요.

| 사용 환경 | 연결 방법 |
| --- | --- |
| 라우터의 mihomo, OpenClash 또는 Nikki | 패널 → 설정 → 라우터에서 SSH로 설정을 동기화한 후 VPN에서 mihomo를 선택하세요. |
| 페어링한 AXIS 터널 | 프로필에서 `.conf` 파일을 가져온 후 VPN에서 AXIS를 선택하세요. 사용자 공간 모드에서는 커널 확장 프로그램이 필요하지 않습니다. |
| AXIS 메시 네트워크(실험 기능) | [동일한 v65 커널 확장 프로그램](https://github.com/Zichao-xu/Xtrim/releases/download/v65/axis-kext-darwin-arm64.zip)을 설치하려면 Mac의 보안 수준을 낮춰야 합니다. 먼저 동봉된 안내를 읽으세요. VPN → AXIS에서 메시 기기에 접속하거나 허가된 기기를 인터넷 출구로 선택하세요. |

AXIS와 mihomo 중 하나만 활성화할 수 있습니다. AXIS 메시 출구는 IPv4와 시스템 DNS를 처리합니다. IPv6는 기존 로컬 연결을 사용합니다.

<details open>
<summary>v60 내장 메시에서 Pro v61로 이전하기</summary>

별도 설치한 Xtrim에서 이미 네트워크에 가입했다면 그대로 사용할 수 있습니다. Pro v60 내장 메시만 사용한 경우 관리자에게 새 초대를 요청하고 Xtrim에서 다시 가입하세요. 기존 네트워크의 관리자는 Xtrim에서 네트워크를 다시 만들고 기기를 초대하세요.

네트워크를 만들거나 가입하면 Xtrim이 자동으로 연결됩니다. Pro로 연결하기 전에 Xtrim에서 일반 연결을 끊거나 `sudo /Library/Xtrim/xtrim down`을 실행하세요. Pro가 연결을 관리하면 재부팅해도 일반 연결은 직접 다시 시작할 때까지 꺼져 있습니다.

</details>

## 주요 기능

| 기능 | 사용 방법 |
| --- | --- |
| 링크 무대 | 최근 30초간의 트래픽, 핸드셰이크 및 복구 기록을 확인하세요. 그래프를 클릭하면 해당 시점의 값이 고정됩니다. |
| 패널 | 프록시 노드를 전환하고 정책 그룹, 구독 및 도메인 규칙을 확인하세요. |
| 속도 측정 | Mac, 라우터 또는 SSH 호스트에서 테스트를 실행하고 iperf3로 두 기기 간 처리량을 비교하세요. |
| 보호 | 신뢰하는 네트워크에서는 연결을 끊고, 그 밖의 네트워크에서는 설정에 따라 자동으로 연결합니다. |
| Purity | 출구를 전환하는 동안에도 물리 네트워크 인터페이스를 보호합니다. 신뢰하는 게이트웨이에서 프록시 작동이 확인된 경우에만 직접 연결을 허용하는 예외가 적용됩니다. |
| 파일 전송 | LocalSend 호환 기기와 파일을 주고받습니다. 수신 전에는 확인이 필요합니다. |

## 자주 묻는 질문

<details>
<summary>앱을 종료해도 왜 연결이 유지되나요?</summary>

백그라운드 서비스가 따로 실행됩니다. 연결과 보호 기능을 모두 중단하려면 앱을 종료하기 전에 중지를 클릭하세요. 연결 상태는 Xtrim Pro에서 확인할 수 있습니다.

</details>

<details>
<summary>업데이트하거나 제거하려면 어떻게 하나요?</summary>

- **업데이트** — 중지를 클릭하고 앱을 종료하세요. 응용 프로그램 폴더의 Xtrim.app을 새 버전으로 교체한 후 다시 열고 안내에 따라 백그라운드 서비스를 업데이트하세요.
- **제거** — 연결을 끊고 설정 → 백그라운드 서비스 → 제거를 선택한 다음 앱을 삭제하세요. 설정과 받은 파일은 남습니다.

</details>

<details>
<summary>어떤 데이터가 Mac 외부로 전송되나요?</summary>

설정은 Mac에 저장됩니다. 연결 시 지정한 서버와 컨트롤러에 접속합니다. 프록시 개요는 기본적으로 외부 서비스를 통해 공인 IP와 연결 상태를 확인합니다. 자동 확인은 끌 수 있습니다. 로컬 네트워크에서 기기를 검색하며 설정에서 파일 수신을 끌 수 있습니다.

문제를 신고할 때 앱 및 macOS 버전과 재현 단계를 알려 주세요. 로그에서 개인 키, 컨트롤러 인증 정보 및 개인 주소를 지우고 전체 설정 파일은 올리지 마세요.

</details>

## 관련 링크

[이전 버전](../../docs/releases/README.md) · [이전 이슈 번호 대조표](../../docs/issues.md) · [타사 라이선스 및 소스 코드](../../components/README.md) · [다른 플랫폼용 Xtrim](https://github.com/Zichao-xu/Xtrim)

Xtrim Pro는 비공개 소프트웨어입니다. 이 저장소에서 앱을 다운로드하고 문제를 신고하며 오픈 소스 구성 요소의 소스 코드를 확인할 수 있습니다.
