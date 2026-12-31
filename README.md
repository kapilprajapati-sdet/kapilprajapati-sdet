<div align="center">

<img src="./assets/hero.svg" alt="Kapil Prajapati, SDET and QA automation engineer. Animated map being scanned and checked." width="100%" />

**I build Playwright test suites and test GIS software across web, desktop and server.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/kapilprajapati-sdet)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kapilprajapati0403@gmail.com)
[![SauceDemo suite](https://img.shields.io/badge/See_my_best_project-2EAD33?style=for-the-badge&logo=github&logoColor=white)](https://github.com/kapilprajapati-sdet/saucedemo-playwright-automation)

[About](#-about-me) · [What I can do](#-what-i-can-do) · [Projects](#-featured-projects) · [Defects](#-defects-i-found) · [Work](#-experience) · [Skills](#%EF%B8%8F-skills) · [Contact](#-contact)

</div>

## 👋 About me

I'm a **Jr. SDET at GeoWGS84 Corp**, based in Madhya Pradesh, India. I test the LizardTech GIS products and automate the company's web applications.

- 🎭 **Automation:** Playwright with JavaScript, page objects, parallel runs in GitHub Actions
- 🗺️ **Domain:** raster imagery, MrSID, GeoJSON, Shapefile, OGC services (WMS, WMTS)
- 🧑‍💻 **Background:** Computer Science and full stack development, so I understand the code I test
- 🌱 **Learning now:** performance testing with JMeter, and deeper GIS knowledge

> [!NOTE]
> **Open to SDET, QA Automation and GIS QA roles.** The quickest way to reach me is [email](mailto:kapilprajapati0403@gmail.com).

## ⚡ What I can do

| Skill | Where I have used it |
| --- | --- |
| 🎭 **Build a test framework from zero** | SauceDemo suite: page objects, locators, fixtures and test data in separate layers |
| 🚀 **Make a suite run in parallel** | GitHub Actions pipeline that plans up to 4 shards and merges the results |
| 📧 **Report to different readers** | A short daily summary for a manager, and a detailed report with logs, screenshots and videos for testers |
| 🐞 **Find and prove defects** | 7 defects in SauceDemo, each with its own repeatable test |
| 🧩 **Test browser extensions** | MrSID Viewer Chrome extension |
| 🗺️ **Test GIS software** | Raster compression, imagery server, coordinate systems and map projections |
| 🖥️ **Test from the command line** | GeoExpress regression tests on Linux, compared with approved baselines |
| 🔌 **Test APIs and data** | REST endpoints in Postman, data checks in SQL |
| 🤖 **Work with AI tools** | Claude for framework design and test automation |

## 🚀 Featured projects

### 🛒 [SauceDemo Automation Suite](https://github.com/kapilprajapati-sdet/saucedemo-playwright-automation)

End-to-end tests for an online shop, from login to the PDF receipt.

| Tests | Spec files | Parallel shards | Defects found |
| :-: | :-: | :-: | :-: |
| **118** | **15** | **4** | **7** |

<div align="center">
<img src="./assets/test-suite.gif" alt="Terminal animation listing the 11 smoke tests, then all 118 tests in 15 spec files" width="90%" />
<br/><sub>Test names and counts come from the suite's own <code>--list</code> output.</sub>
</div>

**Features**

- 🎯 **Run only what you need** by priority, area or test ID: `@smoke`, `@p0`, `@checkout`, `SD-TC-007-02`
- 👀 **Live step bar** in the browser shows the test ID, the current step and a coloured frame around each element
- 🟡 **"Passed with warning" status** keeps known defects visible without hiding new failures
- 📹 **Evidence when a test fails:** logs, screenshot, video and Playwright trace
- 📱 **Four screen sizes**, down to a 390 × 844 phone
- 📧 **Two automatic emails** after each reported run: a daily summary and a detailed report

**How the pipeline works**

<img src="./assets/pipeline.svg" alt="Pipeline: start a run, check that all 118 tests are found, run 4 shards in parallel, merge into one report, send a daily email and a detailed email" width="100%" />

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

`Playwright` `JavaScript` `GitHub Actions` `Page Object Model` `Nodemailer`

### 🏬 [Demoblaze Automation Suite](https://github.com/kapilprajapati-sdet/Playwright-automation-suite)

12 end-to-end tests for login, product, cart and order flows. They run on **Chromium, Firefox and WebKit** on every push and pull request, and save a trace, screenshot and video when a test fails.

`Playwright` `JavaScript` `GitHub Actions` `Page Object Model`

### 🏢 Automation at GeoWGS84 Corp

This code is private, so here is what I work on instead of a link.

| Project | What I do |
| --- | --- |
| **MrSID Viewer extension** | Playwright tests for a Chrome extension, run in parallel shards on GitHub Actions, with email reports that include logs, screenshots and videos |
| **GeoWGS84.AI** | Test automation for the web platform |
| **UAVSphere** | Test automation for the web application |
| **Datastore** | Test automation for the web application |

### 🧱 Development projects

Building apps helps me understand where they break.

| Project | What it is | Built with |
| --- | --- | --- |
| [FreelanceSphere](https://github.com/kapilprajapati-sdet/FreelanceSphere) | C-DAC project. Post projects, bid on them and hire freelancers. I also checked 15+ REST endpoints in Postman. | Java, Spring Boot, Hibernate, React, MySQL |
| [BlockDrive](https://github.com/kapilprajapati-sdet/Block-Drive) | Car rental web app with maps, tested across Chrome, Firefox and Edge | Next.js, React, Firebase, Mapbox |
| [KnowledgeSeek](https://github.com/kapilprajapati-sdet/knowledgeseek) | Notes, books and exam papers for SVVV students | Next.js, React |

## 🐞 Defects I found

All seven were found on SauceDemo with the normal test user, and each one is checked again in every full run.

| ID | What goes wrong | Why it matters |
| --- | --- | --- |
| **KD-02** | An order can be completed with an **empty cart** | Invalid orders |
| **KD-06** | After logout, the next user **sees the previous user's cart** | Privacy |
| **KD-07** | An order can be completed **without customer information** | Nowhere to deliver |
| **KD-04** | Checkout accepts names made **only of spaces** | Bad data |
| **KD-05** | An "ITEM NOT FOUND" product can be added, then the overview is **blank** | Checkout is blocked |
| **KD-01** | Item total shows `$57.980000000000004` | Rounding error |
| **KD-03** | Reset empties the cart, but products still show "Remove" | Confusing screen |

## 💼 Experience

| Role | Company | Period |
| --- | --- | --- |
| **Jr. SDET** | GeoWGS84 Corp | Dec 2025 – Present |
| **QA Engineer Intern** | ACORE IT HUB Pvt. Ltd. | Nov 2025 – Dec 2025 |
| **Frontend & QA Intern** | Allsoft Solutions | Feb 2023 – Apr 2023 |

**What I test at GeoWGS84 Corp**

| Product | Type | Platform |
| --- | --- | --- |
| GeoExpress | Raster and LiDAR compression | Windows, Linux |
| Express Server | Imagery server (WMS, WMTS) | Windows, Linux |
| GeoViewer | Desktop application | Windows |
| GeoWGS84.AI, UAVSphere, Datastore | Web applications, automated | Web |
| MrSID Viewer | Chrome extension, automated | Browser |

## 🛠️ Skills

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

<img src="https://github-readme-stats-sigma-five.vercel.app/api?username=kapilprajapati-sdet&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub stats" height="165" />
<img src="https://streak-stats.demolab.com?user=kapilprajapati-sdet&theme=tokyonight&hide_border=true" alt="GitHub contribution streak" height="165" />

</div>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kapilprajapati-sdet/kapilprajapati-sdet/output/github-contribution-grid-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/kapilprajapati-sdet/kapilprajapati-sdet/output/github-contribution-grid-snake.svg" alt="Animated snake moving across Kapil's GitHub contribution graph" width="100%" />
</picture>

</div>

## 📬 Contact

<div align="center">

**Hiring for SDET, QA Automation or GIS QA? I'd like to hear from you.**

[![Email me](https://img.shields.io/badge/Email_me-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kapilprajapati0403@gmail.com)
[![Connect on LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/kapilprajapati-sdet)

</div>
