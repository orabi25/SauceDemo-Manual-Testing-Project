# Test Plan — SauceDemo E-Commerce (Manual Testing Project)

**Author:** Ahmed Orabi — Software Tester
**Date:** 2026-11-30
**Test management:** Jira project **SD** — https://aorabi110.atlassian.net/jira/software/projects/SD/boards/3
**Standards:** ISTQB CTFL fundamentals (test process, test design techniques, defect management, entry/exit criteria)

---

## 1. Introduction
This test plan describes the manual testing of the SauceDemo e-commerce demo application (https://www.saucedemo.com/), executed as a portfolio project. It also covers two supporting scopes: general e-commerce test design for features the demo does not implement (registration, search, payment, order history, wishlist, reviews), and API testing with Postman against the Fake Store API, which mirrors the same e-commerce modules at API level (SauceDemo is a front-end-only demo and exposes no public API).

## 2. Test Items / Scope
**In scope (SauceDemo UI):** Login & authentication, Products/Inventory & sorting, Product Details, Cart, Checkout (Your Information, Overview, Complete), side Menu & navigation.
**Design-only scope (general e-commerce):** User Registration, Search & Filters, Payment (card/COD), Order History, Wishlist, Reviews, Profile CRUD — written as test-design artifacts because the current SauceDemo build has no such features.
**API scope (Postman / Fake Store API):** Auth login, Products CRUD, Carts — status codes verified live before the cases were finalized.

**Out of scope:** Performance, security penetration testing, cross-browser matrix beyond Chrome, and any automation (this is a manual testing project by design).

## 3. Test Approach — how I actually work
1. **I start from the requirements, not from the screens.** I split the app into modules (Login, Products, Details, Cart, Checkout, Menu) and asked: what is the one path that must never break? For an e-commerce site it is Login → Browse → Cart → Checkout → Order Complete. That path got my most detailed cases.
2. **I choose the technique per module.** Forms (Login, Checkout Information) are input-combination problems, so Equivalence Partitioning + Decision Tables. Numbers (badge counts 0/1/6, totals, password length) are Boundary Value problems. Buttons and the cart are state machines (Add ↔ Remove, empty → filled → cleared), so State Transition. And Error Guessing for the inputs experience tells me break things — a password of spaces, symbols in a name field.
3. **Priority follows risk, not effort.** Checkout, login and money calculations are High. If the total is wrong by a cent, the business loses trust; if a menu animation is odd, nobody does.
4. **Severity is not priority.** The wrong product images look terrible (Major), but the Last Name defect is Critical *and* Highest priority because it blocks 100% of orders for that user. I keep the two separate in every report.
5. **I compute expected results before I execute.** Every total in this plan was calculated by hand first (Backpack $29.99 + Bike Light $9.99 = $39.98; tax 8% = $3.20; total $43.18) — testing against my own numbers, not against whatever the screen shows me.

## 4. Entry / Exit Criteria
**Entry:** SauceDemo reachable; test users available (standard_user, locked_out_user, problem_user — password secret_sauce); test cases reviewed and present in Jira.
**Exit:** All High-priority SauceDemo cases executed; all found defects logged in Jira with steps, expected vs actual, severity and priority; test summary produced. (Met for this run — see Test Summary. Two Critical defects under problem_user, BUG_08/BUG_09, remain open by design: SauceDemo is a third-party demo, so defects are reported, not fixed.)

## 5. Test Deliverables
- Test cases in Jira (119): 74 SauceDemo UI, 30 General E-Commerce, 15 API — organized by module labels and TC_/GEN_/API_ naming.
- Bug reports in Jira (9) from a real execution run.
- This Test Plan.
- Test Summary & RTM (in `SauceDemo-Test-Cases.xlsx`).
- Postman collection + environment (`postman/` folder) for the API part.
- RoboTest AI Suite was set up and connected to this Jira project and used as a supporting review tool (ISTQB-aligned generation/review) alongside the manually designed cases.

## 6. Test Execution Summary (2026-11-30)
- standard_user: 36 cases executed — **all passed** (login & error messages, all 4 sorting options, cart operations, checkout totals $39.98/$3.20/$43.18, order completion, reset app state).
- problem_user (exploratory + targeted checks): **9 defects found**, including wrong product images, Add/Remove failures for specific products, broken sorting, wrong details-page links, and a Critical checkout-blocking Last Name field defect.
- API: Fake Store API endpoints called live; login 201/401, products GET 200 / POST 201 / DELETE 200, carts GET 200 — matching the expected results written in the API test cases.

## 7. Execution notes & lessons learned (from the 2026-11-30 run)
- **Re-check after refresh before filing a bug.** After Reset App State, the removed item stayed on screen until I reloaded the cart page. First look said "defect"; the reload said "rendering lag". I now refresh and retry before I report anything.
- **problem_user is worse than he looks.** I expected cosmetic issues. Instead: 3 products cannot be added at all, sorting is dead, product links open the wrong items, and checkout is fully blocked by the Last Name field. Exploratory time on "secondary" users paid off more than another pass on the happy path would have.
- **Defects cluster.** The broken Add buttons, dead Remove buttons and wrong links are probably one area of the code. When I find one defect in a module, I now probe its neighbours before moving on — that is how BUG_02 to BUG_07 were found in one session.
- **Write the expected result before you click.** Having $43.18 written down before opening the Overview page made the check instant and unambiguous.

## 8. Risks & Assumptions
- SauceDemo is a public demo; behaviour of problem_user/error users is intentionally defective — defects against them are documented as findings, not blockers for the standard-user scope.
- Free-tier AI tooling quotas (RoboTest/Gemini) may delay AI-assisted review; the manual test design does not depend on it.
