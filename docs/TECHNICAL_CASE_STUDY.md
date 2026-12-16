# Technical Case Study: Lumen Touch website

The product website for Lumen Touch, with a live effect preview, legal pages and a contact form. It is based on read-only inspection of the project. No source is reproduced; descriptions are deliberately high level.

## 1. Context

lumentouch.app introduces the app, lets visitors try the look of its effects and gives them a way to reach support.

## 2. Requirements that shaped the design

| Area | Requirement |
|---|---|
| Consistency | Effects and wording match the app |
| Privacy | No user messages are shown publicly |
| Speed | Server-rendered pages |
| Reach | Translated content |


## 3. Architecture

The main parts, from the interface down: Pages; Shared components; Server routes; Data. See [ARCHITECTURE.md](ARCHITECTURE.md) for diagrams.

## 4. Key decisions

### One codebase for app and site

A separate site drifts from the app's effects and wording. So the website reuses the app's components and translations. Changes to shared parts have to work in both places.

### Spam resistance without tracking

Public forms attract bots. So a small sum puzzle guards the contact form. It stops casual bots, not a determined attacker.

### Server rendering for a content site

Legal and landing pages should load fast and be readable by crawlers. So pages are rendered on the server with TanStack Start. A server runtime is needed rather than static files only.

## 5. Technology

| Layer | Technology |
|---|---|
| Framework | TanStack Start, React, TypeScript |
| Styling | Tailwind CSS |
| Backend | Supabase |
| Email | React Email |
