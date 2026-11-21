# The signals: how Affinity learns

Step 1 of the skill. Affinity is fed by the analytics events the storefront already publishes; a page's job is to give those events the data Affinity reads. The full table of actions, points and constants is in the package: `node_modules/@cloudcart/nitrogen/src/affinity/README.md`.

## The provider records it

`<Analytics.Provider>` (from `@cloudcart/nitrogen`, in the root, wired as `cloudcart-nitrogen`'s `references/tracking.md` shows) renders Affinity's listener by itself. A storefront writes nothing more for it:

- `affinity` (a prop of the provider, `true` unless given): `affinity={false}` turns Affinity off; nothing is kept and the overlay is not offered.
- `canTrack` (a prop of the provider, always `true` unless given): Affinity follows it, as every event does.

What it notes, from which event:

| Event | What Affinity notes |
|---|---|
| `product_viewed` (`<Analytics.ProductView>`) | A product view; the time on the page; a quick return (left within 3 s); the option values chosen on the page |
| `collection_viewed`, `vendor_viewed` | A listing of the category or brand, its filters chosen, a sort by price, scrolling past its first screen |
| `tag_viewed`, `search_viewed` | The filters and a sort by price; a search also its term |
| `cart_updated`, `product_added_to_cart`, `product_removed_from_cart` | A variant put in, taken out (its points taken back) |
| `product_added_to_wishlist`, `product_removed_from_wishlist` | A product saved or taken off |
| `product_added_to_comparison`, `product_removed_from_comparison` | A product compared or taken out |
| `product_media_viewed`, `product_reviews_viewed` | A product's other pictures seen, its reviews read |
| `fast_order_started`, `fast_order_completed` | The fast order's form opened; a purchase |

The cart and wishlist events come from the provider's `cart` and `wishlist` props by themselves. `product_media_viewed`, `product_reviews_viewed` and the comparison events are published by the page (`useAnalytics().publish`), as `cloudcart-nitrogen`'s `references/tracking.md` describes; only Affinity reads them, and it counts each once, so publishing on every slide is right.

**Never call** `recordSignal`, `recordListingView`, `recordListingFilters`, `recordOptionChoice`, `recordSearch`, `recordDwell`, `recordQuickReturn`, `recordImpressions` or `recordCartRemove` from a page that has the provider: each would count twice. They exist for a storefront without `Analytics.Provider`.

## What each page passes

### The product page

The product view carries the product's signal. `signalProductOf(product, selectedOptions, variant)` reads the product's id, its categories with their ancestors, its brand, the chosen variant's option values (by id) and its price and old price:

```tsx
import {Analytics, signalProductOf} from '@cloudcart/nitrogen';

<Analytics.ProductView
  data={{
    products: [
      {
        id: product.id,
        title: product.title,
        price: selectedVariant.price.amount,
        vendor: product.vendor,
        variantId: selectedVariant.id,
        variantTitle: selectedVariant.title,
        sku: selectedVariant.sku,
        barcode: selectedVariant.barcode,
        quantity: 1,
        signal: signalProductOf(product, selectedVariant.selectedOptions, selectedVariant),
      },
    ],
  }}
/>
```

So the product query must ask what `signalProductOf` reads:

```graphql
fragment Product on Product {
  id
  vendor
  vendorDetails { id handle }                         # the brand, and its handle for the brand filter
  collections(first: 1) { nodes { id breadcrumb { id } } }   # the main category and its ancestors
  options { name optionValues { id name } }           # the option values' ids, matched by name
  # … what the page renders
}
```

`selectedVariant` needs `selectedOptions { name value }`, `price { amount }` and `compareAtPrice { amount }`. Without `options … optionValues { id name }`, the option values the visitor chooses are never learnt, and "your size" never shows.

A variant chosen on the page is not another view: the provider notes it as an option choice (8 points, one per option on a page; another size replaces the earlier one).

The reviews section carries `data-nitrogen-reviews={product.id}`: shown for 3 seconds, it counts as reviews read.

### Listings

A category, brand, tag or search page passes `ancestors`, `filters` and `sort` on its view:

```tsx
import {Analytics, categoryAncestorsOf} from '@cloudcart/nitrogen';

<Analytics.CollectionView
  data={{
    collection: {
      id: collection.id,
      handle: collection.handle,
      title: collection.title,
      ancestors: categoryAncestorsOf([collection])[collection.id], // the query asks breadcrumb { id }
    },
    products: listedProducts(collection.products.nodes),
    filters, // the ProductFilter values chosen, read from the address (the starter's useChosenFilters)
    sort,    // {key, reverse} the visitor chose, or null for the store's own order
  }}
/>
```

- **`filters`:** each option value with the facet's own `input` (the API's JSON, which names the value's id). The starter's `useChosenFilters(facets)` in `app/lib/filters.ts` reads them back from the address and swaps in the facet's `input`; copy it.
- **`products`:** the starter's `listedProducts()` (`app/lib/analytics.ts`) adds a `signal` with `vendorId`, `vendorName` and `vendorHandle` to each product, so a brand chosen in the filter by its handle is known at once. Keep it.
- A listing view gives its category (and its ancestors, for ordering) or brand a point; scrolling past its first screen gives one more.

### Product cards

Every card's root element carries its product's id, and may carry its brand and categories:

```tsx
<div
  data-nitrogen-product={product.id}
  data-nitrogen-vendor={product.vendorDetails?.id}
  // data-nitrogen-categories="gid://cloudcart/Collection/1,gid://cloudcart/Collection/2"  (comma-separated, optional)
>
```

A card at least half shown for a second on 3 pages and never opened is "passed over": its marked brand and categories lose a point, and the product is listed as passed over in the profile.

## A signed-in customer's products

A signed-in customer's orders, wishlist and running subscriptions count as purchases and wishlist adds, once (a product saved or bought in this browser is not counted again). The browser asks for them once a session through a route of the storefront:

```ts
// app/routes/recommendation-signals.tsx
import {CUSTOMER_SIGNALS_QUERY, customerSignalsFrom, type CustomerSignalsAnswer} from '@cloudcart/nitrogen';
import type {Route} from './+types/recommendation-signals';

const PRIVATE = {'Cache-Control': 'private, no-store'};

export async function loader({context}: Route.LoaderArgs) {
  const {customerAccount} = context;
  if (!(await customerAccount.isLoggedIn())) return Response.json(null, {headers: PRIVATE});
  const answer = await customerAccount.query(CUSTOMER_SIGNALS_QUERY).catch((error: unknown) => {
    if (!(error instanceof Response)) console.error(error);
    return null;
  });
  return Response.json(customerSignalsFrom(answer as CustomerSignalsAnswer | null), {headers: PRIVATE});
}
```

```tsx
// app/root.tsx, inside <Analytics.Provider>
import {useCustomerSignals} from '@cloudcart/nitrogen-react';

function CustomerSignals({signedIn}: {signedIn: boolean}) {
  useCustomerSignals({signedIn, url: '/recommendation-signals'});
  return null;
}
```

The starter resolves its streamed `isLoggedIn` with `<Suspense>` and `<Await>` before rendering `CustomerSignals`. The products are kept in `sessionStorage` and forgotten at sign-out.

## Where it is kept

| Key | Storage | What |
|---|---|---|
| `nitrogen:affinity` (`AFFINITY_KEY`) | `localStorage` | The signals |
| `nitrogen:recently-viewed` (`RECENTLY_VIEWED_KEY`) | `localStorage` | Viewed products, latest first |
| `nitrogen:customer-signals` (`CUSTOMER_SIGNALS_KEY`) | `sessionStorage` | A signed-in customer's products |
| `nitrogen:affinity-overlay` (`AFFINITY_OVERLAY_KEY`) | `sessionStorage` | The overlay's switch |
| `nitrogen:affinity-log` (`AFFINITY_LOG_KEY`) | `sessionStorage` | The last 15 events, only while the overlay is on |
| `nitrogen:affinity-names` (`AFFINITY_NAMES_KEY`) | `sessionStorage` | Names the overlay asked the API for |

Every list is capped (`AFFINITY_LIMITS`). A change announces `nitrogen:affinity` (`AFFINITY_EVENT`) on `window`; the hooks listen to it, so a page rarely needs to.

## Reading the profile yourself

The hooks cover the usual blocks. For something else, read in the browser, after hydration (in an effect or an event handler, never in render or a loader):

- `visitorAffinity()` — the values, strongest first, with `points`, `weight` (0–1) and `level`.
- `visitorProfile()` — the same in full: `confidence.level` (`none`, `weak`, `medium`, `strong`), `values`, `priceRanges` (per category; `categoryId: null` is the whole store), `sales`, `searches`, `passedOver`.
- `affinityListsInput()` — what the lists are built from (what `useAffinityInput()` gives in React).

## What it does not see

- A payment with Apple Pay or Google Pay, and an order through the platform's checkout: they end on the platform's thank-you page. A signed-in customer's order arrives with their account's products next session.
- What another browser or device did, except a signed-in customer's orders and wishlist.
