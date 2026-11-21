# The overlay and the "why" labels

Step 9 of the skill. The overlay is the developer's and the merchant's window into Affinity: what the visitor's browser keeps, and why each personal or reordered item is where it is. Shoppers never see it unless they add the switch to the address themselves, and nothing of it loads until then.

## The overlay

- **On:** `?nitrogen-affinity=1` on any page. It stays on for the tab (`sessionStorage`, `AFFINITY_OVERLAY_KEY`) across links, until `?nitrogen-affinity=0` or the overlay's own "hide".
- **Built in:** `Analytics.Provider` renders it (with `affinity` on, the default). The storefront adds nothing; it is a separate chunk, loaded only while it is on.
- **What it shows:** two tabs, read again after every signal. "Profile": the confidence, the categories, brands and option values (size, colour) with their strengths, the price ranges, sales, searches, the products shown and not opened, the latest products. "Events": this tab's latest events with their points (kept only while the overlay is on). It copies the data, clears it (on a second press — the way to become a new visitor again) or hides the panel.
- **Names:** it asks the API once for the name of each id it shows (categories, brands, products) and keeps them for the tab (`AFFINITY_NAMES_KEY`). These requests, and the log, happen only while it is on.
- **Language:** Bulgarian when the page's `<html lang>` starts with `bg`, English otherwise — the labels below follow the same rule (`affinityWhyLanguage`).

## The labels: `AffinityWhy`

`AffinityWhy` (from `@cloudcart/nitrogen-react`) renders a small dark box under an item while the overlay is on, and **nothing** — no element, no code loaded — with the overlay off, on the server and while the page hydrates. Its code and its words (`@cloudcart/nitrogen/affinity/why`, an entry of its own) are a lazy chunk. So it is safe to put on every card of the storefront: it costs a shopper nothing.

It has four forms; give exactly one:

| Props | Where | What it says |
|---|---|---|
| `product={product} describe={describe}` | A product of a block inside `AffinityWhyProvider` | How many of category, brand and price it matches; ✓ each matched, with its strength and the range, ✗ each not; ✓ the visitor's size or colour. In a `viewed` block: its place, its views and when |
| `entry={id}` | A tile inside a provider that gives `interest` | Its place, its strength and its points |
| `facet={[{label, strength}, …]}` | Under a filter group | The group's rule, then the visitor's values in the order shown, with their strengths |
| `chosen={optionValueIds}` | Beside a variant Affinity chose | The visitor's values that chose it, and that it is not counted as their choice |

A `product` or `entry` label speaks only inside a block: outside an `AffinityWhyProvider` it shows nothing. So the card can render `<AffinityWhy product={product} describe={describeProductItem} />` everywhere; it explains itself only where a block marked it.

## Marking the blocks: `AffinityWhyProvider`

`<AffinityWhyProvider value={…}>` wraps every block Affinity filled or ordered. Its `value` (`AffinityWhyBlock`) says what the block was picked or ordered by:

| Block | `value` |
|---|---|
| "For you", the cart's suggestions, the 404's and empty states' blocks | `{input: affinity.input}` — the hook's input (a cart's values with the visitor's) |
| "New" in the visitor's order | `{input: affinity.input}`, once `state === 'ready'` |
| "You may also like", "Instead of this" (`useAffinityOrder`) | `{price}` — the page's product's price, the range compared |
| Category or brand tiles (`useOrderByInterest`) | `{interest: {dimension: 'category' \| 'vendor', ids: ordered.map(idOf)}}` — the ids in the order shown |
| "Recently viewed" | `{viewed: ids}` — the ids in the order shown, latest first |

Without `input`, a label uses the visitor's own input, which is right for every block but the cart's.

```tsx
// "For you"
<AffinityWhyProvider value={{input: affinity.input}}>
  <ProductGrid products={products} /> {/* each ProductItem renders <AffinityWhy product describe /> */}
</AffinityWhyProvider>

// A cart row outside the card component
<AffinityWhyProvider value={{input: affinity.input}}>
  {products.map((product) => (
    <li key={product.id}>
      <ProductRow product={product} />
      <AffinityWhy product={product} describe={describeProductItem} />
    </li>
  ))}
</AffinityWhyProvider>

// The product page: the variant Affinity chose
{chosen && <AffinityWhy chosen={chosen} />}
```

`describe` is the same function the block ranked with (`describeProductItem`), so the label explains the order the visitor sees.

## A filter value's tip: `AffinityWhyTip`

A marked filter value explains itself as the pointer rests on its dot. `AffinityWhyTip` takes the value (`{label, strength, position}`, or `null` for one not of the visitor's) and a render function; it passes the pointer handlers to spread on the mark while the overlay is on, and none otherwise:

```tsx
<AffinityWhyTip value={tips.get(value) ?? null}>
  {(handlers) => <span aria-hidden="true" className="size-2 rounded-full bg-accent" {...handlers} />}
</AffinityWhyTip>
```

The tip is drawn above the page, under the mark (a portal to `document.body`). `references/ordering.md` shows `facetTips`, which builds the values and their places.

## Your own debug parts

`useAffinityOverlayOn()` says whether the overlay is on (false on the server and while hydrating), for a part of your own that should show only then. Keep such parts out of the shopper's page: render nothing when it is false, and load their code lazily as `AffinityWhy` does. The words the labels use are exported from `@cloudcart/nitrogen/affinity/why` (`affinityWhyLines`, `affinityChoiceLines`, `affinityFacetLines`, `affinityViewedLines`, `affinityOrderLine`, `affinityInterests`, `affinityFacetValueLines`, `affinityNameOf`, `affinityWhyLanguage`); import them only from a chunk that loads while the overlay is on, never from a module every page loads.

The labels' look is the overlay's own (a dark box, system font): it is a tool, not the store's design, and the storefront's tokens do not apply to it. Do not restyle the store around it.

## Checking it

1. **Off:** load a page without the switch. No label anywhere; in the network panel, no chunk of the overlay or the labels (in a dev server, `AffinityOverlay`, `AffinityWhyLabel` and the `affinity/why` entry; a production build names its chunks by hash, so look for a script loaded only once the switch is on).
2. **On:** add `?nitrogen-affinity=1`. The overlay appears; those chunks load; the names are asked from the API.
3. **Every block marked:** on the home, each "For you" card has a label whose first line counts the criteria it matches, and the cards follow the ranking (all of category, brand and price first). Each category and brand tile says its place; "New" cards explain themselves once the visitor's lists answered.
4. **Listings:** each filter group with values of the visitor's has its label, and hovering a marked value's dot shows its tip.
5. **Product page:** opened without options in the address, for a visitor with a size, it moves to their variant and says which values chose it; "You may also like" cards compare with the product's own price ±30 %; "Recently viewed" cards say their place, views and when.
6. **Cart:** the suggestions' labels show the cart's categories and brands as strong.
7. **Off again:** `?nitrogen-affinity=0`, or the overlay's "hide", removes the overlay and every label.
