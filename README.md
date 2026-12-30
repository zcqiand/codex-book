# Codex from Basics to Project Practice - Code Listings

## 📖 Buy the Book · 购买本书

This repository is the companion code for the book. All editions & purchase links: **[https://author.xiangru.uk/books/codex](https://author.xiangru.uk/books/codex)**

- Kindle (English): https://www.amazon.com/dp/B0HSLZWJRV
- Kindle (日本語): https://www.amazon.co.jp/dp/B0HSLVJW73
- Kindle（繁體中文）: https://www.amazon.com/dp/B0H3781RB9
- Paperback (English): https://www.amazon.com/dp/B0HS98GF79
- Paperback (日本語): https://www.amazon.co.jp/dp/B0HS8FBQBN

English | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Deutsch](README.de.md) | [Español](README.es.md)

## About This Book

This book is a systematic, hands-on introduction to OpenAI Codex. Codex is not a "completion-style" code suggestion tool; it is an agentic coding assistant that can directly operate the file system, run commands, and manage Git. The book explains its configuration system, extension mechanisms, and security boundaries in full, helping developers truly integrate AI programming into everyday engineering workflows.

The book is organized around application-goal-driven learning: every chapter opens by stating what you will be able to deliver after finishing it, and all deliverables are real, usable engineering results rather than "understanding a concept." Volumes 1 through 3 build a solid foundation in CLI, configuration, extensions, and collaboration; Volumes 4 and 5 bring the capability into real business with two complete production-grade projects (a construction-engineering lab management system and a SaaS multi-tenant unified identity management platform). The book suits developers who want to move from "using completions" to "orchestrating agents," technical leads, and teams evaluating how to adopt AI programming tools.

## What Makes This Book Different

**First, application-goal-driven.** Each chapter starts from a deliverable and works backward to the features, so what you learn can be reused directly at work; there is no parameter-manual-style enumeration.

**Second, two complete production-grade projects.** Volumes 4 and 5 are tied to two real, runnable Next.js 15 full-stack projects (the lab management system and the SaaS identity platform), walking through the full agentic development flow from requirements to deployment.

**Third, configuration and security boundaries are explained thoroughly.** Multi-layer configuration management, the AGENTS.md rule system, approval and sandbox modes — not only "how to configure" but also "when to use it and what happens if you do not."

**Fourth, an up-to-date version baseline.** The book is written against the May 2026 baseline of Codex CLI / App / IDE extension and the GPT-5.4 model, with SDK coverage in both TypeScript and Python.

## Case Repositories

| Repository | Description |
| :--- | :--- |
| [lab-management-system-nextjs](https://github.com/zcqiand/lab-management-system-nextjs) @ v0.3.86-20260926 | A construction-engineering lab management system project built with Next.js 15 (App Router) / React 19 / TypeScript 5.7 strict / Drizzle ORM, covering business modules such as test samples, test item catalog, and report workflows |
| [saas-identity-platform-nextjs](https://github.com/zcqiand/saas-identity-platform-nextjs) @ v0.7.69-20260926 | A SaaS multi-tenant unified identity management platform project built with Next.js 15 (App Router) / React 19 / TypeScript 5.7 strict / Drizzle ORM, covering multi-tenancy, JWT authentication, OAuth tokens, and audit interception |

> The companion case repositories are standalone runnable projects with frozen tags, complete tests and CI; clone and run.

## About the Code Listings

All code listings in the book are collected in this directory, corresponding to the "代码清单 N-M" (Listing N-M) caption blocks in the manuscript.

### Environment

```bash
# Environment requirements: Node.js 18+ (the CLI is distributed via npm; the TypeScript SDK depends on the Node.js runtime); Python SDK examples require Python 3.10+
npm install -g @openai/codex
codex --version
# The project practice chapters (Volumes 4/5) rely on the case repositories: clone, check out the frozen tag, enter the project directory, and install dependencies
npm install
```

### Directory Structure

```
src/
├── 代码清单2-* … 代码清单41-*   # Chapters 2-41, 176 listing files in total (named 「代码清单N-M_ 描述.扩展名」, i.e. ListingN-M_ description.ext)
└── extracted_code_manifest.json   # Index of all listings (title/lang/chapter_file/line/extracted_file/source)
```
