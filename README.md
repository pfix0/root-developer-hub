<div align="center">
  <img src="public/root-logo-horizontal.svg" alt="ROOT for Technology and Artificial Intelligence" width="240" />

# ROOT Developer Hub

**Engineering knowledge, service providers, developer tools and implementation workflows in one bilingual reference.**

**مرجع هندسي ثنائي اللغة يجمع مزوّدي الخدمات، أدوات البرمجة، مخططات التنفيذ ومعايير الإنتاج لفريق ROOT.**

[Open GitHub Pages](https://pfix0.github.io/root-developer-hub/) · [Repository](https://github.com/pfix0/root-developer-hub) · [Deployment status](https://github.com/pfix0/root-developer-hub/actions/workflows/deploy-pages.yml)

[![Deploy ROOT Developer Hub to GitHub Pages](https://github.com/pfix0/root-developer-hub/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/pfix0/root-developer-hub/actions/workflows/deploy-pages.yml)

</div>

---

## Overview

ROOT Developer Hub is an internal engineering reference designed for developers, security engineers, mobile teams, backend teams and technical decision-makers.

بدل البحث العشوائي في الإنترنت، يبدأ المطور من الاحتياج، يختار نوع المشروع، يقارن الخيارات، ويعرف ما الذي يرتبط بكل طبقة قبل بدء التنفيذ.

The platform focuses on:

- Managed service providers and regional availability.
- Programming technologies, frameworks and developer tools.
- Project blueprints for web, mobile, SaaS, AI and enterprise systems.
- Workflow building with suggested missing layers.
- Ready architecture templates.
- Security, testing and production-readiness standards.
- Arabic and English navigation with RTL/LTR support.

## Classification model

The catalog deliberately separates two different decisions:

| Type | العربية | Meaning |
|---|---|---|
| Managed service provider | مزوّد خدمة تشغيلية | External API or managed platform with an account, billing, limits, region and SLA |
| Developer tool or technology | أداة أو تقنية برمجية | Framework, library, CLI or open-source component used in source code or the build process |

Examples:

- **Managed services:** Clerk, Supabase, Cloudflare, Unifonic, Resend, Sentry.
- **Developer technologies:** Next.js, React, Flutter, Expo, shadcn/ui, Playwright.

## Main capabilities

| Section | الوظيفة |
|---|---|
| Start here | نظرة موحدة على المنصة واستخداماتها |
| Project builder | اختيار نوع المشروع والحصول على Stack وفحوصات بداية |
| Managed service providers | مقارنة الخدمات التشغيلية والتسعير والارتباطات |
| Developer tools | مقارنة Frameworks وLibraries وأدوات التطوير |
| Workflow builder | اختيار طبقات المشروع ومعرفة المكونات الناقصة |
| Ready templates | قوالب OTP والمتاجر وAPI والملفات والفحص وAI |
| Guides and references | روابط رسمية بدل مصادر البحث العشوائية |
| Decision matrix | مقارنة الخيار المبدئي والبدائل وعامل الحسم |
| ROOT standards | الحد الأدنى للأمن والجودة والتشغيل قبل الإنتاج |

## Workflow Builder

The workflow builder does not force a fixed architecture. The developer:

1. Selects the project type.
2. Chooses the component for each layer.
3. Leaves undecided layers empty.
4. Reviews ROOT suggestions for missing layers.
5. Generates a workflow based on the actual selections.
6. Reviews responsibilities and production gates before approval.

Ready templates remain available as editable starting points, not mandatory architecture.

## Included project blueprints

- Web application
- Mobile application
- Multi-tenant SaaS
- E-commerce
- Accounting and ERP
- AI assistant or agent
- Enterprise platform
- Security product
- Internal tool

## Technology

- React 19
- TypeScript
- Vite static build for GitHub Pages
- Next.js-compatible source structure
- Vinext and Cloudflare build for the hosted ROOT version
- GitHub Actions for automatic Pages deployment
- Responsive Arabic RTL and English LTR interface

## Local development

Requirements:

- Node.js 22 or later
- npm

Install dependencies:

```bash
npm ci
```

Build the GitHub Pages version:

```bash
npm run build:github
```

The static output is generated in:

```text
github-dist/
```

Run the existing ROOT hosted build:

```bash
npm run build
```

## GitHub Pages deployment

Deployment is handled by:

```text
.github/workflows/deploy-pages.yml
```

Every push to `main`:

1. Installs dependencies with `npm ci`.
2. Builds the static application.
3. Uploads the `github-dist` artifact.
4. Publishes it to GitHub Pages.

Production URL:

```text
https://pfix0.github.io/root-developer-hub/
```

## Repository structure

```text
app/
  page.tsx          Main interactive application
  docs.css          Documentation interface styles
  globals.css       Global design tokens and typography

github-pages/
  index.html        Static GitHub Pages entry
  main.tsx          React client bootstrap

public/
  root-logo-horizontal.svg
  favicon.svg

.github/workflows/
  deploy-pages.yml  Automatic GitHub Pages deployment

vite.github.config.ts
package.json
package-lock.json
```

## ROOT engineering rule

Do not begin with a vendor or tool name. Begin with the requirement, data sensitivity, hosting region, expected usage, budget, security controls and exit plan. Choose the smallest architecture that satisfies the verified requirements.

لا يبدأ القرار باسم الأداة. يبدأ بالاحتياج، حساسية البيانات، المنطقة، حجم الاستخدام، التكلفة، الأمن وخطة الاستبدال.

## Repository policy

- Keep managed services separate from programming technologies.
- Use official documentation and pricing links.
- Document major technical choices with an Architecture Decision Record.
- Review security, data residency, SLA and vendor lock-in before production.
- Run functional, load and security tests before release.
- Submit changes through reviewed commits or pull requests.

## Ownership

Maintained by **ROOT for Technology and Artificial Intelligence**.

This repository is published as a technical reference. Product names, trademarks and external documentation belong to their respective owners.
