# PythonSkillset

A Django platform for learning Python and adjacent tooling. One codebase runs the tutorial hub, quiz engine, coding challenge judge, article library, in-browser IDE, user accounts, staff console, and the site's SEO and compliance surface. Roughly 2.5 million visits per month in production.

Live site: https://pythonskillset.com

The source code lives in a private GitLab repository. Access can be arranged on request, with a walkthrough of the architecture and key implementation details.


## What the Platform Contains

**Tutorials** live under `/learn/` and follow a four-tier structure: divisions, subgroups, tracks, and ordered lessons. Each level carries its own SEO fields, icons, and sort order. Slug changes create redirect records so old URLs keep working. Lessons support draft preview URLs for staff review before publish.

**Quizzes** come in two flavors. The main Python quiz area at `/quiz/` groups categories under sections, with difficulty labels, explanations, and publication flags. General quizzes at `/general-quizzes/` reuse the same category and question models but are routed separately to target non-syntax topics like cloud models, security awareness, and aptitude sets. Passing at eighty percent or higher unlocks a certificate with a credential ID, printable HTML, and PDF output through ReportLab.

**Challenges** at `/challenges/` work like a light competitive programming judge. Each problem carries test cases, constraints, starter code, hints, and point values. Learners write Python in the page and submit against the test battery server-side. Attempts record pass/fail, test count, duration, and optional user linkage. The live site currently holds 925 challenges across easy, medium, and hard difficulty levels.

**Articles** are long-form HTML guides under `/articles/`, grouped by stable categories. Each article supports summary text, reading time, SEO controls, Open Graph fields, canonical overrides, view counts, and a heart button backed by per-session records. RSS and Atom feeds advertise new posts. Preview routes let staff check layout before publishing.

**Code samples** are shorter task-oriented pages: a problem statement, an explained solution, and code learners can copy into the browser IDE. Copy events are counted through a small API.

**Study material** is a library of downloadable and on-site reference content grouped by topic sections.

**The editor** at `/editor/` runs Python in the browser through Pyodide, so execution never round-trips user code to a server. The UI includes an Ace-based editor, stdout and stderr panels, keyboard shortcuts, optional fullscreen, and a Format action that calls a backend autopep8 service. Logged-in users can persist snippets through REST endpoints.

**The formatter** at `/formatter/` is a separate tool for PEP 8 cleanup with a configurable line length. It shares the same formatting API used from the editor toolbar.

**Accounts and profiles** let visitors sign up, sign in, and get a public coder card at `/u/<slug>/` with display name, tagline, bio, location, GitHub and LinkedIn links, and an uploaded avatar.

**The staff console** at `/console/` handles almost all editorial and operational work outside Django admin. It includes traffic reports, an ads on/off toggle, a contact and advertise inbox, user and profile browsers, CRUD for every content type, statistics screens, draft queues, bulk publish and delete, JSON import, and push consoles for background ContentPushRun jobs. Those jobs have a full state machine: pending, running, paused, completed, failed, cancelled. Progress counters, logs, and per-item failure rows are visible in the console while management commands on the server do the heavy work.

**Legal and trust pages** cover about, contact with topic routing, advertise inquiries, terms, privacy, cookies, FAQ, accessibility, and an HTML sitemap alongside Django's XML sitemaps. Cookie consent integrates with Google Consent Mode v2 and can use CookieYes when configured, otherwise a first-party banner. Analytics and ad slots load only after consent rules are satisfied. A staff toggle can disable ads globally without a redeploy. Cloudflare Turnstile guards sensitive public forms when keys are present. Canonical host middleware issues permanent redirects to the primary hostname.


## Technology

Python 3.12 and Django 5.2. PostgreSQL in production, SQLite as a fallback for local work. Static files ship through WhiteNoise after collectstatic. Media such as profile avatars lands on a configurable volume. Templates render most HTML; interactive areas use JavaScript against first-party JSON APIs. Markdown and bleach sit in the editorial HTML pipeline. Pillow handles uploads. psycopg3 talks to Postgres. python-dotenv loads secrets locally.

External services are optional but wired in production. OpenAI or DeepInfra backs batch content generation, with models and prompts managed through console configuration. Upstash provides rate limiting for quiz attempts when configured, with a database-backed fallback. MaxMind GeoLite2 fills country data when CDN headers do not. SMTP handles mail when enabled. The Google marketing stack loads when IDs are set.


## Repository Layout

The `skillset` Django app holds roughly one hundred ninety Python modules. That covers models for every content type and operational entity, views for public pages and staff consoles, APIs, feeds, middleware, management commands for pushes and schedulers, and seed and import utilities. The rest of the repository holds templates, static front-end assets, Docker definitions, content push JSON catalogs, and project configuration.


## Running Locally

Clone the repository, create a virtual environment, and install dependencies. Copy the example environment file and set at minimum a secret key and database URL. SQLite works out of the box for local development. Run migrations, then start the development server. Static files are served by Django in development and by WhiteNoise in container deploys after collectstatic.


## AI Use, Stated Plainly

Two separate uses. First, a large share of catalog material is produced with AI assistance and then edited and published through the same staff workflows as manual work. The live site discloses this in its operator and legal copy. Second, AI-assisted coding tools are used while building the platform. What matters is the architecture, the breadth of features in one repository, and sustained real-world traffic.


## Source Code Access

The repository is private on GitLab. It can be shared on request for review, with a walkthrough of the codebase and the design decisions behind the main subsystems.
