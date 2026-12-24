# Atelier Decor — AI Connect demo

A home-decor catalogue page with an AI shopping assistant, built with
[TensorPass AI Connect](https://github.com/tensorpass/aiconnect) by
[Syed Daim](https://portfolio.itsgreensolution.com) (WordPress & Shopify developer).

**Live demo:** https://syed1357.github.io/aiconnect-decor-demo/

## What it shows

- The AI Connect **Web Component** (`<aiconnect-chat variant="popup">`) dropped into a
  plain static page — one script tag from jsDelivr, no build step, no backend.
- The catalogue exposed to the visitor's model through the element's **`tools`
  property**, the static-site pattern from the AI Connect README:
  - `search_catalogue(query, max_price_usd)` — keyword search with an optional price cap
  - `get_product(name)` — full details and stock for one product
- A system prompt that makes the assistant search before recommending and only
  recommend products the tools return, with friendly tool labels in the UI
  ("Searching the catalogue").

Answers run on each visitor's own AI account through AI Wallet (or a web sign-in),
so the site holds no provider key and pays nothing per answer — exactly the model
a WordPress or Shopify store would use, with its real catalogue behind an MCP
server instead of the in-page array used here.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

Then click the chat button and ask, for example:

- "A lamp under $120 for a reading corner?"
- "A housewarming gift for someone who loves plants"
- "What pairs with the oak side table?"
- "Is the olive tree in stock?"

## Note on the site key

This demo ships without a TensorPass site key, so visitors answer through AI
Wallet or an OpenRouter sign-in. Adding `data-site-key="tpk_..."` to the script
tag (created at plan.tensorpass.app/sites) would also turn on free answers for
visitors with neither.

## Update — 24 Dec 2026

The demo is now a complete store page: hero, category filters, live search, price
sorting, product photos, stock indicators, a working cart drawer, and "Ask AI"
buttons. The assistant gained a third tool, `list_categories()`, beside
`search_catalogue` and `get_product`.

Note on free answers: without a TensorPass site key, visitors chat by connecting
their own AI account (AI Wallet, TensorPass app, or OpenRouter). Adding a site key
(`data-site-key="tpk_..."` on the script tag, created at
https://plan.tensorpass.app/sites) would also give visitors with no AI account
3 free answers per 24 hours.
