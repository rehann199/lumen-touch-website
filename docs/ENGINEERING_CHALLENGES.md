# Engineering Challenges

Outcomes describe intended behaviour of the design; no metrics are claimed.

---

## 1. One codebase for app and site

**Problem**
A separate site drifts from the app's effects and wording.

**Engineering approach**
The website reuses the app's components and translations.

**Trade-offs**
Changes to shared parts have to work in both places.

**Outcome**
The preview matches the product.

---

## 2. Spam resistance without tracking

**Problem**
Public forms attract bots.

**Engineering approach**
A small sum puzzle guards the contact form.

**Trade-offs**
It stops casual bots, not a determined attacker.

**Outcome**
Fewer junk messages reach the inbox.

---

## 3. Server rendering for a content site

**Problem**
Legal and landing pages should load fast and be readable by crawlers.

**Engineering approach**
Pages are rendered on the server with TanStack Start.

**Trade-offs**
A server runtime is needed rather than static files only.

**Outcome**
Content is visible immediately.
