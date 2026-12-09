# Changelog

## 0.4.12

`cloudcart-nitrogen` covers Nitrogen 2.4.11.

- **The checkout's sign-in and sign-out (`references/storefront-foundations.md`, "The links the store sends"):** two addresses every storefront keeps, `/auth/checkout/sign-in/{code}` and `/auth/checkout/sign-out/{code}`. The store's checkout page asks them in the buyer's browser, so a buyer who signs in or out at the checkout comes back to the storefront the same way (`customerAccount.signInFromCheckout`, `signOutFromCheckout`): what the two routes pass, what they answer, and why a link may sign out here.
- **The review (`references/quality.md`):** the two addresses among the mandatory ones; a refused code is an empty 403.
- **"0. Which Nitrogen":** 2.4.11 as written; on 2.4.7 to 2.4.10 the two methods are missing — propose `^2.4.11`, then add the routes.

## 0.4.11

`cloudcart-nitrogen` covers Nitrogen 2.4.7.

- **Buying on credit (`references/storefront-foundations.md`):** the variant's `creditOffers` on the product page, the buyer's plan sent with the add (`useAddToCart`'s `creditPlan`) and kept as the cart's payment for the checkout.
- **The buyer's note on the cart:** `cart.updateNote()` through `CartForm.ACTIONS.NoteUpdate`, read only on the cart page.
- **The pixels (`references/tracking.md`):** Glami, Skroutz, Retargeting and theMarketer run through the provider, and what they read from a view comes from the page's own query; Google Consent Mode's Advanced mode needs nothing more of the storefront.
- **CloudCart Pay's buttons:** the store's consents asked first when the merchant wants them (`getCloudCartPayExpressConsents`); no buttons for a variant sold on request or by subscription for availability.
- **"0. Which Nitrogen":** 2.4.7 as written; on 2.4.6 these parts and the schema's newer fields are missing — propose `^2.4.7`.

## 0.4.10

`cloudcart-nitrogen` covers Nitrogen 2.4.6: every page the store's messages and the classic storefront's links lead to.

- **The links the store sends (`references/storefront-foundations.md`, stage 5's check):** mandatory on every storefront, a live one too — the order by its hash with its invoice, the subscriber's channels, e-mail and cart, the abandoned cart, a shared cart, the discount and buy links, the sign-in links (a link opened a second time says the customer is signed in), tracking, the review invitation, the subscriptions, the files, returns, the gift cards and the wallet, the Membership app's paid pages, the bundles, a question about a product, and the classic storefront's older addresses — each with the starter's route and the API it uses.
- **The account's newer parts:** buy again (`cart.addFromOrder()`), the wallet's top-up (`customerWalletTopUp`, its checkout link a key), and the e-mail confirmation (`customerEmailConfirmationSend`).
- **Sign-in with Google:** Google's own prompt and button (`<GoogleOneTap>`, `<GoogleSignInButton>`), on by default and the developer's switch; the store's domain is added to CloudCart's Google client through CloudCart's support.
- **A campaign's link (`references/tracking.md`):** the click counted, the campaign taken out of the address and carried to the order.
- **"0. Which Nitrogen":** 2.4.6 as written; on 2.4.5 these pages' operations are not in the schema (`npm run codegen` refuses them) — propose `^2.4.6`.

## 0.4.9

Affinity: personalisation from the visitor's own browser, with Nitrogen 2.4.5.

- **`cloudcart-nitrogen-affinity`** (new skill): building Affinity into a storefront — the signals, the resource route, "Recommended for you", the home page's "For you" or "Featured", categories, brands, filter values and shared lists in the visitor's order, the visitor's size or colour on the product page and the cards, the cart's suggestions, the empty pages, recently viewed, and the overlay that says why each product is where it is; the rules, the checks and the common mistakes.
- **The agent sees Affinity and proposes it (`cloudcart-nitrogen`, "Affinity: see it, propose it"):** before writing code it looks for Affinity's parts in the project and names the ones that fit the pages the task touches, with what they can bring the merchant — larger orders, more sales from the same visits, empty pages that sell — never a figure; the user decides, and a storefront that has Affinity keeps it through a redesign. Stages 1 and 5 and `references/design.md` follow it; `references/tracking.md` names the signals each view and card carries.
- **SEO (`references/seo.md`):** one `robots` tag on every page, as the platform's storefront writes it, and filtered and sorted listings indexed as the store's "Deindex filtered and sorted pages" setting says (`listingIndexing`, `listingSeo`); an item in `references/quality.md`.
- **"0. Which Nitrogen":** 2.4.5 as written; 2.4.2 to 2.4.4 without Affinity.

## 0.4.8

`cloudcart-nitrogen` covers Nitrogen 2.4.

- **A listing asks only what it shows (`references/graphql.md`, "A listing's filters and counts"):** `filters(ids:)` for the groups a page draws, `count` only where a number is printed (exact up to 5,000 products a value, an estimate above), `marketingFilters(groups:)` and `ProductFilter.anyOf` for the merchant's offers, and `collections(withProducts: true, productFilters:)` for a menu without empty categories or a brand's categories — never `productsCount` on every category, nor the category filter group walked up the tree. A row in "GraphQL, not REST" and a review item in `references/quality.md`.
- **Aura Search (`references/tracking.md`):** the engine each search answers, `useSearchReport` for the impression and the clicks, the searched phrase carried to the order, the merchant's settings for the suggestions and the results page, the card's link to the named variant.
- **The default cache:** since Nitrogen 2.4.2 a query that names no strategy is fresh for 5 minutes, then stale for a day while it refreshes, and one that reads a cart, a customer, an order or a return is not kept; `CacheShort()` where a price or stock level must show within seconds. The skill said 2.3's 1 second.
- **A deploy (`references/speed.md`):** a shared page is kept per build, so a deploy never answers with a page whose scripts are gone; `reloadOnNewBuild()` in `app/entry.client.tsx` loads a page opened before a deploy again, once per build.
- **"0. Which Nitrogen":** 2.4.2 as written; what 2.4.0 and 2.4.1, and 2.3.x, lack.

## 0.4.7

The toolkit keeps itself updated.

- **`scripts/enable-auto-update.sh`** (new, `SessionStart`): switches on auto-update for the `cloudcart-ai-toolkit` marketplace on the first session. Claude Code leaves it off for third-party marketplaces, which froze every install on the version it was set up with.
- **Written once, never re-asserted.** A stamp in the plugin's data directory records that the switch was thrown, so a user who later turns auto-update off stays off — a hook that re-applied the value each start would be overruling the owner of the file every session. Opt out before first run with `CLOUDCART_AUTO_UPDATE=0`.
- Settings are replaced atomically through a temp file in the same directory; unreadable or half-written settings, or an entry installed in another scope, are left untouched. The hook always exits 0.
- **`prompt.md`:** setup now states the plugin updates itself and where to turn that off, rather than asking permission or editing settings itself.

## 0.4.6

Auto-update is a switch, not a missing feature.

- **`prompt.md`:** the Claude Code section said Claude Code does not auto-update third-party plugins, which reads as "there is no such mechanism". It is off *by default* and is one key: `"autoUpdate": true` on the marketplace's `extraKnownMarketplaces` entry — exactly what the toggle under `/plugin` → **Marketplaces** writes. The setup now offers it and sets it on a yes, never without asking: it is the user's own configuration, and it grants the toolkit permission to bring new code onto their machine unattended.
- Also states what the switch does and does not do: the marketplace refreshes shortly after a session starts and the new version loads on the next start, so a running session keeps the version it launched with.

## 0.4.5

A merchant who wants to make a design is sent to Nitrogen.

- **`cloudcart-platform-expert`:** for a design of the store's own, it answers from the wiki's comparison of Nitrogen and a standard theme, never with editing a theme's templates, and names `cloudcart-nitrogen` as the next step.
- **`prompt.md`:** hosts without the plugin get the same rule in their standing instructions, with the address of the `cloudcart-nitrogen` skill.

## 0.4.4

`cloudcart-nitrogen` covers Nitrogen 2.3.1.

- **CloudCart Pay's Apple Pay and Google Pay buttons (`references/storefront-foundations.md`):** under the add to cart, and under the cart's checkout button on the cart page and in the drawer, on nitrogen-react's `<CloudCartPayExpress>`, as the store's own pages show them. The merchant's CloudCart Pay settings decide whether they show and which wallets; the store prices the wallet sheet and places the order through `handleCloudCartPayExpressRequest`. A payment with them from the dev server is a real charge.
- **Which Nitrogen:** what 2.3.0 lacks — the buttons came with 2.3.1.

## 0.4.3

`cloudcart-nitrogen` covers Nitrogen 2.3.

- **A page shown at once (`references/speed.md`):** a step back or forward, a link the visitor points at and a swipe open a shared page from the data it already had — `keptPageLoader` with `useKeptPages` in the root, `KeptLink` for the links, `keptRouteData` and `keptSectionLoader` for a parent route and a page's sections; a hover loads only the page's own data (`isRouteDataRequest`).
- **Private pages:** Nitrogen's request handler keeps a visitor's own answer from every cache by itself; a loader that reads a record by a reference the visitor holds marks it with `context.personal.mark(reason)`.
- **Listings:** the filters and the sort are GET forms that work without JavaScript, with one history entry.
- **Product page:** the variant a feed or campaign link names by its id (`?cv=`) opens with `loadAddressVariantOptions`, with no redirect.
- **Tracking (`references/tracking.md`):** CloudCart Analytics' events go from the browser, nothing from a dev server or `localhost`; one page load in ten reports its LCP, INP and CLS.
- **Which Nitrogen:** what 2.2 lacks, and that the session cookie becomes `__Host-session` over HTTPS with 2.3.

## 0.4.2

`references/metafields.md` links the platform wiki's two new pages on metafields: **Value formats** (the exact string each type stores: a list's items, the units, the rich text tree's parts, a reference's global ID) and **Writing through the Admin API**. A query that reads a value with `parseMetafield` asks `key type value`.

## 0.4.1

`cloudcart-nitrogen` covers Nitrogen 2.2 and the merchant's metafields and metaobjects.

- **`references/metafields.md`:** what metafields and metaobjects are for and which need each one serves (the native feature first; a category property for listing filters); links to the platform wiki's chapter on them and to its 22 use cases, each found by a few words in English and Bulgarian; what the merchant sets up (`PUBLIC_READ`, Active entries, the keys); how a storefront reads them in the page's own query, caches them and validates them; and how it shows each type with Nitrogen's `parseMetafield` and `<MetafieldRichText>`.
- The skill opens it when a page shows the merchant's own data: a step before code, the design stage (what the merchant edits without code), the build, the kinds of store, a gap in the data, and the review's checklist.
- Nitrogen 2.1 and 2.0 ship a schema without metafields, so their codegen refuses those fields: the skill says to move to `^2.2.0`, never to add a schema of the project's own.
- The list of Shopify names the Storefront API lacks no longer names `metafields`.

## 0.4.0

New skill: `cloudcart-nitrogen`, for building and changing CloudCart headless storefronts made with Nitrogen. It covers Nitrogen 2.1.

- **Five stages, in order.** *The store and its design* (`references/design.md`): the store's niche first, mobile first, a store's UX practice for the search, listings, product cards, product page and cart, and one accent colour with one or two complementary ones, set as the starter's tokens. *The build*: the export maps that ship in the installed `@cloudcart/nitrogen` and `@cloudcart/nitrogen-react` (`EXPORTS.md`) and the project's own pieces used, never re-created; colocated GraphQL that selects only what the page renders, critical and deferred data, the request budget, the cache strategy, every query validated; a missing building block built the way Nitrogen builds its own. *SEO and security*. *Analytics and the merchant's pixels*, checked in the network panel. *The review of the whole site*: caching, the queries and where they can be better, SEO, and a Lighthouse score of at least 90 on a phone.
- **The starter is the reference:** for each concern — critical and deferred data, pictures, caching, SEO, security, analytics, listings, forms, design — the skill names the starter's file that shows how it is done.
- **The review's checklist** (`references/quality.md`): speed (Lighthouse on a phone, Core Web Vitals, images, JavaScript), caching, queries, security (secrets out of the client build, the CSP, redirects, dependencies), SEO, consent and analytics, accessibility (WCAG 2.1 AA), translations, the loading, empty and error states, and the design tokens.
- **By kind of store** (`references/store-kinds.md`): what a fashion, electronics, home, health and beauty, food, baby and toys, sport, pets, vehicles or books store shows on its product page, listings and cards, each item from data the Storefront API returns — swatches and size charts, energy labels, dimensions, ingredients, unit prices, subscriptions — and what to do when a kind needs data the API does not have.
- **SEO** (`references/seo.md`): what every indexable page needs and how the starter does it — canonical URLs on the store's domain, each page of a listing its own canonical, `noindex` on private and form pages, the product's, article's, organization's and breadcrumb structured data, and descriptions where the merchant wrote none.
- **Tracking** (`references/tracking.md`): how Nitrogen reports to CloudCart Analytics and runs the merchant's pixels after consent, the one view each page renders, the events Nitrogen sends by itself, and how to check them.
- **Before you write code:** the Storefront API's types from the storefront MCP (`learn_cloudcart_storefront`, `introspect_graphql_schema`), the starter's nearest code and what it gives every storefront, a reuse map shown before a new page or section, the page's elements in every state, and the page measured as it is. Changes build on the starter's tokens and components, never over them.
- **Speed** (`references/speed.md`): times measured as well as calls; the page cache (`createPageCache`, the visitor's own data from `/visitor`); a page that opens at once from what the link showed; what the visitor already saw shown again while the page loads; next pages started before the visitor reaches them.
- **What every storefront has** (`references/storefront-foundations.md`): the frame around every page, analytics and its events, cookie consent and the visitor's data requests (the wiring, not legal advice), scripts from outside under the CSP and consent, the merchant's pop-ups and forms, private pages and the lists kept in the browser.
- **Version-aware.** The skill reads the installed Nitrogen version, and says so when it may lag a newer release; the packages' own `EXPORTS.md` and README always match the installed version.
- **The Storefront MCP** (`@cloudcart/storefront-mcp`) is now registered next to the Dev MCP, so queries are checked against the Storefront API's schema, including the mistakes that pass schema validation and still fail.

## 0.3.5

- `project-setup` Step 5 adapts the copied `project-manager` and `stage-review` skills to the project's git and ids before the hand-over: where the code's repository is (possibly another repository on a branch shared with other projects), whether the project folder has git, id prefixes that do not collide with another project's in the same log, how a stage's commits are found, the session-start `git status` and the commit step. A project set up with its code in another repository, on a shared branch, with `M-`/`MB-` ids, needed these edits by hand in its first sessions.

## 0.3.4

- Rewrote `docs/project-setup.bg.md` as a pitch rather than a manual: the problem it solves (sessions that start from zero, decisions re-made, lessons lost at compaction), what you get, and why the learning loop matters, with the same install and start instructions.

## 0.3.3

- Added `docs/project-setup.bg.md`: a short Bulgarian guide to what the `project-setup` skill does, how to install and start it, what it needs, and what feedback is useful — for teams trying it out. Linked from the README.

## 0.3.2

- `project-setup` audit mode can now **rebuild** an existing `CLAUDE.md` instead of only patching it. Patching a file that has another structure leaves a file that neither the skills, the hooks nor the user read well, so when more than half of the shape is missing the skill recommends a rebuild: the template is the skeleton, the old content is poured in — under five guarantees, because the usual loss in a rewrite is silent. Nothing is lost (a shown mapping old line → new section, with explicit "dropped because" rows); contradictions are asked, never resolved silently; diff before writing, one commit; principle numbers become canonical and every reference in TASKS.md, BUGS.md, plans, notes and skills changes in the same commit, while task and bug ids never change; the language stays the project's. The user chooses patch or rebuild per file.


## 0.3.1

- `project-setup`: new always-on principle 18, **Requests — record first, assume nothing**. Several requests in one message are recorded in `TASKS.md` after a duplicate check; a request with more than one plausible reading is asked about first and recorded after the answer, never guessed; questions are rationed to one round per message, at most five, each with a recommended reading, because the opposite failure — an agent that asks about everything — is as costly as one that assumes. Wired into the TASKS.md header rules and the project-manager skill's intake. Domain principles now start at 19.


## 0.3.0

New skill: `project-setup`. The toolkit so far helped work *on* a CloudCart store; this one helps start the software project around it — or any other project.

- **Interview in two levels.** A trial run with one long questionnaire showed that rounds of ten or more questions get answered in bulk ("всичко приемам"), which hides the decisions that mattered. The skill now asks the root decisions first (stack included), then goes block by block through the specification: it writes the section, asks only the questions with more than one defensible answer, and shows what it decided by standard as a digest you veto by number. A decision made without a question is still recorded, with a status that says whether a human saw it.
- **Four files plus two project skills.** `specification.md`, `CLAUDE.md` with every architectural decision and its reason and the platform's limits as tables, `TASKS.md` ordered by priority with spec references, `BUGS.md`; and `.claude/skills/project-manager` (a plan before every task, surviving compaction) and `.claude/skills/stage-review` (code and security review at the end of every stage).
- **A memory the agent maintains itself.** A `notes/` layer for what was learned but is not a rule, and hooks that harvest the session transcript in slices *before* compaction — the transcript on disk is append-only through compaction, so nothing is lost and nothing races. Observations seen twice become proposals; the user's "да" turns them into principles or skill fixes. The agent never edits its own rules silently.
- **Environment check.** Auto-compaction window of 500 000 tokens in the project settings, context7 for documentation lookups, a narrow permissions allowlist proposed rather than a blanket one.
- **A session-start hint instead of an onboarding flow.** Claude Code has no hook that runs when a plugin is installed, and a welcome message once is forgotten by the time it is needed. `scripts/setup-hint.sh` runs at session start, looks only at the shape of the folder, and hands the agent a few lines of context where the skill is relevant: an empty folder, code without `CLAUDE.md`, or a `CLAUDE.md` without the rest of the kit — the last one points at the skill's audit mode, since a file's existence says nothing about its quality. Once per folder for the last two, nothing in a set-up project, off with `CLOUDCART_SETUP_HINTS=0`. The audit mode itself now covers the whole kit (project skills, notes, hooks, settings) with approval per group.

The skill is Claude Code first: the interview and the files work on any host, the settings and hooks do not. Requires `bash` and `python3` for the hooks. The kit's source and the agent's notes are English; the project documents follow the project's language, the interview follows the user's.


## 0.2.8

- README: **Turn on auto-update** is now its own section with numbered steps, instead of a sentence buried in a paragraph. Covers what changes once it is on (background refresh shortly after session start, current session keeps its loaded version), how to turn it off, the managed-settings route for team admins, and how it interacts with `DISABLE_AUTOUPDATER`.

## 0.2.7

- README now documents how to update the plugin. It had update notes for the CLI, the Dev MCP and the wiki — all of which refresh themselves — and nothing for the plugin, which does not: Claude Code enables marketplace auto-update by default only for Anthropic's own marketplaces, so a third-party one like this stays on the installed version indefinitely. Adds the manual update commands, how to switch the marketplace to auto-update, and how to check the installed version.

## 0.2.6

Borrowed from the CloudCart support project's `platform-expert` agent, which this skill descends from — and identified why one of its rules does not transfer.

That agent is a sub-agent: it reports to a parent that holds the ticket and writes the merchant reply. "Report completely, completeness beats brevity" is correct there because the recipient is another agent that selects what the merchant sees. This skill has no such parent — a forked skill's result reaches the user close to unedited — so the rule arrived without the filtering layer that made it safe. That was the 0.2.5 bug at its root.

- **Who is reading your answer.** States the audience and that nothing edits the answer downstream, so the selecting is the skill's own job. Adds the two rules that follow: give the click path rather than confirming a fact, and name conditions instead of assuming a store state you cannot see.
- **The question sets the scope, and finishing it is the finish line.** Counterweight to "cover every dimension": once the answer holds with its complete predicate, stop reading. Material never gathered cannot bloat the answer.
- **The "which component owns this" map.** When someone points at a surface, which module produces it and where its content is configured is design knowledge a live-data lookup cannot discover on its own. The skill supplies element → owning component → screen, so a lookup can then read the value.

## 0.2.5

A question answerable by one screen and one field produced roughly 600 words: customer-facing behaviour, courier interactions, a dead-end scenario, a pricing alternative, three unresolved documentation items and a seven-step debugging checklist. The skill was doing what it was told — `Completeness beats brevity` was a non-negotiable, and the thinking framework marked follow-ups and adjacent features as required output.

The rules conflated two different obligations. Reading is where completeness belongs; the answer is where proportion belongs.

- **Read exhaustively, answer proportionately.** Research relentlessly, then write the answer to the question that was asked, at the size that question deserves. Depth found and not needed is what makes the short answer trustworthy, not material owed to the reader.
- **Extra paragraphs must earn their place** by changing what the merchant does next — a prerequisite, a surprising side effect, a blocking gate, a cheaper route to the same goal. Merely true and related is not enough; offer it instead of appending it.
- **The thinking framework's "required" means required to consider, not to publish.** Passing the whole checklist through to the merchant is the failure the checklist exists to prevent.
- **Only uncertainty bearing on the answer given gets reported.** Every gap met while reading is not a finding. One qualified claim reads as careful; five read as unreliable.

## 0.2.4

Asked the same question twice, `cloudcart-platform-expert` gave two confident and contradictory answers about when a minimum-order limit blocks a customer. The cause is a genuine contradiction in the wiki — `settings-cart-limits-and-decrement` says the check fires at order submit, `storefront-cart-customisation` says it blocks the cart's checkout button — which the skill resolved silently instead of reporting. Three fixes:

- **Contradicting pages are the finding.** Where two pages describe the same behaviour differently, report the disagreement and the surface each describes. Never pick the more plausible page, never blend them into a third version. A confident reconciliation hides a real documentation defect, and asked twice it produces two different confident answers.
- **Uncertainty has to survive rendering.** `gaps` was the last field of the output block, and the block gets rewritten into prose before it reaches anyone — so caveats were dropped and the merchant received claims the skill never made. Renamed to `uncertain`, moved above `answer`, and every item must now also appear inline next to the sentence it qualifies.
- **Reassurances are claims.** "Takes effect immediately", "nothing else is affected" read as the absence of a caveat and get written unchecked. The answer asserted immediate effect; no page says it. Also: preserve the source's hedges — a page saying something "usually" happens must not be upgraded into a precise mechanism.

## 0.2.3

- Removed the wiki-gaps log. `cloudcart-platform-expert` no longer writes a gap file — the plugin ships to many separate users, so a local log serves no one. Gaps are still flagged, in the answer itself. The skill now declares `disallowed-tools: Write, Edit, NotebookEdit`, making read-only a property of the skill rather than an instruction it can drift from.
- Corrected the 0.2.2 note below: the "compared after discounts" claim it described as ungrounded is in fact documented, in the `## Related` note on `settings-cart-limits-and-decrement`. The skill now says explicitly that a one-line `## Related` note is documentation and citing it is grounded — which is the stronger reason to traverse Related rather than treat it as a link list.

## 0.2.2

Tightened `cloudcart-platform-expert` after reviewing a real answer against the wiki:

- **Interaction claims.** A sentence describing how one feature interacts with another is where platforms genuinely differ, so it is exactly what cannot be supplied from general knowledge. Such a sentence now has to trace to a page — including to a `## Related` one-liner, which counts.
- **Disambiguation ordering.** The answer resolved one reading of an ambiguous question in full, then disclosed that the question had three and warned the first might be wrong. Disambiguation is now a gate: if you are about to write "but if you actually meant X, don't use the above", lead with the question instead.
- **Hub frontmatter.** An aspect page can carry `plan_gates: []` while the hub that owns the screen carries real gates. Reading only the aspect reports a gated feature as ungated.
- **Label language.** Wiki labels are English; a translated nav path next to an untranslated field name leaves the merchant scanning for a string that is not on screen.

## 0.2.1

- Fixed skill routing: platform questions were dispatching to `cloudcart-dev-mcp-install` instead of `cloudcart-platform-expert`. The platform-expert description now leads with concrete phrasings and carries Bulgarian triggers in Cyrillic rather than only transliterated, trigger phrases moved to `when_to_use`, and each of the other three skills states explicitly when *not* to use it.
- `cloudcart-platform-expert` now states that the Dev MCP's `semantic_search` covers the Admin GraphQL schema, not platform behaviour, so it is not a substitute for the wiki on "how does it work" questions.

## 0.2.0

- Added `cloudcart-platform-expert` — answers how CloudCart is *supposed* to work (navigation, settings, business rules, plan gates), grounded in the CloudCart platform wiki. Runs in a forked context so the verbose wiki reading stays out of the main conversation.
- Added the platform wiki sync: `scripts/sync-wiki.sh` clones [`cloudcart/platform-wiki`](https://github.com/cloudcart/platform-wiki) to `~/.cloudcart-ai-toolkit/wiki`, with a `SessionStart` hook (`hooks/hooks.json`) that refreshes it in the background on Claude Code and a skill-side check that covers every other host. The source is public, so no account or token is required. Freshness is checked with a single `ls-remote` against the remote head, so an up-to-date session pays a fraction of a second instead of a clone.
- Removed `cloudcart-onboarding-merchant`. Store connection (URL parsing, browser sign-in, PAT) now lives in `cloudcart-product-management` Step 0; `cloudcart-cli-install` and `cloudcart-dev-mcp-install` hand off there instead.
- Added `cloudcart-product-management` (previously unreleased) — create, edit, delete, and bulk-import products, with bulk-transform primitives and dry-run/snapshot rules for large sets.

## 0.1.0

Initial release.

- Plugin manifests for Claude Code, Cursor, OpenAI Codex, Gemini CLI, and VS Code (GitHub Copilot).
- Auto-registration of the CloudCart Dev MCP server (`@cloudcart/dev-mcp`) via `.mcp.json`.
- Three skills:
  - `cloudcart-cli-install` — installs `@cloudcart/cli` on demand.
  - `cloudcart-dev-mcp-install` — registers the Dev MCP with hosts that don't support plugin auto-install.
  - `cloudcart-onboarding-merchant` — guides merchants through CLI install, store auth, and day-to-day operations via the MCP-first GraphQL workflow.
