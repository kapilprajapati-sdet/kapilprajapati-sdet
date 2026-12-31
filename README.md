<div align="center">

<img src="./assets/hero.svg" alt="Kapil Prajapati, SDET and QA automation engineer. A drone scans a 3D terrain and each checked point gets a green tick." width="100%" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/kapilprajapati-sdet)
[![Write in Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](https://mail.google.com/mail/?view=cm&fs=1&to=kapilprajapati0403@gmail.com&su=Hello%20Kapil)
[![Write in Outlook](https://img.shields.io/badge/Outlook-0078D4?style=for-the-badge)](https://outlook.live.com/mail/0/deeplink/compose?to=kapilprajapati0403@gmail.com&subject=Hello%20Kapil)
[![Write in your mail app](https://img.shields.io/badge/Mail_app-475569?style=for-the-badge)](mailto:kapilprajapati0403@gmail.com?subject=Hello%20Kapil)

[My work](#-what-i-automate-and-test) · [How I test](#-how-i-test) · [Public sample](#-a-sample-you-can-open) · [Skills](#%EF%B8%8F-skills) · [Contact](#-contact)

</div>

I'm a **Jr. SDET at GeoWGS84 Corp** in Madhya Pradesh, India. I automate web applications and a Chrome extension, and I test GIS software on Windows and Linux.

> [!NOTE]
> **Open to SDET, QA Automation and GIS QA roles.** See [how to reach me](#-contact).

## 🏢 What I automate and test

<img src="./assets/work-map.svg" alt="Automated: GeoWGS84.AI, UAVSphere, Datastore and the MrSID Viewer Chrome extension. Tested: GeoExpress, Express Server and GeoViewer." width="100%" />

> [!IMPORTANT]
> **My most advanced automation is private.** It belongs to my company, so I can't share its code, screens or results. The animations below show how I work, using made-up examples. I'm happy to talk through my approach in an interview.

## 🔬 How I test

<div align="center">

<img src="./assets/card-browser.svg" alt="Web apps and extensions: a test fills in a form, submits it and ticks off each step" width="49%" />
<img src="./assets/card-parallel.svg" alt="Parallel runs: 12 tests run one by one, then in 4 shards that finish in a quarter of the time" width="49%" />
<img src="./assets/card-baseline.svg" alt="Baseline comparison: a new raster is compared with the approved one and a changed area is found" width="49%" />
<img src="./assets/card-coordinates.svg" alt="Coordinates and projections: a globe unrolls into a flat map while the same point stays marked" width="49%" />
<img src="./assets/card-api.svg" alt="APIs and data: the status, structure and values of a response are checked" width="49%" />
<img src="./assets/card-evidence.svg" alt="Proof for every failure: a log, screenshot, video and trace are collected and emailed" width="49%" />

</div>

## 🔓 A sample you can open

I built [**SauceDemo Automation Suite**](https://github.com/kapilprajapati-sdet/saucedemo-playwright-automation) on a public practice shop, so you can read my code and run it yourself.

| Tests | Spec files | Parallel shards | Defects found |
| :-: | :-: | :-: | :-: |
| **118** | **15** | **4** | **7** |

<div align="center">
<img src="./assets/test-suite.gif" alt="Terminal animation listing the 11 smoke tests, then all 118 tests in 15 spec files" width="90%" />
</div>

- 🎯 **Run only what you need** by priority, area or test ID
- 👀 **Live step bar** shows the current step and frames each element in the browser
- 🟡 **"Passed with warning"** keeps known defects visible without hiding new failures
- 📧 **Two emails** per reported run: a short daily summary and a detailed report

<img src="./assets/pipeline.svg" alt="Pipeline: start a run, check that all 118 tests are found, run 4 shards in parallel, merge into one report, send a daily email and a detailed email" width="100%" />

<details>
<summary><b>🐞 The 7 defects I found</b></summary>
<br/>

| ID | What goes wrong | Why it matters |
| --- | --- | --- |
| **KD-02** | An order can be completed with an **empty cart** | Invalid orders |
| **KD-06** | After logout, the next user **sees the previous user's cart** | Privacy |
| **KD-07** | An order can be completed **without customer information** | Nowhere to deliver |
| **KD-04** | Checkout accepts names made **only of spaces** | Bad data |
| **KD-05** | An "ITEM NOT FOUND" product can be added, then the overview is **blank** | Checkout is blocked |
| **KD-01** | Item total shows `$57.980000000000004` | Rounding error |
| **KD-03** | Reset empties the cart, but products still show "Remove" | Confusing screen |

</details>

<details>
<summary><b>Framework architecture</b></summary>
<br/>

Each layer has one job, so a change on the site is usually fixed in one file.

```mermaid
flowchart TB
  T["tests<br/>what is tested"] --> P["pages<br/>how it is done"]
  T --> D["fixtures<br/>session, users, products"]
  P --> L["locators<br/>where elements are"]
  P --> U["utils<br/>logs, step bar, warnings"]
  U --> R["reporter<br/>emails and CI summaries"]
```

</details>

<details>
<summary><b>Code sample: a test that proves a real defect</b></summary>
<br/>

```js
test("SD-TC-014-02 | Checkout is not possible with an empty cart @p1 @checkout", async ({ cartPage, checkoutPage }) => {
  let completed = false;

  await test.step("Step 1: Try to order with an empty cart", async () => {
    await cartPage.open();
    await cartPage.assertItems([]);
    if (await cartPage.locators.checkoutBtn.isEnabled()) {
      await cartPage.checkout();
      await checkoutPage.submitInfo();
      await checkoutPage.finish();
      await checkoutPage.assertComplete();
      completed = true;
    }
  });

  await test.step("Step 2: Verify the order was refused", async () => {
    await reportKnownDefect("KD-02", "An order with no products can be completed", completed);
  });
});
```

</details>

<details>
<summary><b>🧱 More public projects</b></summary>
<br/>

**[Demoblaze Automation Suite](https://github.com/kapilprajapati-sdet/Playwright-automation-suite):** 12 end-to-end tests on Chromium, Firefox and WebKit, run on every push and pull request.

| Project | What it is | Built with |
| --- | --- | --- |
| [FreelanceSphere](https://github.com/kapilprajapati-sdet/FreelanceSphere) | C-DAC project. Post projects, bid on them and hire freelancers. I also checked 15+ REST endpoints in Postman. | Java, Spring Boot, Hibernate, React, MySQL |
| [BlockDrive](https://github.com/kapilprajapati-sdet/Block-Drive) | Car rental web app with maps, tested across Chrome, Firefox and Edge | Next.js, React, Firebase, Mapbox |
| [KnowledgeSeek](https://github.com/kapilprajapati-sdet/knowledgeseek) | Notes, books and exam papers for SVVV students | Next.js, React |

</details>

## 🛠️ Skills

<img src="./assets/tools.svg" alt="Moving list of tools. The table below has the same information as text." width="100%" />

<details>
<summary><b>Full list</b></summary>
<br/>

| Area | Tools and skills |
| --- | --- |
| **Automation** | Playwright, Selenium WebDriver, Page Object Model, data-driven testing |
| **API and data** | Postman, REST APIs, SQL, MySQL, SQL Server |
| **CI/CD and reports** | GitHub Actions, sharding, HTML, JUnit and Allure reports |
| **Languages** | JavaScript, Java, SQL |
| **GIS** | QGIS, AutoCAD Map 3D, Civil 3D, MrSID, GeoJSON, Shapefile |
| **Testing types** | Functional, regression, smoke, integration, end-to-end, cross-browser, UAT |
| **Tools and process** | JIRA, Git, Linux command line, Agile Scrum |
| **Also used** | React, Next.js, Spring Boot, Node.js, Docker, Claude |

</details>

## 💼 Experience

| Role | Company | Period |
| --- | --- | --- |
| **Jr. SDET** | GeoWGS84 Corp | Dec 2025 – Present |
| **QA Engineer Intern** | ACORE IT HUB Pvt. Ltd. | Nov 2025 – Dec 2025 |
| **Frontend & QA Intern** | Allsoft Solutions | Feb 2023 – Apr 2023 |

## 🎓 Education and certifications

- **PG-Diploma in Advanced Computing (PG-DAC)**, C-DAC Pune, 2024 – 2025
- **B.Tech, Computer Science and Engineering**, SVVV Indore, 2019 – 2023, CGPA 7.77 / 10

<details>
<summary><b>Certifications</b></summary>
<br/>

- [Claude Code in Action](https://verify.skilljar.com/c/3mvemwgca52c), Anthropic
- [AI Fluency for Students](https://verify.skilljar.com/c/nst2xmxm7spe), Anthropic
- [AI Capabilities and Limitations](https://verify.skilljar.com/c/5ovud8a3mb9c), Anthropic
- [Claude 101](https://verify.skilljar.com/c/3ef98n22fgkb), Anthropic
- [Introduction to Claude Cowork](https://verify.skilljar.com/c/xzg4r4tj42ho), Anthropic
- [Enterprise Design Thinking](https://www.credly.com/badges/65de9e9d-2904-4025-a05c-0029e9618148), IBM
- Career Edge, TCS iON
- Web Development, EDUCBA

</details>

## 📊 GitHub activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kapilprajapati-sdet/kapilprajapati-sdet/output/github-contribution-grid-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/kapilprajapati-sdet/kapilprajapati-sdet/output/github-contribution-grid-snake.svg" alt="Animated snake moving across Kapil's GitHub contribution graph" width="100%" />
</picture>

</div>

## 📬 Contact

<div align="center">

**Hiring for SDET, QA Automation or GIS QA? I'd like to hear from you.**

Write to `kapilprajapati0403@gmail.com`, or pick where to open a new email:

[![Write in Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](https://mail.google.com/mail/?view=cm&fs=1&to=kapilprajapati0403@gmail.com&su=Hello%20Kapil)
[![Write in Outlook](https://img.shields.io/badge/Outlook-0078D4?style=for-the-badge)](https://outlook.live.com/mail/0/deeplink/compose?to=kapilprajapati0403@gmail.com&subject=Hello%20Kapil)
[![Write in your mail app](https://img.shields.io/badge/Mail_app-475569?style=for-the-badge)](mailto:kapilprajapati0403@gmail.com?subject=Hello%20Kapil)
[![Connect on LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/kapilprajapati-sdet)

</div>

<img src="./assets/footer.svg" alt="" width="100%" />

<img src="./assets/footer.svg" alt="If it can break, I want to break it first." width="100%" />
