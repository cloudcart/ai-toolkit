# Ordering by interest and the visitor's variant

Steps 5 and 6 of the skill. The page asks the same list for every visitor — the server renders it in the store's order — and the browser reorders it after hydration. Nothing here makes a request of its own. The starter's files: `app/routes/_index.tsx` (`HomeCategories`), `app/components/CollectionGrid.tsx`, `app/components/VendorCard.tsx`, `app/components/ProductFilters.tsx`, `app/components/ProductExtras.tsx`, `app/routes/related-products.tsx`, `app/routes/product.$handle.tsx`, `app/components/ProductOptions.tsx`, `app/components/ProductItem.tsx`, `app/lib/affinity.ts`.

Every hook below gives the given order (and no marks, no choice) on the server and while the page hydrates, and the visitor's after: a block reorders once, as the page becomes interactive, and does not change while the visitor looks at it.

## Category and brand tiles

`useOrderByInterest(items, 'category' | 'vendor', idOf)` puts the categories or brands the visitor leans to first, the strongest first, the rest in the merchant's order. A category also counts the points of its subcategories the visitor met (noted with their ancestors: `categoryAncestorsOf` on the views, `references/signals.md`).

```tsx
import {AffinityWhyProvider, useOrderByInterest} from '@cloudcart/nitrogen-react';

const collectionId = (collection: CollectionCardFragment) => collection.id; // module level: a stable function

function HomeCategories({collections}: {collections: CollectionCardFragment[]}) {
  const ordered = useOrderByInterest(collections, 'category', collectionId);
  return (
    <AffinityWhyProvider value={{interest: {dimension: 'category', ids: ordered.map(collectionId)}}}>
      <CollectionGrid collections={ordered} />
    </AffinityWhyProvider>
  );
}

// CollectionGrid, for each tile:
<li key={collection.id}>
  <CollectionCard collection={collection} />
  <AffinityWhy entry={collection.id} />
</li>
```

- **Ask more than you show.** The order can only bring forward what the page has: the starter's home asks up to 50 top-level categories (`collections(first: 50, topLevel: true, withProducts: true, sortKey: MANUAL)`) and shows the first 8, and 100 brands (`vendorsConnection(first: 100)`) for "Shop by brand". Keep those lists cheap: the tile's own fragment only.
- Brands are the same with `'vendor'` and `vendor.id` (the starter's `VendorGrid`).

## Filter values

`useAffinityFacetOrder(values, filterOf)` orders one filter group's values: the visitor's first, the strongest first, then the rest in the store's order. The groups themselves keep the store's order. It gives:

- `values` — in that order;
- `marked` — the values of medium or strong interest: mark them ("yours");
- `strengths` — each of the visitor's values with its strength, for the overlay.

`filterOf` reads a value's filter from its `input` (the API's JSON):

```tsx
import type {AffinityStrength, SignalFilterSource} from '@cloudcart/nitrogen';
import {AffinityWhy, AffinityWhyTip, useAffinityFacetOrder} from '@cloudcart/nitrogen-react';

/** A filter value's filter, as Affinity reads it: its `input`. Module level: a stable function. */
function filterOfValue(value: FilterValue) {
  try {
    return JSON.parse(value.input) as SignalFilterSource & {category?: {id?: string | null} | null};
  } catch {
    return null;
  }
}

type FacetTip = {label: string; strength: AffinityStrength; position: number};

/** The group's values of the visitor's in the order shown, with their strengths and places. */
function facetTips(values: readonly FilterValue[], strengths: ReadonlyMap<FilterValue, AffinityStrength>) {
  const tips = new Map<FilterValue, FacetTip>();
  for (const value of values) {
    const strength = strengths.get(value);
    if (strength) tips.set(value, {label: value.label, strength, position: tips.size + 1});
  }
  return tips;
}

function ListValues({filter}: {filter: Filter}) {
  const {t} = useTranslation();
  const {values, marked, strengths} = useAffinityFacetOrder(filter.values, filterOfValue);
  const tips = facetTips(values, strengths);
  return (
    <div>
      {values.map((value) => (
        <label key={value.id}>
          <input type="checkbox" /* name, value and checked from value.input, as the listing's filters do */ />
          <span>{value.label}</span>
          {marked.has(value) && (
            <>
              <AffinityWhyTip value={tips.get(value) ?? null}>
                {(handlers) => <span aria-hidden="true" className="size-2 rounded-full bg-accent" {...handlers} />}
              </AffinityWhyTip>
              <span className="sr-only">{t('product.yours')}</span>
            </>
          )}
        </label>
      ))}
      <AffinityWhy facet={[...tips.values()]} />
    </div>
  );
}
```

- **The mark is not colour alone:** the dot is `aria-hidden` and a visually hidden text says "yours" (or, on a swatch, the input's `aria-label` adds it).
- **A list cut to its first values** ("Show all") cuts the reordered list, so the visitor's values are in view; a chosen value cut off still goes with the form as a hidden input (the starter's `ListValues`).
- Swatches are the same: reorder with the hook, put the dot outside the swatch's round clip.

## Lists shared by every visitor

"You may also like" and "Instead of this" are the same list for every visitor (cached by the API); `useAffinityOrder(items, describe, {price})` orders it by the same rule as "For you" (`affinityMatch`), comparing prices with the page's product's own ±30 %:

```tsx
import {AffinityWhyProvider, useAffinityOrder} from '@cloudcart/nitrogen-react';
import {describeProductItem} from '~/lib/affinity';

const ordered = useAffinityOrder(fetcher.data?.related ?? NONE, describeProductItem, {price});
// NONE: a module-level empty array, so the hook's input does not change on every render

<AffinityWhyProvider value={{price}}>
  {ordered.map((product) => <ProductItem key={product.id} product={product} />)}
</AffinityWhyProvider>
```

The list's query asks each product's categories beside the card's fragment, as the route's does (`collections(first: 3) { nodes { id } }` in the starter's `app/routes/related-products.tsx`, which reads `productRecommendations(productHandle:, intent: SIMILAR | ALTERNATIVE, first:)`). Order the whole list, then cut it to what is shown.

## The visitor's variant on the product page

`useAffinityChoice(productId, variants)` picks the variant in stock with the most of the visitor's medium and strong option values (`affinityChoiceFor`), and notes it as Affinity's choice (`chooseForVisitor`): the page showing it, and the fast order opened on it, give it no points; the visitor's own change does. It is `null` on the server, while hydrating, and when no variant in stock has their size or colour.

The variants are given as `{id, available, optionValueIds}`. The product page usually has some variants whole and the rest as each option value's `firstSelectableVariant`; the starter's `productAffinityVariants(options, wholeVariants)` in `app/lib/affinity.ts` joins them and maps each variant's `selectedOptions` to the option values' ids by name.

```tsx
import {mapSelectedProductOptionToObject, visitorOptionValues} from '@cloudcart/nitrogen';
import {AffinityWhy, useAffinityChoice, useAffinityInput} from '@cloudcart/nitrogen-react';

function useVisitorsVariant(product, wholeVariants, shownVariantId: string, search: string) {
  const navigate = useNavigate();
  const variants = useMemo(() => productAffinityVariants(product.options, wholeVariants), [product, wholeVariants]);
  const choice = useAffinityChoice(product.id, variants);
  const chosenFor = useRef<string | null>(null);

  useEffect(() => {
    if (!choice || chosenFor.current === product.id) return;
    chosenFor.current = product.id; // once per product
    // An address that names options is the visitor's own choice (a link, a step back): it stays.
    const params = new URLSearchParams(search);
    if (product.options.some((option) => params.has(option.name)) || choice.variant.id === shownVariantId) return;
    void navigate(`?${new URLSearchParams(mapSelectedProductOptionToObject(choice.variant.selectedOptions))}`, {
      replace: true,
      preventScrollReset: true,
    });
  }, [choice, product, search, shownVariantId, navigate]);

  // The visitor's values among the page's options, for the options to mark ("yours").
  const input = useAffinityInput();
  const yours = useMemo(
    () => new Set(input ? visitorOptionValues(product.options.flatMap((o) => o.optionValues.map((v) => v.id)), input) : []),
    [input, product],
  );
  return {yours, chosen: choice && choice.variant.id === shownVariantId ? choice.optionValueIds : null};
}

// In the page, by the options:
{chosen && <AffinityWhy chosen={chosen} />}
```

- **The address wins.** A product opened with options in its address (a feed's link, a shared link, a step back) keeps them; Affinity chooses only on a bare product address, once, with `replace: true` so a step back does not land on the bare address.
- **Server and cache untouched.** The server renders the default variant for every visitor; the browser moves to the visitor's after hydration, like a click on the option would. Where the page already has the variant whole, the starter adds `defaultShouldRevalidate: false` to the navigation so no request follows.
- **Mark, do not preselect elsewhere.** The other options' values of the visitor's are marked ("yours"; the starter passes them to `ProductOptions` through a context) — never chosen on the visitor's behalf.

## The visitor's colour and size on cards

A card reads the visitor's input once (`useAffinityInput()`, shared by every card of the page) and uses `visitorOptionValues(optionValueIds, input)` — their medium and strong values among those given, strongest first:

- **The swatch option** (colour): the card shows the visitor's strongest colour in stock as chosen, with its picture, until the visitor points at or chooses another. Show `<AffinityWhy chosen={[swatch.id]} />` while the card shows Affinity's choice.
- **The other options** (size): when one of the visitor's values is in stock, a "your size" badge.

```tsx
const input = useAffinityInput();
const visitors = useMemo(() => visitorsCardValues(product.options, swatchName, input), [product, swatchName, input]);
const [choice, setChoice] = useState<CardValue | null | undefined>(undefined); // undefined: the visitor has not chosen
const chosen = choice === undefined ? visitors.swatch : choice;

{visitors.hasYours && (
  <div className="absolute bottom-2 left-2">
    <Badge variant="accent">{t('product.hasYours')}</Badge>
  </div>
)}
<AffinityWhy product={product} describe={describeProductItem} />
{choice === undefined && visitors.swatch && <AffinityWhy chosen={[visitors.swatch.id]} />}
```

`visitorsCardValues` is the starter's helper in `app/lib/affinity.ts` (the values in stock of the swatch option and of the others, each passed through `visitorOptionValues`); copy it. The badge lies over the card's picture, so a card that gets it after hydration moves nothing. A card notes nothing: the colour it shows gives no points, and a product page opened on it gives its option values none either (the variant a page opens on is no choice).
