# SauceDemo — Manual Testing Project

Hi, I'm **Ahmed Orabi**, a software tester. This is my manual testing project on [SauceDemo](https://www.saucedemo.com/), the demo e-commerce site by Sauce Labs. I planned it, designed the test cases, executed them myself, and reported what I found — following the ISTQB CTFL way of working that I studied for my certification.

Everything is managed in **Jira** (project **SD**): https://aorabi110.atlassian.net/jira/software/projects/SD/boards/3

> "المشروع ده علّمني مبلّغش عن Bug من أول نظرة. أعمل Refresh وأجرّب تاني الأول — مرة كان هيطلع بلاغ غلط بسبب إن الصفحة بس ماتحدثتش."
> — Ahmed

## What I did

| Part | Count |
|---|---|
| SauceDemo test cases — Login, Products, Product Details, Cart, Checkout, Menu | 74 |
| General e-commerce test cases — Registration, Search & Filters, Payment, Order History, Wishlist, Reviews, CRUD | 30 |
| API test cases (Postman) | 15 |
| Bug reports | 9 |

## How I worked

I started by reading the site like a user first, then split it into modules and wrote down what *must* work no matter what: logging in, adding to cart, and paying. Those got my High priority cases. For each module I picked the design technique that actually fits it instead of using one technique everywhere:

- **Login & Checkout forms** → Equivalence Partitioning + Decision Tables, because they are all about valid/invalid input combinations.
- **Cart badge & order totals** → Boundary Value Analysis (0, 1 and 6 items) — and I calculated the expected money myself before testing: Backpack $29.99 + Bike Light $9.99 = $39.98, tax 8% = $3.20, total **$43.18**. The site matched.
- **Add/Remove buttons, cart lifecycle, menu** → State Transition Testing.
- **Weird inputs** (spaces-only password, symbols in the name fields) → Error Guessing, from things I have seen break real forms before.

## Execution — what actually happened

Running the cases with `standard_user` was almost boring: **36 out of 36 passed**, including all four sorting options and the full checkout flow.

The interesting part was `problem_user`. I went in expecting small glitches and found **9 defects**, two of them critical:

- Every product shows the same wrong image (a dog with a tennis ball — hard to miss once you see it).
- Add to Cart silently does nothing for 3 of the 6 products, and Remove does nothing on the products page.
- Sorting simply doesn't work.
- Clicking a product name opens a *different* product's page.
- Worst one: typing in the **Last Name** field at checkout wipes the First Name and never saves the last name, so this user **can never complete an order**. I filed it as Critical severity / Highest priority, and kept severity and priority separate in all my reports — they are not the same thing.

One small thing I learned the hard way during execution: after **Reset App State**, the item stayed visible on the cart page until I reloaded. If I had trusted the first look, I would have filed a false bug. Now I always re-check after a refresh before reporting.

## The API part

SauceDemo has no API — it is a front-end demo, even the login happens in the browser. So for API testing I used the free **Fake Store API**, which has the same modules (Auth, Products, Carts), and tested it with **Postman**: status codes (201 for a valid login, 401 for a wrong password), response bodies, CRUD operations, and JavaScript assertions with an environment variable for the token. The collection is in the `postman/` folder — import it and run it. I verified every status code live before writing it into a test case; I don't like writing expected results I haven't seen.

## The general e-commerce cases

Registration, real card payment, order history, wishlist and reviews don't exist in SauceDemo, so those 30 cases are **test design only** — I wrote them to show how I would test a full e-commerce site, and I marked them clearly in Jira (label `GeneralEcommerce`) instead of pretending I executed them.

## Files in this repo

- `SauceDemo-Test-Cases.xlsx` — all 119 cases organised by module, the 9 bug reports, my test summary and an RTM.
- `docs/Test-Plan.md` — the test plan (scope, approach, entry/exit criteria).
- `postman/` — Postman collection + environment.

## Tools & skills

Manual Testing · ISTQB CTFL test design · Jira · Postman (API testing) · Excel · Bug reporting · STLC · RoboTest AI (used as a review aid connected to my Jira — the cases here are my own design)
