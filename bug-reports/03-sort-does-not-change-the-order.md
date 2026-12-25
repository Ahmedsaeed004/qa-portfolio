# 03 — Sorting does not change the order of the products

**Severity:** Medium
**Environment:** saucedemo.com · `problem_user` · Chrome (desktop)

## Steps to reproduce

1. Open https://www.saucedemo.com
2. Log in with username `problem_user` and password `secret_sauce`
3. Open the sort dropdown and choose **Price (low to high)**

## Actual result

The products do not rearrange; the list stays in the same order.

## Expected result

The products are sorted by price, from low to high.

## Why Medium

A customer who sorts by price is looking for the cheapest option. Nothing moves, so the sort silently fails and the customer has to hunt through the list by hand.
