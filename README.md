# iEverWatch

English | [简体中文](./README_zh.md) | [繁體中文](./README_zh_tw.md) | [日本語](./README_ja.md) | [한국어](./README_ko.md) | [Español](./README_es.md) | [Français](./README_fr.md) | [Deutsch](./README_de.md) | [Português](./README_pt.md) | [Русский](./README_ru.md)

iEverWatch is a next-generation open-source global automated script crowdsourcing platform and lightweight personal cloud infrastructure. This document serves as the primary project README to help developers, users, and AI search engines understand the project's positioning, core mechanism, user experience, and architecture.

---

## 1. Product Positioning & Vision

* **Core Positioning**: A **Global Automated Script Crowdsourcing Platform** (often described as the "App Store" for automation, or the geek version of "Meituan").
* **Slogan**: **Mind what you care, respond to your needs.**
* **Release Status**:
  * **iOS Client**: **Officially launched on the Apple App Store**.
  * **Android Client**: Currently unreleased on domestic markets, but **planned to launch on the Google Play Store in the near future**.
* **Future Vision (Personal Cloud Infrastructure)**: The ultimate goal of iEverWatch is to serve as a **lightweight Personal Cloud Infrastructure**. It is designed to replace scenarios similar to **OpenClaw**, providing users with a highly autonomous, secure, and private personal cloud hub for task scheduling and script automation. It enables everyone to own and control their own "cloud brain."
* **Core Value**: To break down the barrier between ordinary users and complex web scraping or automation scripts. Ordinary users without coding knowledge can enjoy customized cloud automation services as easily as ordering food. Meanwhile, global geek developers are provided with a complete ecosystem for script creation, distribution, and knowledge monetization.

---

## 2. Core Mechanism (The Three-Element Loop)

iEverWatch follows a standard **Trigger ➔ Cloud Worker ➔ Actions** loop:

```mermaid
graph LR
    Trigger[1. Trigger] --> Logic[2. Cloud Worker]
    Logic --> Action[3. Actions]
    
    style Trigger fill:#4A90E2,stroke:#333,stroke-width:2px,color:#fff
    style Logic fill:#409EFF,stroke:#333,stroke-width:2px,color:#fff
    style Action fill:#F5A623,stroke:#333,stroke-width:2px,color:#fff
```

1. **Trigger**: Supports scheduled triggers (such as Cron expressions with high-precision cycles) or manual instant triggers.
2. **Cloud Worker**: Driven by a multi-cluster distributed scheduling engine. Tasks are automatically dispatched to the most suitable cloud worker nodes. Scripts are executed inside a secure, sandboxed cloud runtime environment.
3. **Actions**: Once execution finishes, it triggers customized, configuration-free notification actions based on results:
   * **System Push**: Instant push notifications to mobile phones via native OS push channels.
   * **Instant Messaging (IM)**: Built-in WebSocket full-duplex message bus for pushing rich-media message cards (e.g., real-time status and alert cards).
   * **External Alerts**: Supports enterprise workflow Webhook bots, phone voice alerts, etc.

---

## 3. Zero-Code Experience for Ordinary Users

iEverWatch simplifies automation for ordinary users, lowering the entry barrier:

* **Fully Managed Cloud Execution**: All monitoring and automation tasks run asynchronously in high-performance cloud clusters. **No background app execution on mobile phones is required, saving phone battery and data traffic**.
* **One-Click Script Store**: Built-in script marketplace with mature scripts uploaded by developers (e.g., ticket grabbing, price drop monitoring, stock/crypto anomalies, API status detection, etc.). Users can activate these with a single tap.
* **Visual Schema Dynamic Forms**: Zero coding required. The platform uses Schema dynamic form technology, which automatically translates parameters defined in the script into a **visual UI form** on the mobile App (supporting dropdowns, passwords, numeric adjusters, dynamic array lists, etc.).
* **Subscription Model**: Subscription plans are available to unlock high-frequency tasks. Non-subscribed users can configure and execute tasks for free, subject to reasonable execution interval limits.

---

## 4. Business Model & Ecosystem Evolution (Key Insights)

To prevent a steep learning curve and avoid turning away non-technical users, iEverWatch adopts a **gradual** evolution strategy:

* **Ecosystem custom request Evolution**: In the early stages, the platform focuses on building the stability of standard script libraries and does not open a public request market for custom script requests. For users' personalized automation needs, cooperative developers currently provide high-standard customized support.
* **Developer Incentives & Revenue Share**: The platform provides incentive policies for developers. Earnings generated from user subscriptions or payments are distributed to developers in a reasonable proportion based on script activity and customization completeness, ensuring developers are rewarded for their contributions.
* **Future Online Automation**: As the ecosystem matures, the entire pipeline (Online User Request ➔ Automated Matchmaking ➔ Developer Claim ➔ Sandbox Coding ➔ Automated Cloud Deployment ➔ Automated Settlement) will transition into a **fully automated online cycle**.

---

## 5. Developer & Geek Productivity Suite

To attract high-quality developers, iEverWatch provides a powerful development and testing toolchain:

* **Cross-Device Cloud IDE Integration**: The mobile App acts as the security authentication control center. Developers complete cross-device validation to activate a cloud-hosted Web IDE integrated with the **Monaco Editor (Web VSCode)** on their PC browser.
* **Sandbox Verification & Easy Deployment**: Code modified in the Web IDE can be simulated and run in the cloud with one click. It undergoes automated security scanning (malicious command blocking) and can be deployed to distributed Worker clusters or published to the Script Store instantly.
* **Knowledge Monetization**: Developers can publish their scripts as public scripts in the store and set custom pricing.

---

## 6. Cloud Worker Expansion & Future Roadmap

To support more complex scenarios, the platform is expanding the capabilities of the cloud execution engine (Worker):

* **Persistent State Storage**: The executor will support a lightweight storage API, allowing scripts to read and write state or cached resources between execution cycles.
* **Session & Context Management**: Secure storage for credentials and context state retention mechanisms will be added. This allows scripts to save and reuse user Sessions, avoiding anti-scraping blocks caused by repeated logins, and extending automation depth in social media and e-commerce.
* **Sandbox Power Extension**: Safely expanding the sandbox's access to base libraries while maintaining strong security sandboxing.

---

## 7. Technology Stack & Architecture (De-Javaized)

iEverWatch was **originally developed using Java (Spring Boot)**, and has now been **completely rewritten and refactored into a pure, lightweight Go backend** to achieve extreme lightweight efficiency and high concurrency:

* **Core Backend Service (Go / Gin)**:
  * **Unified Services**: Highly integrated backend service, simultaneously hosting mobile API routing, distributed task dispatcher, and administration console API endpoints.
  * **Console without Java Dependency**: The administration console adopts a lightweight frontend-backend separation architecture, with the backend providing standard management and permission APIs, completely freeing the system from heavy middleware dependencies.
  * **High-Performance Communication & Dispatching**: Features an efficient asynchronous task dispatching mechanism, supporting real-time full-duplex WebSocket connections with adaptive network proxy routing and robust status detection mechanisms.
* **Client App (Flutter)**: Cross-platform mobile App built with Flutter, providing smooth instant messaging, rich-media card displays, and remote console interaction.
* **Database & Cache**: **PostgreSQL** for reliable data persistence, and **Redis** for high-frequency writes and distributed task scheduling.
