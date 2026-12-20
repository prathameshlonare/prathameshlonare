<div align="center">

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
    <img src="./assets/hero-dark.svg" alt="Prathamesh Lonare - Cloud and DevOps Engineer" width="100%">
  </picture>

  <br><br>

  <a href="https://prathameshlonare.me/"><img src="https://img.shields.io/badge/Portfolio-prathameshlonare.me-FF9900?style=flat-square&labelColor=161B22" alt="Portfolio"></a>&nbsp;
  <a href="https://drive.google.com/file/d/1bwj41m9DzgKIYDoDX3lLXMpvirutykSz/view?usp=drive_link"><img src="https://img.shields.io/badge/Resume-PDF-30363D?style=flat-square&labelColor=161B22" alt="Resume"></a>&nbsp;
  <a href="https://www.linkedin.com/in/prathamesh-lonare21/"><img src="https://img.shields.io/badge/LinkedIn-profile-30363D?style=flat-square&labelColor=161B22" alt="LinkedIn"></a>&nbsp;
  <a href="mailto:prathameshlonare9@gmail.com"><img src="https://img.shields.io/badge/Email-gmail-30363D?style=flat-square&labelColor=161B22" alt="Email"></a>

  <br><br>

  <sub><a href="#featured-projects">Projects</a> &nbsp;·&nbsp; <a href="#failures-i-fixed">Failures I Fixed</a> &nbsp;·&nbsp; <a href="#tech-stack">Stack</a> &nbsp;·&nbsp; <a href="#side-projects">Side Projects</a> &nbsp;·&nbsp; <a href="#recent-events">Activity</a></sub>

</div>

<br>

I am a Computer Science graduate (`B.Tech CSE, 2022 - 2026`) building AWS infrastructure from code. My focus is keeping servers off the public internet, catching bugs and security issues in automated checks before code ships, and deleting test setups so they cost `$0` when idle.

---

## Featured Projects

### 1. [aws-three-tier-iac-stack](https://github.com/prathameshlonare/aws-three-tier-iac-stack)
Seven Terraform modules spin up a load balancer, private app servers, a MySQL 8.0 database, file storage, alerts, and separate dev/prod configs with zero manual console clicks. Servers stay off the public internet with no open SSH port (managed via AWS), passwords generate automatically, and an S3 lock prevents conflicting deploys while a switch keeps idle dev costs at `$0.00/mo`.

Deployed and verified 50 live AWS resources (health check passed, database visit count rose `1 -> 5`, S3 marker written, 3/3 alarms healthy), then deleted all 50 cleanly. When a dropped connection left a state lock stuck mid-upload, I recovered it without rebuilding anything ([RCA.md](https://github.com/prathameshlonare/aws-three-tier-iac-stack/blob/main/RCA.md)).

**Links:** [Source Code](https://github.com/prathameshlonare/aws-three-tier-iac-stack) · [Interactive Sandbox & Screenshots](https://prathameshlonare.github.io/aws-three-tier-iac-stack/) · [RCA.md](https://github.com/prathameshlonare/aws-three-tier-iac-stack/blob/main/RCA.md)<br>
**Stack:** `Terraform` `AWS VPC` `ALB` `EC2 ASG` `RDS MySQL` `S3` `SSM` `CloudWatch` `TFLint`

<details open>
<summary><b>Architecture diagram</b></summary>

```mermaid
flowchart LR
    Users["Users"] -->|Web Traffic| ALB["Public Load Balancer"]
    ALB --> App["Private App Servers (Auto Scaling)"]
    App --> DB[("Private MySQL Database")]
    App -.->|Optional Outbound| Net["Internet Gateway"]
    App --> Files[("Private File Storage (S3)")]
    App --> Secrets["Secure Passwords (SSM)"]
    App -.-> Logs["Logs + 3 Health Alarms -> Alerts"]
```

</details>

<br>

### 2. [duokart](https://github.com/prathameshlonare/duokart)
Two-person AWS shop and billing backend (`60+` alternating commits with Swapnil Kumbhare) designed to stay online during server crashes and busy sales. A Python API sits behind a load balancer across two AWS data centers, backed by MySQL with a standby copy, direct S3 bill/photo uploads, an order queue with a backup queue after 3 failed tries, and split email alerts for owner and buyer.

During a live crash test, I shut down a running server and AWS replaced it in 4 minutes with zero dropped requests. Tracked by 8 alarms, CloudTrail, and a `$20` budget cap (`~$3.01/day` running; `~$20-$25` total build spend; deleted `2026-09-26`). My work covered the Flask API, server setup, database wiring, presigned uploads, order status flow, split alerts, tests, and docs.

**Links:** [Source Code](https://github.com/prathameshlonare/duokart) · [Live Simulator & Screenshots](https://prathameshlonare.github.io/duokart/)<br>
**Stack:** `CloudFormation` `ALB` `EC2 ASG` `RDS MySQL` `SQS/DLQ` `Lambda` `DynamoDB` `S3` `SNS` `Flask`

<details open>
<summary><b>Architecture diagram</b></summary>

```mermaid
flowchart LR
    Buyer["Shopper"] --> ALB["Public Load Balancer (2 Zones)"]
    ALB --> App["Private App Servers (Flask)"]
    App --> DB[("MySQL Database + Standby Copy")]
    App -->|Direct Upload| Files[("S3 Photos & Bills")]
    App -->|Instant Reply| Queue["Order Queue (SQS)"]
    Queue -->|After 3 Failures| Retry["Backup Queue (DLQ)"]
    Queue --> Worker["Order Worker (Lambda)"]
    Worker --> Status[("Order Status Table")]
    Worker --> Alerts["Email Alerts (Owner / Buyer)"]
```

</details>

<br>

### 3. [Dorm-and-Dish](https://github.com/prathameshlonare/Dorm-and-Dish)
Final-year student housing and mess-finder capstone rebuilt into a tested monorepo with 41 serverless functions, Terraform modeling 167 AWS resources, and tightened per-function permissions. Rebuilt the container in 2 stages, cutting disk size by **91.4%** (`1.75 GB -> 151 MB`) with **0 fixable critical or high security issues** (Trivy), **61 automated tests** passing (`4/4` CI jobs in `1m 42s`), and 5 written root-cause reports.

The public demo runs in `$0` browser mock mode with 1-click Student, Owner, and Admin logins (no live AWS kept running). DevOps upgrade by me; original capstone team: Swapnil Kumbhare, Sayukta Giradkar, Sakshi Kaurase, Sanchi Borkar.

**Links:** [Source Code](https://github.com/prathameshlonare/Dorm-and-Dish) · [Live Demo ($0 Mock Mode)](https://prathameshlonare.me/dorm-dish/) · [5 RCA Reports](https://github.com/prathameshlonare/Dorm-and-Dish/blob/main/docs/rca/README.md)<br>
**Stack:** `Terraform` `AWS Lambda (41)` `DynamoDB` `Cognito` `S3` `Docker` `Nginx` `Trivy` `Node.js 22`

<details open>
<summary><b>Architecture diagram</b></summary>

```mermaid
flowchart LR
    User["Students, Owners & Admins"] --> Login["Login & Roles (Cognito)"]
    User --> API["API Gateway"]
    API --> Funcs["41 Serverless Functions"]
    Funcs -->|Safe Transactions| DB[("7 Database Tables")]
    Funcs -->|Images Only| Files[("Private File Storage (S3)")]
    Funcs -.-> Alarms["Error Alarms"]
    CI["GitHub Actions (4/4 Green)"] -.->|Tests + Security + Terraform Plan| Infra["Terraform (167 Resources)"]
```

</details>

<br>

### 4. [Online-voting-system](https://github.com/prathameshlonare/Online-voting-system)
Serverless election platform built for RCERT college elections, upgraded with 12 Python functions, attendance-checked voter eligibility, and all-or-nothing vote saving so nobody can vote twice or leave a half-saved ballot. Shrunk the container by **93.9%** (`1.86 GB -> 113 MB`), patched **13 high-severity Trivy CVEs down to 0**, and passed all 4 checks in `1m 12s` (`34/34` frontend tests, `9/9` backend tests, `0` Bandit warnings across `1,342` lines, offline Terraform plan for 88 resources).

The public demo runs in `$0` browser mock mode with sample data (no live AWS deployed). Original college app team: Swapnil Kumbhare, Mohak Talodhikar, Suyog Madavi.

**Links:** [Source Code](https://github.com/prathameshlonare/Online-voting-system) · [Live Demo ($0 Mock Mode)](https://prathameshlonare.me/voting/)<br>
**Stack:** `Terraform` `AWS Lambda (12)` `DynamoDB` `Cognito` `Docker` `Nginx` `Trivy` `Bandit` `Python 3.12`

<details>
<summary><b>Architecture diagram</b></summary>

```mermaid
flowchart LR
    Voter["Students & Admin"] --> Login["Login & Signup Check"]
    Voter --> API["API Gateway (11 Routes)"]
    API --> Check["Attendance Eligibility Check + S3 CSV"]
    API --> Vote["All-or-Nothing Vote Save"]
    API --> Admin["Election Start / Stop / Results"]
    Check & Vote & Admin --> DB[("5 Database Tables")]
    CI["GitHub Actions (4/4 Green)"] -.->|Tests + Security + Terraform Plan| Infra["Terraform (88 Resources)"]
```

</details>

---

## Failures I Fixed

Real problems hit during builds and crash drills, documented so anyone can trace the root cause and recovery steps:

| Project | What broke | What I did | Notes |
|---|---|---|---|
| **AWS 3-Tier IaC** | Dropped internet left a cloud lock stuck mid-upload | Recovered the state file without rebuilding any of the 50 live resources | [RCA.md](https://github.com/prathameshlonare/aws-three-tier-iac-stack/blob/main/RCA.md) |
| **DuoKart** | App crashes, gateway 502/504 errors, full disks, stuck orders | Wrote 3 troubleshooting guides from live crash tests | [ALB 5xx](https://github.com/prathameshlonare/duokart/blob/main/operations/RUNBOOK-01-ALB-Target-Health-and-5xx.md) · [EC2 & Disk](https://github.com/prathameshlonare/duokart/blob/main/operations/RUNBOOK-02-EC2-Self-Healing-and-Disk-Triage.md) · [Order Queue](https://github.com/prathameshlonare/duokart/blob/main/operations/RUNBOOK-03-SQS-Dead-Letter-Queue-Triage.md) |
| **Dorm & Dish** | Double-booking races, startup crashes, unsafe image uploads, CVEs, permission cycles | Fixed all 5 issues and added automated tests so they stay fixed | [5 RCA Reports](https://github.com/prathameshlonare/Dorm-and-Dish/blob/main/docs/rca/README.md) |
| **Online Voting System** | Race condition allowing duplicate votes + 13 high-severity container flaws | Switched to all-or-nothing vote saves and patched base packages to 0 severe issues | [Repo Notes](https://github.com/prathameshlonare/Online-voting-system) |

---

## Tech Stack

| Area | Tools |
|---|---|
| **Cloud (AWS)** | EC2, Load Balancer, Auto Scaling, Lambda, API Gateway, RDS MySQL, DynamoDB, S3, CloudFront, SQS/DLQ, SNS, Cognito, IAM, SSM, CloudWatch, CloudTrail |
| **Setup & Containers** | Terraform, AWS CloudFormation, Docker (multi-stage), Nginx, Kubernetes (learning) |
| **Checks & Security** | GitHub Actions, Trivy (container scans), Bandit (Python code scans), TFLint, ShellCheck |
| **Languages & Systems** | Python (Flask, Boto3, pytest), Node.js (Jest), Bash, Linux (Ubuntu, Amazon Linux), Git |

---

## Side Projects

| Project | Type | Tools | What it does |
|---|---|---|---|
| **[Portfolio](https://github.com/prathameshlonare/portfolio)** | Live AWS Site | Next.js, S3, CloudFront, GitHub Actions, Cloudflare Worker | Static site hosted on AWS S3 and CloudFront with cache rules, automated invalidation, lint checks, and a KV-backed visitor counter. [Visit](https://prathameshlonare.me/). |
| **[ATS Resume Architect](https://github.com/prathameshlonare/ats-resume-architect)** | AI Tool & CLI | Python, GitHub Actions | Checks technical resumes for parsing issues, missing proof, and buzzwords with an 8-rule linter. Listed on [skills.sh](https://www.skills.sh/prathameshlonare/ats-resume-architect) (`2` skills, `9` installs). |
| **[Sysadmin Toolkit](https://github.com/prathameshlonare/sysadmin-toolkit)** | Server Scripts | Bash, Linux, ShellCheck | 4 scripts to restart crashed services, test networks, audit permissions, and manage heavy processes, with dry-run mode, alerts, and CI checks. |
| **[ST Saathi](https://github.com/prathameshlonare/st-saathi)** | Android App | Flutter, Dart, SQLite | Offline Maharashtra ST bus timetable in English and Marathi (`45` depots, `1,072` stations, `11,000+` departures, `1.24 MB` database, `28` tests, auto-built APKs). [Download](https://prathameshlonare.github.io/st-saathi/). |
| **[Statement Dashboard](https://github.com/prathameshlonare/statement-dashboard)** | Offline Web App | React 19, TypeScript, Vite | Reads PDF and CSV bank statements entirely in your browser (nothing uploaded) for budgets, UPI/NEFT tracking, and recurring bills. |
| **[Habit Tracker](https://github.com/prathameshlonare/habit-tracker)** | Mobile & Web App | React 19, Capacitor 8, SQLite | Offline habit, streak, and mood tracker that installs as a web app or Android APK with no account needed. |

---

## Currently Learning

* **[100 Days of DevOps](https://github.com/prathameshlonare/100-days-of-devops):** 10-phase break-fix practice track (build, break on purpose, diagnose, fix, document, tear down to `$0`). Phases 01 to 05 complete (Linux, Git, Docker, CI/CD, AWS/Terraform); Phase 06 (Kubernetes) in progress; Phases 07 to 08 (rebuilds and monitoring) next.

---

## Recent Events

<!--START_SECTION:activity-->
1. ❗ Opened issue [#1](https://github.com/vaibhavmanch3kar/maharashtra-st-timetable/issues/1) in [vaibhavmanch3kar/maharashtra-st-timetable](https://github.com/vaibhavmanch3kar/maharashtra-st-timetable)
2. ❗ Opened issue [#46](https://github.com/cookingconvertertools-web/msrtc-bus-timetable/issues/46) in [cookingconvertertools-web/msrtc-bus-timetable](https://github.com/cookingconvertertools-web/msrtc-bus-timetable)
3. 🔒 Closed issue [#5](https://github.com/JaydeepGadhiya/github-badges-achievements/issues/5) in [JaydeepGadhiya/github-badges-achievements](https://github.com/JaydeepGadhiya/github-badges-achievements)
4. ❗ Opened issue [#5](https://github.com/JaydeepGadhiya/github-badges-achievements/issues/5) in [JaydeepGadhiya/github-badges-achievements](https://github.com/JaydeepGadhiya/github-badges-achievements)
5. 🗣 Commented on [#2281](https://github.com/vercel-labs/skills/issues/2281#issuecomment-5802604917) in [vercel-labs/skills](https://github.com/vercel-labs/skills)
<!--END_SECTION:activity-->

---

## Education & Certifications

* **B.Tech in Computer Science and Engineering** | Rajiv Gandhi College of Engineering, Research & Technology (2022 - 2026) | CGPA: 7.4
* **AWS Cloud Practitioner Essentials** | AWS Skill Builder
* **Microsoft Azure Fundamentals (25 Hours)** | Microsoft Elevate & AICTE

---

<div align="center">

  <sub>
    <a href="https://prathameshlonare.me/">Portfolio</a> &nbsp;·&nbsp;
    <a href="https://drive.google.com/file/d/1bwj41m9DzgKIYDoDX3lLXMpvirutykSz/view?usp=drive_link">Resume</a> &nbsp;·&nbsp;
    <a href="https://www.linkedin.com/in/prathamesh-lonare21/">LinkedIn</a> &nbsp;·&nbsp;
    <a href="mailto:prathameshlonare9@gmail.com">Email</a> &nbsp;·&nbsp;
    <a href="#featured-projects">Back to projects</a>
  </sub>

  <br><br>

  <a href="https://prathameshlonare.me/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg">
      <img src="./assets/footer-dark.svg" alt="Prathamesh Lonare - Cloud and DevOps Engineer" width="100%">
    </picture>
  </a>

</div>

