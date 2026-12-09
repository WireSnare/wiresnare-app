<p align="center">
  <img src="assets/readme-banner-ko.svg" width="960" alt="WireSnare — Windows에서 앱의 통신을 수집하고 패킷을 분석하며 요청을 테스트하는 도구" />
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>한국어</strong>
</p>

<p align="center">
  <a href="https://wiresnare.site">제품 소개</a> ·
  <a href="https://wiresnare.site/docs.html">사용 설명서</a> ·
  <a href="https://wiresnare.site/download.html">다운로드 현황</a> ·
  <a href="https://github.com/WireSnare/wiresnare-app/issues">문제 제보</a>
</p>

WireSnare는 허가된 앱·웹 보안 테스트를 위해 트래픽 수집, HTTP History, 요청·응답 확인, 요청 재전송을 하나의 Windows 작업 공간에 모은 데스크톱 도구입니다.

> **Beta 1.0.1을 준비 중입니다.** 현재 공개 설치 파일과 Pro 결제는 제공하지 않습니다. 최신 상태는 [다운로드 페이지](https://wiresnare.site/download.html)에서 확인하세요.

## 테스트 중인 트래픽을 한눈에

<p align="center">
  <img src="assets/workbench-framed-ko.svg" width="960" alt="푸른 배경 위에 떠 있는 WireSnare 창. 예시 HTTP History와 나란히 표시된 요청·응답 화면" />
</p>

<p align="center"><sub>실제 WireSnare 화면에 예시 트래픽을 표시했습니다. 실제 대상 데이터는 포함하지 않았습니다.</sub></p>

## 주요 기능

- **트래픽 수집:** 로컬 프록시 또는 TUN 모드로 테스트 중인 앱의 통신을 수집합니다.
- **기록 분석:** HTTP(S), WebSocket, TCP, UDP 기록을 살펴봅니다. History 검색과 포함·제외 Scope 규칙으로 볼 대상을 좁힙니다.
- **요청 테스트:** Intercept에서 트래픽을 보류·검토하고, Request Lab에서 HTTP 요청을 수정해 다시 보냅니다.
- **Pro로 확장:** Discovery, Target Intelligence, Fuzzer, Scripts, Plugins, AI 작업 공간 등의 기능을 추가합니다. Pro가 제공되면 유효한 이용권이 필요합니다.

## 트래픽에서 분석 기록까지

![앱과 대상 서버의 통신이 WireSnare를 거쳐 History에 기록되고, 이를 검토하거나 Request Lab에서 다시 테스트하는 흐름](assets/readme-workflow-ko.svg)

이 그림은 사용자 관점의 개념도이며 실제 프로토콜 바이트 흐름을 나타내지 않습니다. Intercept는 선택 기능이고 Request Lab은 사용자가 보내기를 선택할 때만 새 테스트 요청을 전송합니다.

Free와 Pro는 같은 Windows 설치 파일을 사용할 예정입니다. 키 없이 Free로 시작하고, 유효한 키가 있으면 같은 앱에서 Pro를 활성화할 수 있습니다. 기능별 안내와 출시 현황은 [제품 사이트](https://wiresnare.site)와 [사용 설명서](https://wiresnare.site/docs.html)에서 확인하세요.

## 다운로드와 업데이트

첫 공개 설치 파일은 **아직 배포하지 않았습니다.** 공개 후에는 [공식 다운로드 페이지](https://wiresnare.site/download.html) 또는 이 저장소의 [Releases](https://github.com/WireSnare/wiresnare-app/releases)에서 받을 수 있습니다. GitHub Draft 릴리즈는 QA 후보이며 공개 다운로드가 아닙니다.

공개된 파일을 설치하기 전에는 함께 제공하는 `SHA256SUMS.json`과 설치 파일의 SHA-256 값을 비교하세요. 초기 설치 파일에는 Windows 코드 서명이 없어 게시자 확인이나 SmartScreen 안내가 표시될 수 있습니다. GitHub에서 자동으로 생성하는 **Source code** 압축 파일에는 WireSnare 앱이 들어 있지 않습니다.

## 문서와 지원

| 항목 | 링크 |
| --- | --- |
| 제품 소개 | [wiresnare.site](https://wiresnare.site) |
| 사용 설명서 | [문서](https://wiresnare.site/docs.html) |
| 버전별 변경 내역 | [변경 내역](https://wiresnare.site/releases.html) |
| 오류·기능 제안 | [GitHub Issues](https://github.com/WireSnare/wiresnare-app/issues) |
| 비공개 문의·보안 제보 | [support@wiresnare.site](mailto:support@wiresnare.site) · [보안 제보 안내](SECURITY.md) |

공개 이슈에는 비밀번호, 세션 쿠키, 개인키, 개인정보가 들어 있는 캡처 내용을 올리지 마세요. 보안 취약점은 [비공개로 제보](SECURITY.md)해 주세요.

## 이 저장소의 범위

이 저장소에는 공개 제품 정보와 지원용 파일만 있습니다. WireSnare 앱 소스코드를 공개하거나 소스코드 사용 권한을 부여하지 않습니다. Pro 및 내부 QA 빌드도 이곳에 공개하지 않습니다.
