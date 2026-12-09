<p align="center">
  <img src="assets/readme-banner.svg" width="960" alt="WireSnare — see what your applications send. Capture traffic, inspect evidence, and test requests on Windows." />
</p>

<p align="center">
  <a href="https://wiresnare.site">Website</a> ·
  <a href="https://wiresnare.site/docs.html">Documentation</a> ·
  <a href="https://wiresnare.site/download.html">Download status</a> ·
  <a href="https://github.com/WireSnare/wiresnare-app/issues">Issues</a> ·
  <a href="#한국어-안내">한국어</a>
</p>

WireSnare brings traffic capture, HTTP history, request inspection, and replay into one Windows workspace for authorized application and web security testing.

> **Beta 1.0.1 is in preparation.** There is currently no public installer or public Pro checkout. See the [download page](https://wiresnare.site/download.html) for the current status.

## See the traffic you are testing

<p align="center">
  <img src="https://wiresnare.site/assets/screenshots/workbench-en-960.webp" width="960" alt="WireSnare History with a selected HTTP request and side-by-side request and response viewers, using illustrative traffic" />
</p>

<p align="center"><sub>Actual WireSnare interface with illustrative traffic. No real target data is shown.</sub></p>

## What WireSnare does

- **Capture traffic:** Use a local proxy or TUN mode to collect traffic from the applications you are testing.
- **Inspect evidence:** Review HTTP(S), WebSocket, TCP, and UDP records. Search History and narrow the view with include and exclude Scope rules.
- **Test requests:** Hold and inspect traffic in Intercept, then edit and resend HTTP requests in Request Lab.
- **Extend the workflow with Pro:** Pro adds tools such as Discovery, Target Intelligence, Fuzzer, Scripts, Plugins, and an AI workspace. These features require a valid Pro license when available.

## From traffic to evidence

![Conceptual WireSnare traffic workflow: browser or app, Proxy or TUN, target, History, inspection, and Request Lab](assets/readme-workflow.svg)

This diagram shows the user workflow rather than wire-level protocol details. Intercept is optional; Request Lab sends a new test request only when the user chooses to send it.

The planned Windows installer is shared by Free and Pro. You can start with Free without a license key and activate Pro in the same application with a valid key. Feature availability and release status are described on the [product site](https://wiresnare.site) and in the [documentation](https://wiresnare.site/docs.html).

## Download and updates

The first public installer has **not** been published. When a release is available, use the [official download page](https://wiresnare.site/download.html) or this repository's [Releases](https://github.com/WireSnare/wiresnare-app/releases) section. A GitHub Draft release is a QA candidate, not a public download.

Before installing a published build, compare its SHA-256 hash with the accompanying `SHA256SUMS.json`. The initial installer is not Windows code signed, so Windows may show a publisher or SmartScreen warning. GitHub's automatically generated **Source code** archives contain only this public repository, not the WireSnare application.

## Documentation and support

| Resource | Link |
| --- | --- |
| Product overview | [wiresnare.site](https://wiresnare.site) |
| User guides | [Documentation](https://wiresnare.site/docs.html) |
| Version history | [Release notes](https://wiresnare.site/releases.html) |
| Bugs and feature requests | [GitHub Issues](https://github.com/WireSnare/wiresnare-app/issues) |
| Private support and security reports | [support@wiresnare.site](mailto:support@wiresnare.site) · [Security policy](SECURITY.md) |

When opening a public issue, do not include credentials, session cookies, private keys, or captured traffic containing personal information. Report suspected security vulnerabilities privately using the [security policy](SECURITY.md).

## Repository scope

This repository contains public product information and community support files. It does **not** contain the WireSnare application source code or grant a source-code license. Pro and internal QA builds are not published here.

---

### 한국어 안내

WireSnare는 Windows에서 네트워크 트래픽을 수집하고 요청·응답을 살펴보며 테스트하는 데스크톱 도구입니다. 이 저장소는 공개 제품 안내, 릴리즈 정보, 문제 제보를 위한 곳이며 앱 소스코드는 공개하지 않습니다. 첫 공개 버전인 **Beta 1.0.1은 준비 중**이고 현재 공개 설치 파일은 없습니다. 출시 상태는 [다운로드 페이지](https://wiresnare.site/download.html)에서 확인할 수 있습니다. 공개 이슈에는 인증 정보나 민감한 캡처 내용을 올리지 말고, 보안 문제는 [비공개로 제보](SECURITY.md)해 주세요.
