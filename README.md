<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg" />
  <img src="assets/header-light.svg" alt="Vladislav Subarev — Python backend developer, with a FastAPI example code window." width="100%" />
</picture>

Hi! I'm Vladislav, a Python backend developer based in Saint Petersburg. I build backends with FastAPI and Django, write Telegram bots, and develop tools for AI agents.

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" alt="Django" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
</p>

My core stack is Python, FastAPI, Django, and PostgreSQL. I also work with SQLAlchemy and Alembic, Docker and Docker Compose, Redis, pytest, and GitHub Actions. For smaller tools and plugins, I use TypeScript and Node.js.

## Featured Projects

### [ScopeLeash — scope verification for AI agents](https://github.com/vladsubarev-alt/scopeleash)

ScopeLeash is my open-source tool for DeepSeek Harness. Before work begins, it records what the agent is allowed to change and how much it is permitted to do; after completion, it compares the actual Git diff against that agreement and shows **PASS** or **FAIL** without involving a neural network. The scope can be expanded, but only with a stated reason, and the verification result is stored as a receipt. I wanted an agent's promises to be verifiable rather than taken on faith. It ships as a CLI and a plugin, and the package is published on npm.

`Node.js 22+` · `57 tests` · [npm](https://www.npmjs.com/package/scopeleash) `0.1.2` · MIT

[v0.1.2 release](https://github.com/vladsubarev-alt/scopeleash/releases/tag/v0.1.2) · [Russian README](https://github.com/vladsubarev-alt/scopeleash/blob/main/README.ru.md) · [How verification works](https://github.com/vladsubarev-alt/scopeleash/blob/main/docs/SECURITY-MODEL.md)

### [Beauty Booking — beauty salon appointments via Telegram](https://github.com/vladsubarev-alt/beauty-booking)

A Telegram bot and mini app for booking beauty salon appointments, plus a Django admin panel for the owner. Clients choose a service, specialist, and time, and can reschedule or cancel a visit; the administrator manages schedules, prices, clients, and mailings. Appointments cannot overlap in time, and the price and duration are stored on the appointment itself, so a price-list change does not rewrite history. Notifications and mailings run through a Redis queue. See the [project README](https://github.com/vladsubarev-alt/beauty-booking#readme) for details.

`Python 3.13` · `Django 5.2` · `PostgreSQL 16` · `Redis 7` · `Docker Compose` · `79 tests` · CI · MIT

### [SUCCESS COACH — a personal Telegram coach powered by DeepSeek](https://github.com/vladsubarev-alt/success-coach)

A Telegram bot that guides you from a short assessment to a SMART goal and a clear action plan. I wanted to make it reliable: the model proposes changes to the user's state, while code checks whether the transition is allowed and whether the person confirmed it. Long-term memory is stored in encrypted SQLite, with search implemented through an HMAC index. Message processing is idempotent, and the Docker image runs as a non-root user. For details, see the [architecture overview](https://github.com/vladsubarev-alt/success-coach/blob/main/docs/ARCHITECTURE.md).

`Python 3.12+` · `aiogram 3` · `DeepSeek API` · `SQLite` · `Docker` · `251 offline tests` · ruff, mypy strict · CI · MIT

### [Project Task Manager — task and project planner](https://github.com/vladsubarev-alt/project-task-manager)

A local task planner with a REST API, Swagger, and a responsive interface that requires no build step. Tasks can be grouped by project; filtered by status, priority, due date, and creation date; searched in Russian case-insensitively; exported to CSV; and restored from a JSON backup. It includes overdue and upcoming due-date checks, atomic backup restoration, and input boundary validation.

`Python 3.13+` · `FastAPI` · `SQLAlchemy 2` · `SQLite` · `pytest` · `46 tests` · CI · MIT

[Interface screenshot](https://github.com/vladsubarev-alt/project-task-manager/blob/main/docs/screenshots/app_desktop.png)

## Team Project

### ["Avacha" — API for a race in Kamchatka](https://github.com/St3pAn1ndzy/kamchatka_race_back/tree/develop)

At a Skillbox hackathon, our team built the backend for the race's spectators and organizers. I was responsible for PostgreSQL reference data and migrations, public routes, admin login, GPS tracker assignment, race official marks, KML/GPX route import, tests, and documentation. Of my 35 pull requests, 31 were merged.

<details>
<summary>My pull requests</summary>

- **Reference data and domain models:** seasons and disciplines ([#34](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/34)), FAQ ([#10](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/10)), scheduled events ([#11](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/11)), spectator location ([#15](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/15)), saved and shared events ([#16](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/16), [#29](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/29)), and feedback ([#28](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/28)).
- **API and admin:** public routes for news, schedule, and FAQ ([#19](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/19)); admin login and access control ([#25](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/25), [#54](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/54)); race statuses ([#31](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/31)); equipment health ([#32](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/32)); tracking freshness ([#36](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/36)); stage progress ([#39](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/39)); the map ([#46](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/46)); admin fixes ([#65](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/65)); and the stage route in the admin panel ([#37](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/37)).
- **Trackers and officiating:** assigning GPS trackers to participants ([#40](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/40)); creating and adjusting race official marks with a reason and change audit trail ([#41](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/41), [#49](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/49)); and result tests ([#45](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/45)).
- **Routes:** KML/GPX import with preview ([#63](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/63)); replacing the course while preserving GPS history and recalculating progress ([#64](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/64)); and uploading stage files ([#59](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/59)).
- **Reliability and documentation:** isolation of test resources ([#50](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/50)); audit and status tests ([#58](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/58)); a tracker demo scenario ([#66](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/66)); an administrator guide and launch instructions ([#57](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/57), [#68](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/68)); ignoring local editor files ([#24](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/24)); and migrating to `| None` syntax and fixing an index name ([#8](https://github.com/St3pAn1ndzy/kamchatka_race_back/pull/8)).

</details>

## Other Projects

- **[DSH Copilot Bridge — a plugin for DeepSeek Harness](https://github.com/vladsubarev-alt/dsh-copilot-bridge-experimental).** An experimental TypeScript plugin that delegates GitHub Copilot requests from DeepSeek Harness and displays the remaining quota. It includes a configuration screen and verification through a mock client. It uses unofficial APIs and has not been published to npm. [Project README](https://github.com/vladsubarev-alt/dsh-copilot-bridge-experimental#readme).
- **[Habit Tracker Bot · Telegram and FastAPI](https://github.com/vladsubarev-alt/habit-tracker-bot).** The bot reminds users about habits in their local time. Users can check in directly from a message and edit an entry until midnight. Dispatch runs in a separate process; PostgreSQL tests verify that two concurrent requests cannot create two identical habits. [Reminder logic](https://github.com/vladsubarev-alt/habit-tracker-bot/blob/main/app/reminders.py) · [Lock tests](https://github.com/vladsubarev-alt/habit-tracker-bot/blob/main/tests/test_reminders.py) · [Integration test](https://github.com/vladsubarev-alt/habit-tracker-bot/blob/main/tests/test_service.py)
- **[Django CRM · from first contact to contract](https://github.com/vladsubarev-alt/django-crm).** A CRM with roles and permissions: operators, managers, and marketers each see a different view. It supports uploading and downloading contracts and provides an advertising campaign report showing how many inquiries became deals and the total value of signed contracts. Stack: Django, PostgreSQL, pytest, 50 tests.
- **[File Sync · Yandex Disk synchronization](https://github.com/vladsubarev-alt/yandex-disk-file-sync).** A CLI utility compares files by hash and uploads only the ones that changed. It moves extra files to trash not immediately, but after the next successful synchronization, reducing the chance of data loss due to an error. 47 tests.
- **Mironiko · logistics company website** *(private project)*. A multilingual website built with Flask and Jinja2: pages are assembled from templates and JSON text content, with an inquiry form and a self-contained static build for preview. The source code is not published.
- **[MovieBot · Telegram bot for finding movies](https://github.com/vladsubarev-alt/moviebot).** Movie selections, navigation, and per-chat request history in SQLite; API requests with timeouts, 9 tests.

### Smaller Tools

- **[Bike Shop](https://github.com/vladsubarev-alt/bike-shop)** — a Django bike store: catalog, checkout, and atomic decrement of parts stock.
- **[Hypercar Service Center](https://github.com/vladsubarev-alt/hypercar-service-center)** — a Django application for a car service: a priority customer queue, service tickets, and waiting-time estimates.
- **[Hyper News Portal](https://github.com/vladsubarev-alt/hypernews-portal)** — a Django news portal with JSON storage: a date-based feed, search, article view, and article creation.
- **[Corner Shop Calculator](https://github.com/vladsubarev-alt/corner-shop-calculator)** — a corner shop net profit calculator: revenue by product, staff costs, and other expenses.
- **[Credit Calculator](https://github.com/vladsubarev-alt/credit-calculator)** — calculates annuity and differentiated loan payments with input validation.
- **[Bill Splitter](https://github.com/vladsubarev-alt/bill-splitter)** — splits a restaurant bill including tips, with a lucky-person mode.
- **[Flashcards](https://github.com/vladsubarev-alt/flashcards)** — a CLI application for learning definitions: error statistics and JSON import/export.
- **[Web Scraper](https://github.com/vladsubarev-alt/web-scraper)** — a CLI scraper built on requests and BeautifulSoup that collects book descriptions with a five-star rating from books.toscrape.com.

## Certificates and Badges

### Badges

<p>
  <a href="https://www.skills.google/public_profiles/9eb6a7ae-3ea2-497e-ad53-5809000d1bb4/badges/30626581">
    <img src="assets/google-skills-generative-ai.png" alt="Google Cloud — Introduction to Generative AI. Completion badge, 27 December 2026" width="280" />
  </a>
  <a href="https://academy.claude.com/verify/24f0a47f89424800723b1949368918f0">
    <img src="certificates/claude-academy-claude-code-in-action.png" alt="Claude Code in action — Claude Academy course completion badge, 27 December 2026" width="360" />
  </a>
</p>

- **Google Skills — Introduction to Generative AI.** Course completion badge, 27 December 2026. [Public Google Skills profile](https://www.skills.google/public_profiles/9eb6a7ae-3ea2-497e-ad53-5809000d1bb4/badges/30626581).
- **Claude Academy — Claude Code in action.** Course completion badge, 27 December 2026. [Verify badge](https://academy.claude.com/verify/24f0a47f89424800723b1949368918f0) · [PDF](certificates/claude-academy-claude-code-in-action.pdf).

### Hyperskill — 9 Certificates

| Certificate | Date | Document |
| --- | --- | --- |
| Python Developer | 18 Dec 2026 | [PDF](certificates/hyperskill-python-developer.pdf) |
| Python Core | 18 Dec 2026 | [PDF](certificates/hyperskill-python-core.pdf) |
| Python OOP | 19 Dec 2026 | [PDF](certificates/hyperskill-python-oop.pdf) |
| Python Fundamentals with Practical Projects | 16 Dec 2026 | [PDF](certificates/hyperskill-python-fundamentals-with-practical-projects.pdf) |
| Python Backend Developer with Flask | 19 Dec 2026 | [PDF](certificates/hyperskill-python-backend-developer-with-flask.pdf) |
| Introduction to Django | 17 Dec 2026 | [PDF](certificates/hyperskill-introduction-to-django.pdf) |
| Databases with SQL and Python | 18 Dec 2026 | [PDF](certificates/hyperskill-databases-with-sql-and-python.pdf) |
| Introduction to SQL | 16 Dec 2026 | [PDF](certificates/hyperskill-introduction-to-sql.pdf) |
| SQL for Backend Developers | 19 Dec 2026 | [PDF](certificates/hyperskill-sql-for-backend-developers.pdf) |

### Skillbox — 4 Certificates

| Certificate | Date | Document |
| --- | --- | --- |
| First Step into IT | 17 Apr 2026 | [Image](certificates/skillbox-first-step-to-it.jpg) |
| Python Basics. Part 1 | 20 Apr 2026 | [Image](certificates/skillbox-python-basics-part-1.jpg) |
| Python Basics. Part 2 | 9 Jul 2026 | [Image](certificates/skillbox-python-basics-part-2.jpg) |
| Python Practice | 23 Dec 2026 | [Image](certificates/skillbox-python-practice.jpg) |

## Education

I study Informatics and Computer Engineering at GUAP. In parallel, I am taking the Python Developer program at Skillbox.

## Contacts

Reach me on Telegram or by email.

[![Email](https://img.shields.io/badge/Email-vladsubarev@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:vladsubarev@gmail.com)
[![Telegram](https://img.shields.io/badge/Telegram-@Vlad__s__u__b__a__r__u-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/Vlad_s_u_b_a_r_u)

---

This is my primary profile. [vladsu-dev](https://github.com/vladsu-dev) is my secondary local development account.
