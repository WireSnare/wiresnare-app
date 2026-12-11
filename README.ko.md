<p align="center">
  <img src="assets/readme-banner-ko.svg" width="960" alt="WireSnare — Windows에서 앱의 통신을 수집하고 패킷을 분석하며 요청을 테스트하는 도구" />
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>한국어</strong>
</p>

<p align="center">
  <a href="https://wiresnare.site">제품 소개</a> ·
  <a href="https://wiresnare.site/docs.html">사용 설명서</a> ·
  <a href="https://wiresnare.site/download.html">다운로드</a> ·
  <a href="https://wiresnare.site/releases.html">변경 내역</a> ·
  <a href="https://github.com/WireSnare/wiresnare-app/issues">문제 제보</a>
</p>

WireSnare는 허가된 앱·웹 보안 테스트에서 실시간 트래픽을 재현 가능한 요청으로 이어주는 Windows 작업 공간입니다. Proxy 또는 TUN으로 수집하고, 요청·응답 근거를 살펴본 뒤, 필요할 때 수정한 요청을 다시 보낼 수 있습니다.

## 테스트 중인 트래픽을 한눈에

<p align="center">
  <a href="assets/overview-ko.png"><img src="assets/overview-ko.png" width="720" alt="API 검색 요청과 응답을 선택해 보여주는 WireSnare History 화면" /></a>
</p>

<p align="center"><sub>실제 WireSnare UI에 예시 트래픽을 표시했습니다. 클릭하면 원본 크기로 볼 수 있으며 실제 대상 데이터는 포함하지 않았습니다.</sub></p>

## 주요 기능

- **트래픽 수집:** 로컬 프록시 또는 TUN 모드로 테스트 중인 앱의 통신을 수집합니다.
- **기록 분석:** HTTP(S), WebSocket, TCP, UDP 기록을 살펴봅니다. History 검색과 포함·제외 Scope 규칙으로 볼 대상을 좁힙니다.
- **요청 테스트:** Intercept에서 트래픽을 보류·검토하고, Request Lab에서 HTTP 요청을 수정해 다시 보냅니다.

## 작업 화면 살펴보기

| Request Lab | Intercept |
| --- | --- |
| <a href="assets/request-lab-ko.png"><img src="assets/request-lab-ko.png" width="320" alt="요청을 수정하고 응답을 나란히 확인하는 Request Lab" /></a> | <a href="assets/intercept-ko.png"><img src="assets/intercept-ko.png" width="320" alt="요청 세 건을 보류하고 선택한 내용을 보여주는 Intercept" /></a> |
| **Target Intelligence** | **테마 설정** |
| <a href="assets/target-ko.png"><img src="assets/target-ko.png" width="320" alt="관계 단계 3을 선택한 Target Intelligence Host 관계도" /></a> | <a href="assets/settings-ko.png"><img src="assets/settings-ko.png" width="320" alt="Custom 테마를 선택한 설정 화면" /></a> |

<sub>현재 앱 UI와 시연용 예시 데이터로 만든 이미지입니다. 실제 수집 장면이나 성능 측정 결과는 아닙니다.</sub>

## 트래픽에서 분석 기록까지

![앱과 대상 서버의 통신이 WireSnare를 거쳐 History에 기록되고, 이를 검토하거나 Request Lab에서 다시 테스트하는 흐름](assets/readme-workflow-ko.svg)

이 그림은 사용자 관점의 개념도이며 실제 프로토콜 바이트 흐름을 나타내지 않습니다. Intercept는 선택 기능이고 Request Lab은 사용자가 보내기를 선택할 때만 새 테스트 요청을 전송합니다.

## WireSnare 더 알아보기

| 항목 | 링크 |
| --- | --- |
| 제품과 기능 | [wiresnare.site](https://wiresnare.site) |
| 사용 설명서 | [문서](https://wiresnare.site/docs.html) |
| 배포 현황과 설치 | [다운로드](https://wiresnare.site/download.html) |
| 버전별 변경 내역 | [변경 내역](https://wiresnare.site/releases.html) |
| 이용권과 가격 | [요금제](https://wiresnare.site/pricing.html) |

## 의견과 보안 제보

오류나 기능 제안은 [GitHub Issues](https://github.com/WireSnare/wiresnare-app/issues)에 남겨주세요. 비공개 문의나 보안 문제는 [support@wiresnare.site](mailto:support@wiresnare.site)로 보내고 [보안 제보 안내](SECURITY.md)를 확인해 주세요. 공개 이슈에는 인증 정보나 민감한 캡처 내용을 올리지 마세요.

## 이 저장소의 범위

이 저장소에는 공개 제품 정보와 지원용 파일만 있습니다. 앱 소스코드는 별도로 비공개 관리합니다. GitHub에서 자동 생성하는 **Source code** 압축 파일에는 WireSnare 앱이 들어 있지 않으며, 이 저장소가 앱 소스코드의 사용 권한을 부여하는 것은 아닙니다.
