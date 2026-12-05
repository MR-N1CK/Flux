<p align="center"><img src="docs/cover.svg" alt="FLUX reverse proxy and session security research cover" width="100%"></p>

**Media guide:** No real interface recording is published yet. The cover is an editorial project graphic; the architecture diagram below explains the proposed workflow. A future demo should show an authorized local test application, a proxied request, the observed cookie/header finding, and the resulting report.

# ⚡ FLUX — HTTP/HTTPS Reverse Proxy & Web Session Security Analyzer

[![Language](https://img.shields.io/badge/Language-Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://go.dev)
[![Domain](https://img.shields.io/badge/Focus-Web%20%26%20Session%20Security-ef4444?style=for-the-badge)](https://owasp.org/www-project-top-ten/)
[![Protocols](https://img.shields.io/badge/Protocols-HTTP%2FHTTPS%20%7C%20WebSockets%20%7C%20SSE-4285F4?style=for-the-badge)](#architecture)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

> [!NOTE]
> **Repository Scope:** This repository hosts the **architecture, security testing methodology, and documentation showcase** for **FLUX**. Source code is maintained privately to support responsible security research and authorized testing workflows.

**FLUX** is a custom Go-based HTTP/HTTPS intercepting reverse proxy and browser session security analyzer built to evaluate **OWASP Top 10 authentication flows, session management controls, cookie security flags, and Adversary-in-the-Middle (AiTM) resilience** in authorized penetration testing engagements.

---

## ⚡ Core Capabilities

- **Intercepting Reverse Proxy Engine:** High-concurrency HTTP/HTTPS proxying with real-time request/response inspection, header auditing, and rule-based body transformation.
- **Session & Cookie Security Auditing:** Evaluates `HttpOnly`, `Secure`, `SameSite`, CSRF token binding, and SSO/MFA token handling under proxied browser sessions.
- **Headless Browser DOM Telemetry (CDP):** Connects via Chrome DevTools Protocol (CDP) to inspect client-side DOM state mutations, script execution behavior, and post-authentication redirects during Web App assessments.
- **Live SSE Inspection Console:** Streams real-time HTTP transactions, header anomalies, and session telemetry over Server-Sent Events (SSE) to an operator review console.
- **Dynamic Response Rewrite Rules:** Supports controlled header/body rule testing (CSP, CORS, HSTS, and security header validation) during authorized AppSec assessments.

---

## 🏗️ Architecture

```mermaid
flowchart TD
    subgraph Client["Authorized Test Browser"]
        B["Browser Session"]
    end

    subgraph FluxCore["FLUX Reverse Proxy Core (:8000)"]
        RP["HTTP/HTTPS Reverse Proxy"]
        MOD["Header & Body Rule Engine"]
        AUD["Session & Cookie Flag Auditor"]
    end

    subgraph Telemetry["Browser & Stream Telemetry"]
        CDP["Headless Chromium (CDP Inspector)"]
        SSE["Live SSE Event Stream"]
    end

    subgraph Target["Authorized Target Application"]
        APP["Web App / API / Identity Provider"]
    end

    B <-->|"Proxied HTTP/HTTPS"| RP
    RP <-->|"Upstream Requests"| APP
    RP --> MOD
    RP --> AUD
    AUD -->|"Security Telemetry"| SSE
    CDP <-->|"DOM & Redirect Checks"| SSE
```

---

## 🔍 VAPT & AppSec Assessment Focus

| Security Area | What FLUX Helps Validate | Remediation Focus |
| :--- | :--- | :--- |
| **Session Management** | Cookie flags (`HttpOnly`, `Secure`, `SameSite`), token scope, session fixation | Enforce strict cookie attributes and short-lived, origin-bound tokens |
| **Authentication & MFA Resilience** | Legacy OTP/cookie-based flows vs phishing-resistant FIDO2/WebAuthn | Adopt FIDO2/WebAuthn & strict origin binding |
| **HTTP Security Headers** | Missing/misconfigured `CSP`, `HSTS`, `X-Frame-Options`, permissive `CORS` | Harden response headers and enforce strict allowlists |
| **Request / Response Tampering** | Client-side validation bypasses, hidden parameter trust, redirect flaws | Enforce server-side authorization & input validation |

---

## 💻 CLI Interface Overview

```text
Usage of flux:
  -port int
        Port for FLUX Reverse Proxy and inspection console (default 8000)
  -target string
        Authorized upstream target URL (default "https://target-app.internal")
  -mirror-port int
        Port for CDP DOM telemetry inspector (default 9000)
  -tls-inspect
        Enable strict cookie flag & security header auditing
```

---

## ⚖️ Legal & Authorized Use Notice

**FLUX** is engineered strictly for **authorized Web Application Penetration Testing (WAPT), AppSec research, and controlled lab validation**. Always obtain explicit written authorization before intercepting or testing any application traffic.

**Author:** Prince Gaur ([LinkedIn](https://www.linkedin.com/in/mr-n1ck/) · [GitHub](https://github.com/Mr-N1ck))
