# 01 — "Add to cart" does not work for some products

**Severity:** High
**Environment:** saucedemo.com · `problem_user` · Chrome (desktop)

## Steps to reproduce

1. Open https://www.saucedemo.com
2. Log in with username `problem_user` and password `secret_sauce`
3. On the products page, click **Add to cart** on a product

## Actual result

The product is not added to the cart. The cart counter does not change and no message is shown.

## Expected result

The product is added to the cart and the cart counter increases by one.

## Why High

This is the buying path. The customer presses the button that is supposed to put the item in the basket, nothing happens, and the order is lost with no explanation.
