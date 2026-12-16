<div align="center">

# Lumen Touch website

**The product website we created for Lumen Touch, with a live effect preview, legal pages and a contact form.**

### [Live website: lumentouch.app](https://lumentouch.app)

**Web**<br/>
TanStack Start · React · TypeScript · Tailwind CSS · Supabase

![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)

<table>
  <tr>
    <td><img src="assets/screenshots/lumen-touch-website-home.webp" width="640" alt="Lumen Touch landing page with headline and phone preview" /></td>
  </tr>
</table>
<sub>Captured from the public site.</sub>

</div>

---

## Project at a Glance

|  |  |
|---|---|
| **Project** | Marketing and support website for an Android app, created by us |
| **Pages** | Landing page, privacy policy, terms and contact |
| **Preview** | An on-page phone shows the effects |
| **Contact** | A form with a simple puzzle to deter spam |
| **Shared code** | Built in the same codebase as the app, including its translations |


## Key Features

- **Effect preview.** Visitors see the animations without installing.
- **Store link.** A direct route to the Google Play listing.
- **Legal pages.** Privacy and terms in the app's languages.
- **Contact form.** Messages reach a support inbox.
- **Advertising file.** Serves the app's `app-ads.txt`.

## Engineering Highlights

### One codebase for app and site
- **Problem:** a separate site drifts from the app's effects and wording.
- **Approach:** the website reuses the app's components and translations.
- **Outcome:** the preview matches the product.

### Spam resistance without tracking
- **Problem:** public forms attract bots.
- **Approach:** a small sum puzzle guards the contact form.
- **Outcome:** fewer junk messages reach the inbox.

### Server rendering for a content site
- **Problem:** legal and landing pages should load fast and be readable by crawlers.
- **Approach:** pages are rendered on the server with TanStack Start.
- **Outcome:** content is visible immediately.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="Lumen Touch website system overview diagram" width="900" />
</p>

```mermaid
flowchart LR
    V[Visitor] --> L[Landing page]
    L --> P[Effect preview]
    L --> G[Google Play]
    V --> C[Contact form] --> S[Server route] --> DB[(Support data)]
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| Framework | TanStack Start, React, TypeScript |
| Styling | Tailwind CSS |
| Backend | Supabase |
| Email | React Email |


## Documentation

| Read | For |
|---|---|
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | End-to-end write-up |
| [Architecture](docs/ARCHITECTURE.md) | Layers, flows and diagrams |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Product overview](docs/PRODUCT_OVERVIEW.md) | Features and flows |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |


## Source Code

This repository is a portfolio showcase of project work. It contains no source code; the project's code is private to its owners. See [RIGHTS.md](RIGHTS.md) for usage terms.
