<p align="center">
  <a href="https://difflab.ai">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/demo-difflabai/.github/main/assets/difflab-logo-dark.svg">
      <img src="https://raw.githubusercontent.com/demo-difflabai/.github/main/assets/difflab-logo-light.svg" alt="Differential AI Lab" height="64">
    </picture>
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://difflab.ai/products/redlab">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/demo-difflabai/.github/main/assets/redlab-wordmark-dark.png">
      <img src="https://raw.githubusercontent.com/demo-difflabai/.github/main/assets/redlab-wordmark-light.png" alt="Red Lab" height="64">
    </picture>
  </a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/demo-difflabai/.github/main/assets/redlab-mark.png" alt="The Red Lab dog sniffing out a bug in some code" width="220">
</p>

# Differential AI Lab demo org

Welcome to a company that doesn't exist. This organization is where [Differential AI Lab](https://difflab.ai) demos its products and services, starting with [Red Lab](https://difflab.ai/products/redlab), our platform for finding vulnerabilities in your apps and systems before attackers do.

The repositories here belong to Exemplus Specialty Pharmacy, an example company, and AcmePay, an example payments vendor. Each one is a small app that runs, and its dependencies are pinned to known-vulnerable releases on purpose. Please don't deploy any of it.

## Explore the demo repositories and their vulnerabilities

One shared library, `auth-kit`, carries two vulnerable packages into three apps. Around it sit services in Rust, Python, Go and Java, plus a payments connector that pulls in Log4Shell through a vendor's SDK.

| Repository | What it is | Vulnerable dependency | Advisory |
|---|---|---|---|
| [auth-kit](https://github.com/demo-difflabai/auth-kit) | Shared auth and HTTP client for the Node apps (TypeScript) | jsonwebtoken 8.5.1, axios 1.7.2 | [CVE-2022-23540](https://advisories.gitlab.com/npm/jsonwebtoken/CVE-2022-23540/), [CVE-2024-39338](https://advisories.gitlab.com/npm/axios/CVE-2024-39338/) |
| [customer-portal](https://github.com/demo-difflabai/customer-portal) | Customer web app (Next.js) | next 14.1.0, plus everything in auth-kit | [CVE-2025-29927](https://advisories.gitlab.com/npm/next/CVE-2025-29927/) |
| [billing-api](https://github.com/demo-difflabai/billing-api) | Payments and invoicing API (Express) | lodash 4.17.20 and one planted SQL injection, plus everything in auth-kit | [CVE-2021-23337](https://advisories.gitlab.com/npm/lodash/CVE-2021-23337/) |
| [admin-console](https://github.com/demo-difflabai/admin-console) | Internal staff console (Vite and React) | lodash 4.17.20 at build time only, plus everything in auth-kit | [CVE-2021-23337](https://advisories.gitlab.com/npm/lodash/CVE-2021-23337/) |
| [edge-gateway](https://github.com/demo-difflabai/edge-gateway) | Gateway in front of the public apps (Rust) | idna 0.5.0, pulled in by url 2.5.0 | [CVE-2024-12224](https://rustsec.org/advisories/RUSTSEC-2024-0421) |
| [doc-render](https://github.com/demo-difflabai/doc-render) | Invoice attachment worker (Python) | pillow 10.0.0 | [CVE-2023-50447](https://advisories.gitlab.com/pypi/pillow/CVE-2023-50447/) |
| [fleet-agent](https://github.com/demo-difflabai/fleet-agent) | Agent on every build runner (Go) | golang.org/x/net 0.22.0, golang.org/x/crypto 0.30.0 | [CVE-2023-45288](https://pkg.go.dev/vuln/GO-2024-2687), [CVE-2024-45337](https://pkg.go.dev/vuln/GO-2024-3321) |
| [ledger-connector](https://github.com/demo-difflabai/ledger-connector) | Bridge to AcmePay's ledger (Java) | log4j-core 2.14.1, pulled in by AcmePay's SDK | [CVE-2021-44228](https://advisories.gitlab.com/maven/org.apache.logging.log4j/log4j-core/CVE-2021-44228/) |
| [platform-images](https://github.com/demo-difflabai/platform-images) | Base container images for the apps | Node 18, past end of life | |

A few things to look for:

- **One fix, three repos.** Upgrading jsonwebtoken and axios in auth-kit clears findings in customer-portal, billing-api and admin-console. The jsonwebtoken fix is a major version bump, so check what it breaks.
- **Same package, different risk.** lodash ships to production in billing-api and sits in a build script in admin-console.
- **Fix the parent.** idna can't be bumped on its own. Moving url to 2.5.4 is what clears it.
- **The vendor in your supply chain.** Log4Shell reaches ledger-connector inside AcmePay's SDK, so the fix is a request to the vendor.

Want to see what Red Lab finds in your own repositories? [Join the Red Lab wait list](https://difflab.ai/products/redlab).
