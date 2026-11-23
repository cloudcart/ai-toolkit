---
name: cloudcart-nitrogen-affinity
description: "Build Nitrogen Affinity into a CloudCart headless storefront: personalisation from the visitor's own browser. The signals (views, cart adds, option choices, filters, searches) are kept in the visitor's localStorage; from them come a \"Recommended for you\" block, the visitor's \"New\", the cart's suggestions, personal blocks on the empty search, the 404 and the empty cart, categories, brands and filter values ordered by interest, the visitor's size or colour chosen on the product page and on cards, and a debug overlay that says why each item is where it is. Builds on the cloudcart-nitrogen skill, which stays the rulebook for everything else in the storefront. Covers Nitrogen 2.4.5. In Bulgarian: персонализация, препоръки за посетителя, препоръчани за вас, афинити, лични препоръки, твоят размер, подредба по интерес."
when_to_use: "When a Nitrogen storefront (`@cloudcart/nitrogen` in package.json) should show the visitor personal products or order its categories, brands, filters or variants for them; when a block says \"For you\", \"Recommended for you\" or \"You may also like\" for this visitor; when a page uses `useAffinityProducts`, `useAffinityOrder`, `useAffinityChoice`, `useAffinityFacetOrder`, `useOrderByInterest`, `AffinityWhy` or `?nitrogen-affinity=1`; when designing or changing a storefront's home, product page, cart, listings or empty pages, to propose personal blocks there; and when reviewing or debugging such a block. Load `cloudcart-nitrogen` too: this skill only adds Affinity. Transliterated Bulgarian also matches: personalizacia, preporaki, preporachani za vas, afiniti, tvoyat razmer."
compatibility: Claude Code, Claude Desktop, Cursor, OpenAI Codex, Gemini CLI, VS Code Copilot
maintainer: CloudCart
metadata:
  author: CloudCart
  version: "0.1.0"
  nitrogen: "2.4.5"
---

# Nitrogen Affinity: personalisation in the visitor's browser

This skill covers **Nitrogen 2.4.5**: `@cloudcart/nitrogen` and `@cloudcart/nitrogen-react` 2.4.5 and later 2.4.x. It builds on the `cloudcart-nitrogen` skill: its stages, its GraphQL rules, its caching and its review still apply to every line written here. This skill adds only what Affinity needs.

## 0. Which Nitrogen

Read `version` in `node_modules/@cloudcart/nitrogen/package.json`.

- **2.4.5 and later 2.4.x:** this skill applies as written.
- **2.4.4 and older:** Affinity is not there: none of the names below is exported. Moving to `^2.4.5` (both packages, and `@cloudcart/nitrogen-codegen`) removes no export: propose it to the user, and build nothing of this skill until they agree.
- **Another major or minor version:** tell the user this skill may lag that release. The installed packages' `EXPORTS.md`, `README.md` and `src/affinity/README.md` (Affinity's full rules, every action and every number) describe the installed version: where they differ from this skill, follow them.

## Why Affinity suits an online store

- **What it can bring the merchant:** larger orders (the cart's suggestions), more sales from the same visits (their products, categories, filters and sizes first) and empty pages that sell. No uplift has been measured: never promise a figure. How to see what a project has, what fits each page and how to propose it: `cloudcart-nitrogen`, "Affinity: see it, propose it".
- **Personal blocks without a server-side profile.** What the visitor did is kept in their own browser (`localStorage`). No account, no cookie that names them and no profile on a server is needed for "For you" to work on the first visit.
- **Affinity sends no tracking of its own.** It listens to the analytics events the storefront already publishes, and building the profile sends nothing anywhere. A personal list leaves the browser only as the filters of one product request: category ids, brand names or handles, a price range, "in stock"; the overlay, while a developer has it on, asks the API for the names of the ids it shows. What is kept: global ids, option values' labels, brand names, prices and search terms — never a name, an e-mail or an address. `clearAffinity()` forgets it all. Nitrogen's `Analytics.Provider` feeds Affinity and follows its `canTrack()`; `affinity={false}` on the provider turns Affinity off.
- **Shared pages stay shared.** The server renders the same page for every visitor, so the page cache and the API cache keep working. Every Affinity hook gives the store's own on the server and while the page hydrates, and the visitor's once, after. Personalisation is a layer the browser adds on top of a cached page.
- **The catalogue answers, not a model.** The lists are the API's own `products` with filters; the order is a fixed, explainable rule; the overlay says why each product is where it is.

## The mental model

```
events the storefront already publishes ──► Analytics.Provider ──► signals in localStorage
                                                                        │
                    visitorProfile(): categories, brands, option values, price ranges, each top / high / low
                                                                        │
     useAffinityProducts ──► affinityLists(): up to 4 filtered lists ──► affinityListVariables()
                                                                        │  (POST, once per page)
                     the storefront's route ──► affinityListVariablesFrom() ──► one GraphQL document, an alias a list
                                                                        │
                pickAffinityProducts(): each product once, without seen / bought / in the cart, ranked by affinityMatch
                                                                        │
                                       rendered after hydration; nothing for a visitor the browser does not know
```

**The ranking rule** (`affinityMatch`, used by `pickAffinityProducts` and `rankByAffinity`): a product matching the visitor's **category + brand + price** first, then **category + brand**, **category + price**, **category**, **brand + price**, **brand**, **price**. Within a group, the stronger category and brand first (strong 3, medium 2, weak 1, summed), then products with the visitor's medium or strong size or colour in stock, then the lists' order. The price is the visitor's range for the product's category widened by 30 % at both ends (`PRICE_WIDENING`), else their whole range ±30 %; on a product page, that product's own price ±30 % (`priceAround`).

**Strength:** a value with fewer than 8 points over time (`HIGH_LEVEL_POINTS`) is `low`; from 8 points the strongest of its kind is `top` and the others `high`. `strengthOf` maps them to strong (`top`), medium (`high`) and weak (`low`). Only medium and strong values choose a variant, mark a filter value or mark "your size"; weak ones still fill the last list ("every category met") and count in the order. Points per action, decay and visits are in the package's `src/affinity/README.md` (a product view 3, a filter or option choice 8, a cart add 20, a purchase 30; halved every 14 days).

## Build it in this order

The starter (`cloudcart/nitro-starter`) is the worked example of every step; open its file beside each step.

1. **Signals.** Keep `<Analytics.Provider>` in the root as the starter has it: it records Affinity by itself. Your part is the data the views carry — `signal: signalProductOf(…)` on the product view, `ancestors`, `filters` and `sort` on listing views, `data-nitrogen-product` on every card — plus the customer-signals route for a signed-in customer. → `references/signals.md`
2. **The resource route.** One `POST` action (the starter's `app/routes/affinity-products.tsx`) that reads the body with `affinityListVariablesFrom()`, runs one document with an aliased `products` list per slot, and answers `Cache-Control: private, no-store`. Plus the small client helpers in `app/lib/affinity.ts` (`askForYou`, `describeProductItem`). → `references/blocks.md`
3. **A "For you" block.** `useAffinityProducts` + `pickAffinityProducts`, placeholders while pending, nothing when `none` (`app/components/ForYou.tsx`). → `references/blocks.md`
4. **The home page.** One request for "For you" and the visitor's "New" together; the merchant's "Featured" only when "For you" shows nothing (`forYouShown`). → `references/blocks.md`
5. **Ordering by interest.** Category and brand tiles (`useOrderByInterest`), filter values (`useAffinityFacetOrder`), lists shared by every visitor such as "You may also like" (`useAffinityOrder`). → `references/ordering.md`
6. **The visitor's variant.** The product page opens on the variant with their size or colour (`useAffinityChoice`), and cards show their colour and a "your size" badge (`useAffinityInput` + `visitorOptionValues`). → `references/ordering.md`
7. **The cart and the empty states.** The cart's suggestions from its categories and brands (`cart` option), and "For you" on the empty cart, an empty search, the 404, the account and an empty wishlist. → `references/blocks.md`
8. **Recently viewed.** `useAffinity().viewedProductIds`, loaded as the section nears the screen. → `references/blocks.md`
9. **The overlay and the labels.** `?nitrogen-affinity=1`; `AffinityWhyProvider` around every block Affinity filled or ordered, `AffinityWhy` on each item. → `references/overlay.md`

## Rules

- **Personal parts render only after hydration.** The server renders the shared page; a route that shows a personal block keeps `handle = SHARED_PAGE` and nothing of the visitor's in its loader. Never read `localStorage`, `visitorProfile()` or `affinityListsInput()` during render or in a loader: use the hooks, which give the store's own until the page has hydrated. A personal block that appears after hydration either reserves its space (the starter's `ProductGridPlaceholder` while `state === 'pending'`) or sits where it moves nothing (the "your size" badge lies over the card's picture).
- **Never put the visitor's interests in a URL.** The lists' filters are posted in the request body, never sent as query parameters: an address is logged, cached, shared and sent as a referrer. The route answers `private, no-store`.
- **One request per page.** All the personal lists of a page come from one `useAffinityProducts` call and one route request: the home page asks "For you" and "New" in the same document (`newest: true`). Two blocks on one page share the hook's result; never one request per block or per list.
- **Leave out what the visitor has.** `pickAffinityProducts(…, {leaveOut, first})` with the hook's `leaveOut` drops products viewed, bought or taken out of the cart, and, for a block given `cart`, the cart's own; `mergeAffinityLists` does the same for "New". Never show a product the visitor is looking at or has in the cart as a suggestion.
- **Ask only what the cards render.** The route's document spreads the card's own fragment and adds only `collections(first: 5) { nodes { id } }` (the ranking reads each product's categories) — nothing "for later". A shared list ordered by `useAffinityOrder` asks its products' categories the same way.
- **Mind the API's limits.** The API refuses a document deeper than 10 levels or with a complexity over 1000. The route's document has up to 8 aliased lists of `$first` products (at most 24, `AFFINITY_LIST_LIMITS.first`): check it with every slot on and the largest `first` it allows, and keep the card's fragment small. A refused document makes the route answer an error and the block show nothing.
- **Never re-implement Affinity.** Do not call `recordSignal`, `recordListingView` or the other `record…` functions from a page that has `Analytics.Provider`: each would count twice. Do not select a variant for the visitor any other way than `useAffinityChoice`: it notes the choice as Affinity's (`chooseForVisitor`), so it never counts as theirs. Do not compute your own ranking, price range or strength: use the exports.
- **Functions passed to the hooks are stable.** `describe` (`useAffinityOrder`), `filterOf` (`useAffinityFacetOrder`) and `idOf` (`useOrderByInterest`) are module-level functions, not inline arrows, or the hooks recompute on every render.
- **Validate every document** as `cloudcart-nitrogen` says (the storefront MCP's `validate_graphql_codeblocks`, then `npm run codegen`). The MCP's schema can lag a release: when it refuses a field that the installed `node_modules/@cloudcart/nitrogen/dist/storefront.schema.graphql` has, say so in your report rather than dropping the field silently.

## How to verify

Report what you checked, with what you saw; if you could not open a browser, say that the blocks are not verified in one.

1. **A new visitor:** a private window, or the overlay's "Clear" (pressed twice). The home shows the merchant's "Featured" and no "For you"; tiles and filters keep the store's order; the product page opens its default variant; the network panel shows **no** `POST` to the resource route (the hook asks nothing while the browser knows no category or brand).
2. **A visitor with signals:** view a few products of one category and brand, choose a size, add one to the cart. Reload the home: "For you" appears under the hero, "Featured" is gone, and the network panel shows **one** `POST` to the route with the filters in its body and none in its address; its answer carries `Cache-Control: private, no-store`. None of the products just viewed is among them.
3. **The page source** (view-source, or the HTML response) of a shared page has no personal block, the same for both visitors; on the deployed storefront the second load is still a page-cache `HIT`.
4. **The overlay:** open any page with `?nitrogen-affinity=1`. Every product in a personal or reordered block says why (how many of category, brand and price it matches, ✓ and ✗), tiles say their place and points, filter groups their rule, the chosen variant the values that chose it. `?nitrogen-affinity=0` hides it. → `references/overlay.md`
5. **The labels' code is lazy:** with the overlay off, the network panel loads no chunk of the labels (in a dev server, `AffinityWhyLabel` and the `affinity/why` entry); they load only once it is on.
6. **390 px:** at a phone's width, the personal blocks appear after hydration without pushing what the visitor is reading (the placeholders hold the place), the "your size" badge sits over the picture, and the overlay's labels wrap inside their card.
7. **`npm run check`** passes (codegen, typecheck, lint, build, tests).

## Common mistakes

- A personal block rendered from a loader: the page cache renders a shared page without the visitor's cookies, so the block is either the same for everyone or makes the page private for every visitor. Personalise in the browser only.
- The filters sent as `?f1=…` to a `GET` loader: the visitor's interests in logs and caches, and a cache key per visitor. Post them.
- One `useAffinityProducts` per block on the home: two requests where one does. Pass the one result to both blocks.
- "For you" and "Featured" both on the home, showing much the same products: use `forYouShown`.
- A route that forwards the posted variables to the API as they came: always pass them through `affinityListVariablesFrom()`, which keeps only Affinity's filter kinds and caps them.
- The route document without `collections(first: 5) { nodes { id } }`: every product then matches no category and the ranking falls to brand and price.
- A product query without `options { name optionValues { id name } }` (or the views without `signal`): option choices are never learnt, so "your size" and the visitor's variant never appear.
- Cards without `data-nitrogen-product`: products passed over are never counted.
- `AffinityWhy` without `AffinityWhyProvider` around the block: a product's label needs the block's input and shows nothing outside one.
- Showing the overlay, or `AffinityWhy`, to shoppers as a feature: it is the developer's and the merchant's tool, in the overlay's own look; the store's design never depends on it.

## References

- `references/signals.md` — how the signals are fed, what each page must pass, the signed-in customer's products, what is stored where.
- `references/blocks.md` — the resource route, the client helpers, "For you", the home page, the cart, the empty states, recently viewed.
- `references/ordering.md` — tiles, filter values and shared lists in the visitor's order; the visitor's variant on the product page and the cards.
- `references/overlay.md` — the overlay, `AffinityWhy` in its four forms, `AffinityWhyTip`, and checking it.
