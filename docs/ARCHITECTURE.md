# Architecture

All diagrams are original and conceptual. They describe responsibilities, not production class or file names.

## 1. Layers

```mermaid
flowchart TD
    L0[Pages]
    L1[Shared components]
    L2[Server routes]
    L3[Data]
    L0 --> L1 --> L2 --> L3
    L3 --> X0[Supabase]
    L3 --> X1[Email]
    L3 --> X2[Links]
```

## 2. Main flow

```mermaid
flowchart LR
    V[Visitor] --> L[Landing page]
    L --> P[Effect preview]
    L --> G[Google Play]
    V --> C[Contact form] --> S[Server route] --> DB[(Support data)]
```

## 3. Responsibilities

| Layer | Responsibility |
|---|---|
| Pages | Landing, privacy, terms, contact |
| Shared components | Effect preview and translations |
| Server routes | Contact and support endpoints |
| Data | Support messages |


## 4. Connected systems

| System | Used for |
|---|---|
| Supabase | Database and storage, Sign-in for support tools |
| Email | Templated replies |
| Links | Google Play listing |
