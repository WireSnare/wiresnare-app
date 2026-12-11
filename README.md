<p align="center">
  <img src="assets/readme-banner.svg" width="960" alt="WireSnare — see what your applications send. Capture traffic, inspect evidence, and test requests on Windows." />
</p>

<p align="center">
  <strong>English</strong> · <a href="README.ko.md">한국어</a>
</p>

<p align="center">
  <a href="https://wiresnare.site">Website</a> ·
  <a href="https://wiresnare.site/docs.html">Documentation</a> ·
  <a href="https://wiresnare.site/download.html">Download</a> ·
  <a href="https://wiresnare.site/releases.html">Release notes</a> ·
  <a href="https://github.com/WireSnare/wiresnare-app/issues">Issues</a>
</p>

WireSnare gives authorized testers one place to follow the path from live traffic to a reproducible request: capture through Proxy or TUN, inspect request and response evidence, and send an edited request when needed.

## See the traffic you are testing

<p align="center">
  <a href="assets/overview-en.png"><img src="assets/overview-en.png" width="720" alt="WireSnare History with a selected API search request and its response" /></a>
</p>

<p align="center"><sub>Actual WireSnare interface with illustrative traffic. Click to view at full size; no real target data is shown.</sub></p>

## What WireSnare does

- **Capture traffic:** Use a local proxy or TUN mode to collect traffic from the applications you are testing.
- **Inspect evidence:** Review HTTP(S), WebSocket, TCP, and UDP records. Search History and narrow the view with include and exclude Scope rules.
- **Test requests:** Hold and inspect traffic in Intercept, then edit and resend HTTP requests in Request Lab.

## Screens from the workspace

| Request Lab | Intercept |
| --- | --- |
| <a href="assets/request-lab-en.png"><img src="assets/request-lab-en.png" width="320" alt="Request Lab editing a request beside its response" /></a> | <a href="assets/intercept-en.png"><img src="assets/intercept-en.png" width="320" alt="Intercept holding three requests with the selected request visible" /></a> |
| **Target Intelligence** | **Theme settings** |
| <a href="assets/target-en.png"><img src="assets/target-en.png" width="320" alt="Target Intelligence showing host relationships at depth three" /></a> | <a href="assets/settings-en.png"><img src="assets/settings-en.png" width="320" alt="Settings with a selected Custom theme" /></a> |

<sub>These images show current application UI with illustrative traffic and settings. They do not show a live capture or measure performance.</sub>

## From traffic to evidence

![Conceptual WireSnare traffic workflow: browser or app, Proxy or TUN, target, History, inspection, and Request Lab](assets/readme-workflow.svg)

This diagram shows the user workflow rather than wire-level protocol details. Intercept is optional; Request Lab sends a new test request only when the user chooses to send it.

## Explore WireSnare

| Resource | Link |
| --- | --- |
| Product and features | [wiresnare.site](https://wiresnare.site) |
| User guides | [Documentation](https://wiresnare.site/docs.html) |
| Availability and installation | [Download](https://wiresnare.site/download.html) |
| Version history | [Release notes](https://wiresnare.site/releases.html) |
| Editions and pricing | [Plans](https://wiresnare.site/pricing.html) |

## Feedback and security

Report bugs or suggest features in [GitHub Issues](https://github.com/WireSnare/wiresnare-app/issues). For private support or suspected vulnerabilities, use [support@wiresnare.site](mailto:support@wiresnare.site) and read the [security policy](SECURITY.md). Do not post credentials, session cookies, private keys, or sensitive captured traffic in public issues.

## Repository scope

This repository contains public product information and community support files. The application source code is maintained privately. GitHub's automatically generated **Source code** archives contain this repository, not the WireSnare application, and do not grant a license to its source code.
