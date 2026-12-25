# Manual QA practice — SauceDemo bug reports

Three bug reports written while practising manual functional testing on [saucedemo.com](https://www.saucedemo.com), the demo e-commerce site Sauce Labs publishes for testing practice. The account used is `problem_user`, the login Sauce Labs seeds with known defects, so every bug here is real and reproducible.

**Read them as a page:** https://ahmed-elsaeed.pages.dev/reports.html

## The three bugs

| # | Bug | Severity | Report |
|---|---|---|---|
| 01 | "Add to cart" does not work for some products — the item is never added and the cart counter stays the same | High | [bug-reports/01-add-to-cart-not-working.md](bug-reports/01-add-to-cart-not-working.md) |
| 02 | Every product shows the same picture of a dog holding a ball instead of its own image | Medium | [bug-reports/02-all-products-show-the-same-image.md](bug-reports/02-all-products-show-the-same-image.md) |
| 03 | Sorting does nothing — choosing "Price (low to high)" leaves the products in the same order | Medium | [bug-reports/03-sort-does-not-change-the-order.md](bug-reports/03-sort-does-not-change-the-order.md) |

## How each report is written

Every report has the same parts, in the order a developer needs them:

- **Title** — one line that names the broken thing
- **Environment** — site, account, browser
- **Steps to reproduce** — numbered, starting from the login so anyone can follow them
- **Actual result** — what happened
- **Expected result** — what should have happened
- **Severity** — set by how much it costs the customer, not by how odd the bug looks

Severity in these three follows customer impact: a broken add-to-cart button loses orders, so it is High; a wrong product image or a sort that does nothing annoys the customer but still lets them buy, so both are Medium.

## What this shows

- Functional testing of a real flow: login, browse, add to cart, sort
- Reproducing a bug before reporting it, so the report holds up when someone else follows the steps
- Writing for the person who has to fix it: no opinions, just what to do and what happened
- Choosing severity by impact

## Notes

- saucedemo.com is a public practice site. There is no client data anywhere in this repository, and no client work is represented by it.
- The reports were written as a practice exercise, not for a paying client.
