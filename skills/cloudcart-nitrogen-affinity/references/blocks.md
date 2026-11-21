# The visitor's lists: the route and the blocks

Steps 2, 3, 4, 7 and 8 of the skill. The browser knows the visitor's categories, brands and prices, so it builds their lists itself and asks the API's own `products` for them, in one request through a route of the storefront. The starter's files: `app/routes/affinity-products.tsx`, `app/lib/affinity.ts`, `app/components/ForYou.tsx`, `app/routes/_index.tsx`, `app/routes/cart.tsx`, `app/components/CartMain.tsx`, `app/components/CartPanelRecommendations.tsx`, `app/components/NotFound.tsx`, `app/components/RecentlyViewed.tsx`.

## What the lists are

`affinityLists(affinityListsInput())` gives at most 4 lists (`AFFINITY_LIST_SLOTS`), strongest first, each in stock only:

1. `full`, `strength: 'strong'` — the strong categories, with the medium and strong brands and those categories' price range;
2. `full`, `strength: 'medium'` — the medium categories, the same brands, their price range;
3. `category` — the medium and strong categories alone;
4. `vendorPrice` — the medium and strong brands at the visitor's whole price range;
5. `weak` — every category met (with none, every brand), when a slot is left.

A list equal to one before it is left out. **No list at all** when the browser knows no category or brand of the visitor's: the hook then reports `none` and asks nothing. For a cart, its categories and brands count as strong values of the visitor's (`affinityInputForCart`).

`affinityListVariables(lists, {shown})` turns them into one request's variables: `f1`…`f4` (the filters), `u1`…`u4` (whether each slot is asked, for `@include(if:)`), and `first` — those shown plus 4 more (`AFFINITY_LIST_MARGIN`), so the products left out in the browser still leave a full block. `useAffinityProducts` does both for you.

## Step 2. The resource route

One `POST` action. The variables come in the body, never the address. `affinityListVariablesFrom()` keeps only Affinity's filter kinds — categories by `Collection` id, brands by a short text, one price range, "in stock" — capped at 20 categories, 10 brands and `first` 24 (`AFFINITY_LIST_LIMITS`), and answers `null` when no list is left.

```ts
// app/routes/affinity-products.tsx
import {affinityListVariablesFrom} from '@cloudcart/nitrogen';
import type {Route} from './+types/affinity-products';
import {PRODUCT_ITEM_FRAGMENT} from '~/lib/fragments';

type Answer = NonNullable<Awaited<ReturnType<typeof ask>>>;
type ProductList = NonNullable<Answer['f1']>['nodes'];

/** Each list's products, strongest list first; "newest" the same lists newest first (the home's "New"). */
export type AffinityProductsAnswer = {
  forYou: Array<ProductList | null>;
  newest: Array<ProductList | null>;
};

const PRIVATE = {'Cache-Control': 'private, no-store'};

export async function action({request, context}: Route.ActionArgs) {
  const body = (await request.json().catch(() => null)) as {variables?: unknown; newest?: unknown} | null;
  const variables = affinityListVariablesFrom(body?.variables);
  if (!variables) return Response.json(null, {status: 400, headers: PRIVATE});

  const answer = await ask(context, variables, body?.newest === true).catch((error: unknown) => {
    console.error(error);
    return null;
  });
  if (!answer) return Response.json(null, {status: 502, headers: PRIVATE});

  const lists = (prefix: 'f' | 'n') => ([1, 2, 3, 4] as const).map((slot) => answer[`${prefix}${slot}`]?.nodes ?? null);
  return Response.json({forYou: lists('f'), newest: lists('n')} satisfies AffinityProductsAnswer, {headers: PRIVATE});
}

async function ask(
  context: Route.ActionArgs['context'],
  variables: NonNullable<ReturnType<typeof affinityListVariablesFrom>>,
  newest: boolean,
) {
  const {storefront, customerAccount} = context;
  return storefront.query(AFFINITY_PRODUCTS_QUERY, {
    variables: {
      ...variables,
      n1: newest && variables.u1,
      n2: newest && variables.u2,
      n3: newest && variables.u3,
      n4: newest && variables.u4,
      buyer: await customerAccount.getBuyer(), // the customer group's prices
    },
    cache: storefront.CacheNone(), // this visitor's: never cached
  });
}

const AFFINITY_PRODUCTS_QUERY = `#graphql
  query AffinityProducts(
    $f1: [ProductFilter!]
    $f2: [ProductFilter!]
    $f3: [ProductFilter!]
    $f4: [ProductFilter!]
    $u1: Boolean!
    $u2: Boolean!
    $u3: Boolean!
    $u4: Boolean!
    $n1: Boolean!
    $n2: Boolean!
    $n3: Boolean!
    $n4: Boolean!
    $first: Int!
    $buyer: BuyerInput
  ) @inContext(buyer: $buyer) {
    f1: products(first: $first, filters: $f1) @include(if: $u1) { nodes { ...ProductItem ...AffinityProductCategories } }
    f2: products(first: $first, filters: $f2) @include(if: $u2) { nodes { ...ProductItem ...AffinityProductCategories } }
    f3: products(first: $first, filters: $f3) @include(if: $u3) { nodes { ...ProductItem ...AffinityProductCategories } }
    f4: products(first: $first, filters: $f4) @include(if: $u4) { nodes { ...ProductItem ...AffinityProductCategories } }
    n1: products(first: $first, filters: $f1, sortKey: CREATED_AT, reverse: true) @include(if: $n1) {
      nodes { ...ProductItem ...AffinityProductCategories }
    }
    n2: products(first: $first, filters: $f2, sortKey: CREATED_AT, reverse: true) @include(if: $n2) {
      nodes { ...ProductItem ...AffinityProductCategories }
    }
    n3: products(first: $first, filters: $f3, sortKey: CREATED_AT, reverse: true) @include(if: $n3) {
      nodes { ...ProductItem ...AffinityProductCategories }
    }
    n4: products(first: $first, filters: $f4, sortKey: CREATED_AT, reverse: true) @include(if: $n4) {
      nodes { ...ProductItem ...AffinityProductCategories }
    }
  }
  # The categories a product is in: the browser ranks the products by the visitor's (pickAffinityProducts).
  fragment AffinityProductCategories on Product {
    collections(first: 5) { nodes { id } }
  }
  ${PRODUCT_ITEM_FRAGMENT}
` as const;
```

- **`ProductItem`** is the card's own fragment: what the card renders, and nothing more. Ranking also reads `vendorDetails { id }`, `priceRange { minVariantPrice { amount } }` and `options { optionValues { id firstSelectableVariant { availableForSale } } }` — the starter's card asks them already; if yours does not render them, they are the only fields to add.
- **Anything else the cards need** beside the products (the starter also asks `productReviewSettings` for its star ratings) goes in the same document, not a second call.
- **Limits:** up to 8 lists of `$first` cards. Check the document with every `$u` and `$n` true and `$first` at 24: a complexity over 1000 or a depth over 10 is refused, and the route answers 502. If it is refused, shrink the card's fragment first.
- Validate it with the storefront MCP, then `npm run codegen`; the route's answer type then follows the fragment.

## The client helpers

```ts
// app/lib/affinity.ts
import type {AffinityRankedProduct} from '@cloudcart/nitrogen';
import type {UseAffinityProductsOptions} from '@cloudcart/nitrogen-react';
import type {AffinityProductsAnswer} from '~/routes/affinity-products';

type Ask = UseAffinityProductsOptions<AffinityProductsAnswer>['request'];

function askAffinityProducts(newest: boolean): Ask {
  return (variables, signal) =>
    fetch('/affinity-products', {
      method: 'POST', // the visitor's interests in the body, never in the address
      headers: {Accept: 'application/json', 'Content-Type': 'application/json'},
      body: JSON.stringify({variables, newest}),
      signal,
    }).then((response) => (response.ok ? (response.json() as Promise<AffinityProductsAnswer>) : null));
}

/** The home page: "For you" and "New" in one request. */
export const askHomeLists = askAffinityProducts(true);
/** Every other block: "For you" alone. */
export const askForYou = askAffinityProducts(false);

type Card = {
  vendorDetails?: {id: string} | null;
  priceRange: {minVariantPrice: {amount: string}};
  collections?: {nodes: Array<{id: string}>} | null;
  options: Array<{optionValues: Array<{id: string; firstSelectableVariant?: {availableForSale: boolean} | null}>}>;
};

/** What the ranking reads of a card: categories, brand, lowest price, option values in stock. */
export function describeProductItem(product: Card): AffinityRankedProduct {
  const price = Number(product.priceRange.minVariantPrice.amount);
  return {
    categoryIds: product.collections?.nodes.map((collection) => collection.id) ?? [],
    vendorId: product.vendorDetails?.id ?? null,
    price: Number.isFinite(price) ? price : null,
    optionValueIds: product.options.flatMap((option) =>
      option.optionValues.filter((value) => value.firstSelectableVariant?.availableForSale).map((value) => value.id),
    ),
  };
}
```

`describeProductItem` is a module-level function: the hooks and `AffinityWhy` take it as it is.

## Step 3. A "For you" block

`useAffinityProducts({shown, request, cart?, paused?})` (from `@cloudcart/nitrogen-react`) builds the lists once the page has hydrated, asks once, and gives:

| Field | Meaning |
|---|---|
| `state` | `pending` on the server, while hydrating and while asking; `none` when the browser knows no category or brand (or the request failed); `ready` with the answer |
| `answer` | The route's JSON, or `null` |
| `lists` | The lists asked (empty: nothing will be asked) |
| `leaveOut` | Products viewed, bought, taken out of the cart (and, with `cart`, the cart's) |
| `input` | What to rank by: the visitor's values, with a cart's as strong ones |

```tsx
// app/components/ForYou.tsx
import {pickAffinityProducts, useTranslation, type AffinityCart} from '@cloudcart/nitrogen';
import {AffinityWhyProvider, useAffinityProducts, type UseAffinityProductsResult} from '@cloudcart/nitrogen-react';
import {ProductGrid, ProductGridPlaceholder} from '~/components/ProductGrid';
import {askForYou, describeProductItem} from '~/lib/affinity';
import type {AffinityProductsAnswer} from '~/routes/affinity-products';

export const FOR_YOU_SHOWN = 8;
type Affinity = UseAffinityProductsResult<AffinityProductsAnswer>;

/** The products to show: ranked by what of the visitor each matches, without those left out. */
export function forYouProducts(affinity: Affinity, shown: number) {
  return affinity.state === 'ready' && affinity.answer && affinity.input
    ? pickAffinityProducts(affinity.answer.forYou, affinity.input, describeProductItem, {
        leaveOut: affinity.leaveOut,
        first: shown,
      })
    : [];
}

/** Whether the block shows anything: placeholders while a known visitor's lists are asked, or products. */
export function forYouShown(affinity: Affinity, shown: number) {
  if (affinity.state === 'pending') return affinity.lists.length > 0;
  return forYouProducts(affinity, shown).length > 0;
}

/** "For you" from an answer a page already asked for. */
export function ForYouGrid({affinity, shown = FOR_YOU_SHOWN, title, className = ''}: {
  affinity: Affinity;
  shown?: number;
  title?: string;
  className?: string;
}) {
  const {t} = useTranslation();
  const heading = title ?? t('home.forYou');
  if (!forYouShown(affinity, shown)) return null;
  if (affinity.state === 'pending') return <ProductGridPlaceholder title={heading} count={shown} className={className} />;
  return (
    <AffinityWhyProvider value={{input: affinity.input}}>
      <ProductGrid title={heading} products={forYouProducts(affinity, shown)} className={className} />
    </AffinityWhyProvider>
  );
}

/** "For you" on a page of its own: one request for this block. */
export function ForYou({shown = FOR_YOU_SHOWN, cart, title, className}: {
  shown?: number;
  cart?: AffinityCart;
  title?: string;
  className?: string;
}) {
  const affinity = useAffinityProducts({shown, cart, request: askForYou});
  return <ForYouGrid affinity={affinity} shown={shown} title={title} className={className} />;
}
```

- **Nothing on the server, nothing for an unknown visitor.** The placeholders appear only once the browser knows there are lists to ask (`lists.length > 0`), so a new visitor's page never shows an empty frame that then collapses.
- Each card inside renders `<AffinityWhy product={product} describe={describeProductItem} />` (`references/overlay.md`); the starter's `ProductItem` does it for every card.
- The heading is a translation (`app/locales/`), like every text of the starter.

## Step 4. The home page

One `useAffinityProducts` for the whole page, asking "For you" and "New" together (`askHomeLists`), its result passed to both blocks:

```tsx
// app/routes/_index.tsx
import {mergeAffinityLists} from '@cloudcart/nitrogen';
import {AffinityWhyProvider, useAffinityProducts, type UseAffinityProductsResult} from '@cloudcart/nitrogen-react';
import {FOR_YOU_SHOWN, ForYouGrid, forYouShown} from '~/components/ForYou';
import {askHomeLists} from '~/lib/affinity';
import type {AffinityProductsAnswer} from '~/routes/affinity-products';

type Affinity = UseAffinityProductsResult<AffinityProductsAnswer>;

export default function Homepage() {
  const data = useLoaderData<typeof loader>();
  const affinity = useAffinityProducts({shown: FOR_YOU_SHOWN, request: askHomeLists});
  return (
    <>
      <Hero />
      <ForYouGrid affinity={affinity} />
      <HomeCategories collections={data.collections} />
      <ProductGrids products={data.products} affinity={affinity} />
      <Analytics.HomeView />
    </>
  );
}

/** "New" in the visitor's order: their lists newest first, then the store's newest; the store's own otherwise. */
function newestFor(store: ProductItemFragment[], affinity: Affinity): ProductItemFragment[] {
  if (affinity.state !== 'ready' || !affinity.answer) return store;
  return mergeAffinityLists([...affinity.answer.newest, store], {leaveOut: affinity.leaveOut, first: store.length});
}
```

- **"Featured" or "For you", never both.** The merchant's "Featured" list shows only while "For you" shows nothing: `forYouShown(affinity, FOR_YOU_SHOWN) ? grids without 'featured' : grids`. A new visitor sees the merchant's choice; a known one sees their own.
- The home's loader still asks "Featured" and "New" for every visitor (the shared page), with the cache the starter gives them; the browser only swaps or reorders.
- "New" in the visitor's order is wrapped in `<AffinityWhyProvider value={{input: affinity.input}}>` once `state === 'ready'`, so its cards explain themselves too.

## Step 7. The cart and the empty states

**The cart's suggestions** pass the cart, so its categories and brands lead and its products are left out. Build the `AffinityCart` from the cart's lines — the cart's line fragment asks `product { id vendor vendorDetails { handle } collections(first: 5) { nodes { id } } }`:

```ts
import type {AffinityCart} from '@cloudcart/nitrogen';

export function cartForAffinity(
  lines: ReadonlyArray<{
    merchandise: {
      product: {
        id: string;
        vendor?: string | null;
        vendorDetails?: {handle: string} | null;
        collections?: {nodes: Array<{id: string}>} | null;
      };
    };
  }>,
): AffinityCart {
  const products = lines.map((line) => line.merchandise.product);
  return {
    productIds: [...new Set(products.map((product) => product.id))],
    categoryIds: [...new Set(products.flatMap((product) => product.collections?.nodes.map((node) => node.id) ?? []))],
    vendors: [...new Set(products.flatMap((product) => product.vendorDetails?.handle || product.vendor || []))],
  };
}
```

```tsx
// The cart page: the cart's suggestions, or "For you" when it is empty.
const forCart = cartForAffinity(cart?.lines.nodes ?? []);
{forCart.productIds.length > 0 ? (
  <ForYou key={forCart.productIds.join(',')} cart={forCart} shown={4} title={t('cart.alsoLike')} />
) : (
  <ForYou />
)}
```

- **`key` by the cart's products**, so a changed cart is asked again.
- **An optimistic line** (just added, before the cart answers) has no categories yet: build from the lines the cart answered with (the starter filters `!line.isOptimistic` in `CartMain`).
- **The cart drawer** asks only as its section nears the screen: `useAutoLoad(ref, {load: () => setNear(true), limit: 1, paused: near})` and `useAffinityProducts({shown: 4, cart, request: askForYou, paused: !near})` (the starter's `CartPanelRecommendations`). It renders nothing until there are products — no heading, no placeholders in a narrow panel.

**The empty states** render `<ForYou />` where the visitor has nothing in front of them: a search with no results, the empty cart, the account's start page, an empty wishlist. **The 404** asks the visitor's lists first and the store's products only when the visitor's are not coming:

```tsx
const affinity = useAffinityProducts({shown: 4, request: askForYou});
const storeOwn = affinity.state === 'none' || (affinity.state === 'ready' && affinity.answer === null);
// load the store's products only when storeOwn; render <ForYouGrid affinity={affinity} /> otherwise
```

So a page never asks both.

## Step 8. Recently viewed

The provider keeps the viewed products (latest first, `RECENTLY_VIEWED_KEY`); `useAffinity().viewedProductIds` reads them after hydration (empty before):

```tsx
import {AffinityWhyProvider, useAffinity, useAutoLoad} from '@cloudcart/nitrogen-react';

export function RecentlyViewed({productId}: {productId: string}) {
  const {t} = useTranslation();
  const {viewedProductIds} = useAffinity();
  const others = viewedProductIds.filter((id) => id !== productId).slice(0, 8);
  const fetcher = useFetcher<typeof loader>();
  const sectionRef = useRef<HTMLElement>(null);
  useAutoLoad(sectionRef, {
    load: () => void fetcher.load(`/recently-viewed?ids=${encodeURIComponent(others.join(','))}`),
    limit: 1,
    paused: others.length === 0 || fetcher.data !== undefined || fetcher.state !== 'idle',
  });
  if (others.length === 0) return null;
  if (fetcher.data)
    return (
      <AffinityWhyProvider value={{viewed: others}}>
        <ProductGrid title={t('product.recentlyViewed')} products={fetcher.data.products} />
      </AffinityWhyProvider>
    );
  return <section ref={sectionRef}>{/* a card placeholder for each id, holding the place */}</section>;
}
```

The route's loader (the starter's `app/routes/recently-viewed.tsx`) asks `recentlyViewedProducts(productIds: $ids, first: $first)` with the card's fragment, at most 30 ids, with `CacheShort()`. The starter sends these product ids in the address of a `GET` loader; the visitor's interests — the lists' categories, brands and prices — are never sent that way.
