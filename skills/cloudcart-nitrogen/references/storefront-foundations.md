# What every storefront has

The starter gives every storefront the same frame around its pages and the same wiring underneath, and most of it is driven by the merchant's admin. A change keeps it, and a new page sits inside it. Before you add anything of these kinds — a banner, a bar, a pop-up, a form, a script, a cookie notice — look here first: it most likely exists, and it already follows the merchant's settings, the visitor's consent and the page cache.

## Around every page

`AppShell` in `app/root.tsx` and `app/components/PageLayout.tsx` put these around every page, the error page included:

| Part | Where | Driven by |
|---|---|---|
| The header: the logo, the main menu with its mega-menu panels, the search, account and cart icons | `app/components/Header.tsx`, `MegaMenu.tsx` | The admin's `main` menu and the shop (the root's `HEADER_QUERY`, `CacheSettings()`); a menu item's collection gives its panel products (`app/routes/menu-products.tsx`) |
| The announcement bar | `app/components/AnnouncementBar.tsx` | The messages in `app/lib/announcements.ts`, their words in `app/locales/`; an empty list hides it |
| The search | `SearchModal` in `PageLayout.tsx`, `app/components/PredictiveSearch.tsx` | The search route (`app/routes/search.tsx`), and `app/routes/search-start.tsx` for what it opens with |
| The cart drawer | `CartAside` in `PageLayout.tsx`, `app/components/CartMain.tsx` | The cart (`references/tracking.md` for `cart_viewed`) |
| The phone's menu | `MobileMenuAside` in `PageLayout.tsx`, with the header's `HeaderMenu` | The same `main` menu |
| The footer: the footer menu, the policies, the store's contact, the privacy request form's link (when the store takes requests), the embedded subscribe form, "Cookie settings" (when the store asks for consent) | `app/components/Footer.tsx`, `StoreContact.tsx` | The admin's `footer` menu, the policies, the contact and `gdprRequestTypes` (the root's `FOOTER_QUERY`, `CacheSettings()`), the subscribe forms |
| The progress bar, the skip link, the waiting pages | `PageLayout.tsx`, `app/components/PageTransition.tsx`, `PendingPage.tsx` | `references/speed.md` |
| The error page and the missing page | `RouteErrorBoundary` (`app/components/RouteError.tsx`), `app/components/NotFound.tsx` | A 404 first follows the merchant's redirects (`storefrontRedirect` in `server.ts`) |
| The store's words | `app/locales/`, `useValidityMessages` with `app/lib/validity.ts` (the browser's "fill in this field" in the store's language) | The store's language (`localization`) |
| The focus ring on a frame | `useFrameFocusVisible()` | — |

A new page renders only its own content: the frame comes with the root. Never add a second header, footer, banner or drawer inside a page.

## Analytics and its events

Nitrogen reports what visitors do; a page only says what it is. In short (all of it in `references/tracking.md`):

- `<Analytics.Provider>` in the root, with the shop, the cart, the wishlist, the consent, the merchant's pixels and the signed-in customer's e-mail hash, never the e-mail.
- `page_viewed` once per page by itself; each page renders the one view for its kind (`<Analytics.ProductView>`, `<Analytics.CollectionView>`, `<Analytics.SearchView>`, …), a page of another kind none.
- The cart, the wishlist and the sign-in report by themselves; the cart drawer publishes `cart_viewed`, the fast order its two events.
- A page whose address is a key to someone's data (the return pages, `app/routes/withdrawal.tsx` and `withdrawal_.$reference.tsx`) marks itself private: `handle = {analytics: {private: true}}`.
- Every event goes to the Storefront API, which builds CloudCart Analytics' request for the browser to send — without waiting for consent, and never from a dev server or `localhost` — and forwards the event server side where the merchant set that up; the merchant's pixels in the browser wait for consent.

## Cookie consent (the merchant's GDPR app)

The wiring, not the law: what the store asks and says is the merchant's, set in the admin's GDPR app.

- **The banner:** `<PrivacyBanner>` in the root — the bar, or a wall that blocks the store until the visitor chooses, and the preference center — with its groups, defaults and texts from the GDPR app (`getCookieConsent`, the root's critical data). The starter's look for it: `app/lib/privacy-banner.ts`. While the GDPR app is not active the store asks for no consent, and there is no banner.
- **In the first HTML:** the root reads the visitor's stored choice from the cookie (`getConsentFromCookieHeader`), so the bar paints with the page for a visitor who has not chosen and never for one who has; on a page from the page cache, `<PrivacyBannerScript>` hides it before it paints for one who has. The choice is kept in the platform storefront's own cookie.
- **Google first:** `<GoogleConsentMode>` in `<head>`, before any Google tag, tells Google the visitor's choice.
- **"Cookie settings"** in the footer opens the preference center (`showPreferences()` of the banner).
- **Your own code asks the visitor's consent** with `useCustomerPrivacy({consent})`: `customerPrivacy.isAccepted(group)`, or `analyticsProcessingAllowed()`, `marketingAllowed()`, `preferencesProcessingAllowed()`. The groups: analytics is `performance`, marketing and sale of data are `targeting`, preferences are `functional`. A group the merchant made accepted by default counts as accepted until the visitor declines it.

## The visitor's data requests

- **The pages:** `/gdpr` (what a visitor can do about the data the store keeps), `/gdpr/request/{type}` (a question, a copy, its deletion, an end to marketing: the types the store takes, `gdprRequestTypes`), `/gdpr/download/{kind}` (a signed-in customer's copy of their personal information, addresses or orders), and in the account the policies they accepted (`/account/gdpr`, each at `/account/gdpr/{id}`) and the requests they sent (`/account/gdpr-requests`). A store without the GDPR app answers 404 on them.
- **After sign-in,** the store's request to accept its policies: `<PolicyConsentRequest>` in the root, shown when the API has one (`Customer.policyConsentRequest`).
- A page filled with a customer's data (a request's form for a signed-in customer) is kept from every cache by Nitrogen's request handler: nothing to add.

## The links the store sends

The store's e-mails, text messages, Viber messages and web pushes link to the store's own domain — to the storefront's pages on a Nitrogen store. **Every storefront has a page for each of these paths: they are mandatory**, as much as the cart. A path without its page sends a customer from their e-mail to the missing page. The starter has each one; a project made from an older starter may lack some — compare its `app/routes/` with the list, and build what is missing from the starter's route of the same name (stage 5 checks them).

| Path | What the page does | The starter's route | The API |
|---|---|---|---|
| `/account/order/i/{hash}`, `/account/order/{hash}` | The order, for whoever holds the link, a guest buyer too: lines, totals, addresses, tracking, its invoice and proforma | `account_.order.i.$hash.tsx`, `account_.order.$hash.tsx` | `orderByHash` |
| `/subscribers/subscriptions/{hash}` | The subscriber's channels, switched on and off (a form that works without JavaScript) | `subscribers.subscriptions.$hash.tsx` | `subscriberSubscriptions`, `subscriberSubscriptionsUpdate` |
| `/subscribers/verify/{hash}` | Confirms the subscriber's e-mail | `subscribers.verify.$hash.tsx` | `subscriberEmailVerify` |
| `/subscribers/cart/{hash}` | The subscriber's cart, in the visitor's cart, then the cart or the checkout | `subscribers.cart.$hash.tsx` | `cart.restoreForSubscriber()` (`cartRestoreForSubscriber`) |
| `/restore-abandoned/{code}/{source}/{discount?}` | The abandoned cart, back in the visitor's cart with the link's discount, then the cart | `restore-abandoned.$code.$source.($discount).tsx` | `cart.restoreAbandoned()` (`cartRestoreAbandoned`) |
| `/cart/{key}` | A cart shared by its link: its lines copied into the visitor's cart | `cart.$segment.tsx` | `cart.addFromLink()` (`cartAddFromLink`) |
| `/cart/discount:{code}`, `/discount/{code}` | The discount on the cart, then the checkout (the home page while the cart is empty) | `cart.$segment.tsx`, `discount.$code.tsx` | `cart.updateDiscountCodes()` |
| `/cart/add/{variant}/{quantity?}` | A campaign's buy button: the product in the visitor's cart, then the cart | `cart_.add.$variant.($quantity).tsx` | `cart.addLines()` |
| `/auth/confirm-email/{code}`, `/auth/reset-password/{code}` | Signs the customer in at once — the link came to their e-mail — and confirms it; no password is set | `auth.confirm-email.$code.tsx`, `auth.reset-password.$code.tsx` | `customerAccount.signInByLink()` (`customerSignInByLink`) |
| `/tracking/{waybill}` | The parcel's status and its courier's events | `tracking.$waybill.tsx` | `parcelTracking` |
| `/product_preview/create/s/{hash}` | A review of each product the subscriber bought, from the review campaign | `product_preview.create.s.$hash.tsx` | `productReviewInvitation`, `productReviewCreateFromInvitation` |
| `/account/subscriptions/{reference}` | One of the customer's subscriptions: skip, pause, resume, reschedule, cancel | `account.subscriptions.$reference.tsx` | `customer`'s subscription, `customerSubscription*` |
| `/download/product/public/{handle}/{mask}`, `/download/product/private/{handle}/{mask}`, `/download/product/private/{handle}/{hash}/{mask}` | A product's file, a bought file by the order's hash: a redirect to its signed address | `download.product.*.tsx` | `productFileLink` |
| `/withdrawal/{reference}` | A return, by its reference | `withdrawal_.$reference.tsx` | `returnByReference` |
| `/gift-card/{hash}`, `/gift-card/pdf/{hash}` | A gift card by its link: its value, code, state and QR; its PDF (a redirect to its signed address) | `gift-card.$hash.tsx`, `gift-card.pdf.$hash.tsx` | `giftCardByHash` |
| `/gift-card/r/{hash}`, `/gift-card` | A gift card redeemed into the wallet by its link (a guest signs in first, the key kept in the session), or by a typed code | `gift-card.r.$hash.tsx`, `gift-card.r._index.tsx`, `gift-card._index.tsx` | `giftCardRedeem` |
| `/account/gift-cards`, `/account/wallet[?filters[id]=…]` | The customer's gift cards (resend one); the wallet: balance, expiring funds, activity, one credit by the e-mail's link | `account.gift-cards.tsx`, `account.wallet.tsx` | `customer.giftCards`, `customer.wallet`, `customerGiftCardResend` |
| `/account/pages`, `/private-page/{handle}` | The paid content (the Membership app): the pages the customer bought, the product that gave each and until when; a page to a customer with access, signed in — otherwise the store's message, status 402; a visitor signed out signs in first and comes back | `account.pages.tsx`, `private-page.$handle.tsx` | `customer.memberPages`, `customer.privatePage(handle:)` |
| `/account/subscriptions` | The customer's subscriptions (the Subscriptions app), newest first, each opening its contract; the product page offers the plans (`sellingPlanGroups`) and adds with `sellingPlanId` | `account.subscriptions._index.tsx` | `customer.subscriptions` |
| `/bundles`, `/bundles/category/{slug}` | The store's bundles: all, and those of a category and its children | `bundles._index.tsx`, `bundles.category.$handle.tsx` | `products`, `collection.products` with `ProductFilter.isBundle` |
| `/contacts/{product}`, `/about/{product?}` | A question about a product, on the contact form; `/about` is the contact page's other address (301) | `contacts_.$handle.tsx`, `about.($handle).tsx` | `contactFormSubmit` |
| `/login`, `/register`, `/forgotten-password`, `/auth/forgotten`, `/confirm-email?code=`, `/account/withdrawals` | The classic storefront's older addresses, kept for old links: the sign-in page (a forgotten password signs in by a code), the registration, `/auth/confirm-email/{code}`, the account's returns (301; 302 for the code) | `login.tsx`, `register.tsx`, `forgotten-password.tsx`, `auth.forgotten.tsx`, `confirm-email.tsx`, `account_.withdrawals.tsx` | — |
| `/account/orders`, `/account/files` | The signed-in customer's orders and files | `account.orders.tsx`, `account.files.tsx` | `customer` |
| `/product/{handle}` | The product | `product.$handle.tsx` | `product` |
| `/to-many-attempts` (the platform's spelling) | Where the store sends a visitor it slowed down: wait and try again, status 429 | `to-many-attempts.tsx` | — |
| The data requests' pages | Below, "The visitor's data requests" | `gdpr.*`, `account.gdpr*` | `gdprRequestTypes`, `gdprRequestCreate`, … |

- **A hash, a code or a key in the path is the customer's key:** the page reports itself to analytics with its address masked (`handle = {analytics: {private: true}}`) and keeps out of search (`privateMeta`); a loader that reads someone's record by it marks the answer private (`context.personal.mark(reason)`) and queries with `CacheNone()`; the value is never logged or printed. A link that matches nothing answers the store's 404 or a short page saying so, never why. The tracking page is the one shared among them — a waybill's events are the same for everyone, so `CacheShort()`.
- **The pages change the visitor's cart or sign them in in their loader** — the link is opened once, from a message — and keep the cart's id or the session as the starter's do (`cart.setCartId`, Nitrogen's session).
- **The checkout's own links** (a draft order's payment page, `/checkout/…`) are the platform's: the storefront builds none.
- **The account's own parts** the store's pages and e-mails lead to:
  - **Buy again:** the order's page (signed in, and by the e-mail's hash) shows `<BuyAgainForm>` (`app/components/BuyAgainForm.tsx`) for an order the store lets repeat (`Order.reorderable`); it posts to `/cart/reorder` (`cart_.reorder.tsx`): `cart.addFromOrder()` puts the order's products into the visitor's cart by the cart's own rules — bundles kept, a wallet or gift card order refused — and the store's words for what it refused are shown, the rest already in the cart.
  - **The wallet's top-up:** `/account/wallet` offers it while the store sells it (`customer.wallet.topUp`: the amounts, or a custom one); `customerWalletTopUp` answers a `checkoutUrl` the page sends the customer to at once — the platform's checkout opens the top-up by its own key. The link is a key: never logged or printed.
  - **The e-mail confirmation:** an unconfirmed customer (`Customer.emailConfirmed`) sees it on the account's page and sends the link again (`customerEmailConfirmationSend`); it is shown while the store restricts unconfirmed accounts (`checkoutSettings.registration.unconfirmedAccountsRestricted`). A sign-in link opened a second time, after it signed the customer in, says so and leads to the account.
- **Nitrogen 2.4.6:** these pages' operations are in its schema (`storefront.schema.graphql`) — `npm run codegen` refuses them on 2.4.5, all but `returnByReference`, the data requests and the subscriptions' plans — and its building blocks are the cart's `restoreAbandoned`, `restoreForSubscriber`, `addFromLink` and `addFromOrder`, and `customerAccount.signInByLink`.

## Scripts from outside

- **The merchant's pixels** — Google Analytics, Google Ads, Google Tag Manager, Meta, TikTok — come from the admin and run only through `<Analytics.Provider>`, after consent, once the page is idle. Never add their scripts or call `gtag`, `fbq` or `ttq` yourself (`references/tracking.md`).
- **The Content Security Policy** (`app/entry.server.tsx`): scripts from the storefront itself with the request's nonce, and from the hosts of the pixels this store runs (`marketingPixelScriptSources(pixels)`); images, media, frames and fonts from any HTTPS address, for the merchant's own embeds in descriptions and pages.
- **Another third-party script** the merchant asks for (a chat, a reviews widget): ask the user first, as it costs the page's speed. Load it with `<Script>` (it carries the nonce) or `useLoadScript` (a large script, loaded when needed, with its state), only once its consent group allows it (`useCustomerPrivacy`), never in `<head>` before `<GoogleConsentMode>`. Add its host alone to `scriptSrc` — never `'unsafe-inline'` or a whole scheme — and check the console for a CSP violation.

## Pop-ups and forms

- **The merchant's pop-up subscribe forms:** `<SubscribePopups>` in the root, opened by the merchant's rules and drawn as they designed them in the form builder (Marketing Suite → Subscribers → Forms). With a cookie banner, a form that waits for marketing consent waits for it. Their views and answers post to `/subscribe-forms` (`app/routes/subscribe-forms.tsx`); a visitor who sends one becomes a subscriber in the merchant's Marketing Suite. The starter adds only the states their design lacks (`SUBSCRIBE_POPUP_CLASSES` in `app/lib/subscribe-forms.ts`). Never build a sign-up pop-up of your own.
- **The embedded subscribe form** in the footer: `<SubscribeForm>`, the merchant's form in the page's look.
- **The store's other forms:** the contact form (`/contacts`), the product's (`app/components/ProductRequestForms.tsx`: "Let me know when it is back", "Ask about this product" for products sold on request, the fast order), the return (`/withdrawal`). Each posts through a route action to the API, shows its `userErrors`, and is real: a subscriber, a message to the merchant, an order. Send one only with the user's word (SKILL.md, "What reaches the live store").
- **Sign-in with Google**, while the store has the Google Connect app (`getGoogleSignInSettings`, in the root's data; null without it, and then nothing of it shows). The sign-in and registration pages show Google's "Sign in with Google" button under their forms (nitrogen-react's `<GoogleSignInButton>`, the starter's `app/components/GoogleSignIn.tsx`), and the root opens Google's prompt ("One Tap", `<GoogleOneTap>`). Both are the merchant's choice, on by default and turned off in `app/lib/features.ts` (`GOOGLE_SIGN_IN_BUTTON_ENABLED`, `GOOGLE_ONE_TAP_ENABLED`); the prompt never shows to a signed-in visitor, on `/auth/*` or on a page that carries a private link (`handle.analytics.private`). Both get the visitor's nonce from `/auth/google` and post Google's credential back to it (`customerAccount.googleSignInNonce()`, `signInWithGoogle()`): the visitor is signed in, or, for an e-mail the store has no customer for, sent to the registration with Google's e-mail and names and no code (`googleRegistration()`, `registerWithGoogle()`). Every page's CSP takes `googleSignInSources()`. Google draws both only on a domain CloudCart's Google client lists: to use One Tap and the button, contact CloudCart's support with the storefront's domain, so CloudCart adds it; until then the visitor signs in by code.
- **CloudCart Pay's Apple Pay and Google Pay buttons** under the add to cart and under the cart's checkout button, on the cart page and in the drawer (`app/components/WalletButtons.tsx`, on nitrogen-react's `<CloudCartPayExpress>`), as the store's own pages show them. The merchant decides in CloudCart Pay's settings whether they show, which wallets, in what order and look (`getCloudCartPayExpressSettings`, in the root's data); the product decides whether it can be bought this way (`Product.cloudCartPayExpress`: null for a product with a file customization; none for a guest when `guestAllowed` is false). They post to `/api/cloudcart-pay-express`, whose action is `handleCloudCartPayExpressRequest`: the store prices the wallet sheet, quotes its couriers for the buyer's address, places and charges the order for the signed-in customer or a guest, and the buyer lands on the store's thank-you page. In the cart they pay for the whole cart (`merchandise={{cart: true}}`, the cart's `cost.totalAmount`) only when the settings' `onCart` is true and `Cart.cloudCartPayExpress` is not null; the route takes the cart's id from the session (`cart: context.cart`), never from the browser, and the paid cart is the order, so the store removes it — a later add starts a new cart. Never compute the sheet's amounts. Paypercut's script is imported only in `app/lib/paypercut.client.ts`, a `.client` module that keeps it out of the worker, and every page's CSP takes `cloudCartPayExpressSources()` (`app/entry.server.tsx`). Apple Pay can show only on the store's own domain: a preview address does not serve Apple's domain file. When the merchant wants the store's consents accepted first (`settings.consentsRequired`, Nitrogen 2.4.7), the root loader reads them (`getCloudCartPayExpressConsents`) and the buttons show them above, as the store's checkout asks them; a variant the store sells only on request or by subscription for availability has no buttons (`cloudCartPayExpressSells`). A payment with them is real: try one only with the user's word, in CloudCart Pay's test mode.
- **Buying on credit** (Nitrogen 2.4.7): the product page lists the variant's `creditOffers` — each provider's plans, from the store's own credit apps — and the buyer's plan goes with the add (`useAddToCart`'s `add(lines, {creditPlan})`, `{paymentMethodHandle, creditPlanId, downPayment}`). The store checks it as its own add does and keeps it as the cart's payment, so the checkout opens with it chosen; a plan not offered adds nothing and answers a user error under `creditPlan`. Never compute an instalment: show the offer's own figures. The plans load after the page, never on a product's hover (`references/speed.md`).
- **The buyer's note** for the merchant on the cart page: `cart.updateNote(note)` through `CartForm.ACTIONS.NoteUpdate` (Nitrogen 2.4.7); the checkout shows it and the order keeps it, and `''` takes it off. The default cart fragment does not read it — a note is the buyer's own words, and the root's cart is in every page's HTML — so only the cart page asks `Cart.note`.

## The visitor's own data and the cache

- **Shared pages** come from the page cache, and the visitor's own parts from `/visitor` in the browser (`references/speed.md`, "The page cache").
- **A signed-in customer's** wishlist and policy consent request come with the root's deferred data, in one query (`SIGNED_IN_CUSTOMER_QUERY`); their pages are never cached.
- **Private pages** are answered `private, no-store` by Nitrogen's request handler: a signed-in customer's (the account, a data request's form), one that reads or changes the cart, a form's answer, one that sets a cookie. A loader that reads a record by a reference the visitor holds (a return's page) marks it: `context.personal.mark('a return by its reference')`.
- **Lists kept in the browser:** the recently viewed products and the comparison (`app/lib/product-lists.ts`, in `localStorage`), sent to the store only when a page asks for those products. The comparison is off by default (`COMPARE_ENABLED` in `app/lib/features.ts`): turn it on only for a store whose products have properties to compare. The wishlist is the signed-in customer's, kept by the store.

## SEO and security underneath

- `robots.txt` and `/llms.txt` routes, `noindex` on every host but the store's domain (`storeDomain` in `server.ts`), the platform's sitemap: `references/seo.md`.
- The session cookie written by `server.ts`, the CSP's nonce on every inline script, redirect targets through `localRedirectPath`: `references/quality.md`, "Security".
