# BestFriend Discount — portfolio edition

A curated, runnable portfolio adaptation of a commercial local discount marketplace. It demonstrates Django, PostgreSQL, relational modelling, validation, authentication, ownership permissions, templates and responsive frontend work without publishing proprietary commercial modules.

## Problem and solution

Local customers need a simple way to discover promotional products/services and contact businesses. Merchants need storefronts and an enquiry channel. This edition demonstrates that discovery-to-enquiry workflow using fictional data; it makes no claims of production adoption, revenue or measured performance.

## Role and methodology

Billy Makore is the project owner directing product requirements and reviewing development. Implementation and documentation were produced using AI-assisted engineering with OpenAI Codex. This repository does not claim unaided authorship or recreate a historical commit timeline.

## Working functionality

- Account registration/sign-in/sign-out and owner-only business dashboard.
- Business registration and public storefronts.
- Product/service offers, categories, admin publication and expiry gating.
- Text/category/type/town filtering; newest or ascending USD price ordering.
- Decimal reference-price discounts clearly labelled as demonstration arithmetic.
- Saved offers, consented local enquiries, owner-only inbox and fictional approved feedback.
- Responsive original CSS/artwork, reusable Django templates, progressive form JavaScript and accessible labels/focus/skip link.
- PostgreSQL foreign keys, constraints, index and migrations; automated permission/validation tests.

No REST API is implemented; HTML views/forms are the interface. Demo pages deliberately request noindex; advanced technical SEO is outside this edition. Accounts use Django's built-in username model as an explicit simplification of the commercial email-first system.

## Install and explore

Python 3.12+ and PostgreSQL 17 are the tested stack. Create a separate PostgreSQL database/role; local tests require CREATEDB permission. Do not use a production database.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-lock.txt
Copy-Item .env.example .env
```

Set a random DJANGO_SECRET_KEY, database user/password, host and port in your local ignored .env. Generate a key with `python -c "import secrets; print(secrets.token_urlsafe(48))"` and place it locally, not in a commit.

```text
python manage.py migrate
python manage.py seed_demo
python manage.py createsuperuser
python manage.py runserver 127.0.0.1:8000
```

Open http://127.0.0.1:8000/. Register a new demo account or use your own administrator. Seeded sample accounts have unusable passwords. Admin can publish submitted offers. No real messages, calls or payments are sent. `seed_demo` is repeatable and does not overwrite an existing user's password. Keep this development-only demo on loopback.


## Architecture, security and testing

See [architecture and diagrams](docs/ARCHITECTURE.md), [case study](docs/CASE_STUDY.md), [limitations](docs/DEMO_LIMITATIONS.md) and [tests](docs/TESTING.md). CSRF, password hashing, server ownership checks and constrained Decimal prices are implemented. This is a development demonstration, not a hardened public service. Use fictional data only.

## Screenshots

No screenshots are included yet: a suitable browser capture workflow was not available during repository preparation. No mockups are presented as verified screenshots. Capture real desktop/mobile views after installation before portfolio publication; see screenshots/README.md.

## Commercial separation and intellectual property

BestFriend Discount is a commercial software development project. This repository contains a curated portfolio edition provided for professional and technical evaluation. Certain proprietary modules, commercial business rules and operational integrations have been excluded or simplified. No open-source licence is granted through this repository. Third-party components remain subject to their respective licences.

Commercial DealRank, pricing/inventory logic, verification rules, marketing automation, advanced leads, internal strategy and operational configuration are excluded. No private repository or service is required. See docs/LICENSING.md. No logo or third-party theme assets are included.
