# AgentOps visual identity

**Span Return · v1 proposal.** The open curve is a parent run. The shorter bar inside it is a child span, like a model request or tool call. Reading the three sloped ends from top to bottom gives the mark the stepped edge of a trace waterfall.

![AgentOps identity sheet with color palette, horizontal logo and icon-size proofs](preview.png)

[Visual guide (PDF)](brand-guide.pdf) · [Compare the three mark studies](studies/comparison.svg)

## What to use

| Placement | Artwork | Delivery |
| --- | --- | --- |
| Product header, article or slide | [Light lockup](identity/lockup-light.svg) · [Dark lockup](identity/lockup-dark.svg) | Transparent SVG with outlined lettering. PNG fallbacks are [light](identity/lockup-light-1070.png) and [dark](identity/lockup-dark-1070.png). |
| Name only | [Light wordmark](identity/wordmark-light.svg) · [Dark wordmark](identity/wordmark-dark.svg) | Outlined lettering for a placement that already carries the symbol |
| Square layout with room for the name | [Light stacked logo](identity/stacked-light.svg) · [Dark stacked logo](identity/stacked-dark.svg) | Centered symbol and wordmark |
| Project avatar or legend | [Light mark](identity/mark-light.svg) · [Dark mark](identity/mark-dark.svg) | Use at 24 px and up. Transparent 512 px PNGs are [light](identity/mark-light-512.png) and [dark](identity/mark-dark-512.png). |
| Toolbar or native project pill | [Light micro](identity/micro-light.svg) · [Dark micro](identity/micro-dark.svg) | Use the micro at 16–23 px, followed by the text “AgentOps” when a label is needed. |
| One-color printing or inversion | [Black mark](identity/mark-black.svg) · [White mark](identity/mark-white.svg) · [Black lockup](identity/lockup-black.svg) · [White lockup](identity/lockup-white.svg) | Solid shapes with transparent spaces |
| Repository | [Light banner](github/readme-light.svg) · [Dark banner](github/readme-dark.svg) · [Social preview PNG](github/social-preview.png) · [Social source](github/social-preview.svg) | 1280 × 336 banners and a 1280 × 640 social image |
| Portfolio | [Gallery card](portfolio/card.svg) · [Desktop hero](portfolio/hero.svg) · [Mobile hero](portfolio/hero-mobile.svg) · [Social card](portfolio/social-card.svg) | Editable sources and [seven publication variants](portfolio/asset-registry.json) |
| Rendered project pill | [Light pill](portfolio/pill-light.svg) · [Dark pill](portfolio/pill-dark.svg) | Mark followed by name, 152 × 44 |
| Browser and home screen | [Favicon SVG](web/favicon.svg) · [ICO](web/favicon.ico) · [App icon source](web/app-icon.svg) · [Touch icon](web/apple-touch-icon.png) · [Manifest](web/site.webmanifest) | ICO includes 16, 32 and 48 px frames. The touch icon is 180 px. The manifest uses 192 and 512 px PNGs. |

“Light” and “dark” name the background that receives the asset. Give the symbol a margin at least as wide as its inner bar is thick, one sixth of the symbol canvas. For horizontal lockups, use the same margin measured from the symbol. Switch to the micro and a live text label when the full lockup would be narrower than 120 px. Keep its open side facing left.

## Color and type

| Color | Hex | Role |
| --- | --- | --- |
| Plum | `#271D2B` | Dark field, primary lettering and light-theme mark |
| Ivory | `#FAF4EA` | Light field, reversed lettering and dark-theme mark |
| Persimmon | `#FF764F` | Dark-theme span, large gallery field |
| Oxide | `#A43821` | Light-theme span and accent text |
| Muted plum | `#695561` | Secondary text on ivory |
| Dust | `#CEBEC6` | Secondary text and guides on plum |

Set interface copy in Geist and identifiers, durations and units in Geist Mono. The outlined wordmark uses Geist Semibold with tightened spacing. For browser text, use Helvetica Neue or Arial as sans fallbacks and Menlo or Consolas for monospace. Use the deep oxide accent for text on ivory. Reserve ivory on persimmon for large illustrative shapes. Use labels and shapes alongside color when showing run status.

The [CSS tokens](tokens/agentops.css) and [JSON palette](tokens/colors.json) use matching theme roles. Add `class="agentops-brand"` to a branded component. Set `data-ao-theme="dark"` to select the dark values. The [light](patterns/span-light.svg) and [dark](patterns/span-dark.svg) 40 × 48 px timing tiles repeat on illustrations.

## Words and examples

Write **AgentOps** with capital A and O. Use **Agent tracing and evaluation** as the short descriptor. The illustration headline is **Inside an agent run.**

For a case study or repository listing, use “AgentOps records the model calls and tools behind an agent response so engineers can follow a run from request to result.” Describe a failure by naming the step and the evidence. For example, “The weather tool timed out on the second call.” Label sample traces as examples. Use recorded evidence when reporting evaluation scores, cost or latency.

## Placement

The branch README uses the two themed banners. The separate GitHub social image is ready for the repository’s **Settings → Social preview** upload. [GitHub social preview documentation](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/customizing-your-repositorys-social-media-preview)

The portfolio card is text-free so the surrounding title stays prominent. Use empty alt text when the same link already names AgentOps. Use the registry’s descriptive alt text for a standalone card. The mobile hero has its own square composition.

| Placement | Export files in `portfolio/` | Shape |
| --- | --- | --- |
| Gallery card | [480](portfolio/card-480.webp) · [800](portfolio/card-800.webp) · [1200](portfolio/card-1200.webp) | 4:3 WebP |
| Desktop case study | [960](portfolio/hero-960.webp) · [1600](portfolio/hero-1600.webp) | 16:9 WebP |
| Mobile case study | [800](portfolio/hero-mobile-800.webp) | Square WebP |
| Open Graph | [Social image](portfolio/social-card.png) | 1200 × 630 PNG |

The registry proposes `images/projects/agentops/v1/` as the R2 prefix. Each entry gives the local file, object key, dimensions, byte size and alt text. After publication, use the site’s asset origin for the card and hero image sets. Use the absolute published PNG URL for `og:image`.

For a standalone AgentOps web surface, serve the contents of `web/` together so the manifest’s relative icon paths resolve. A host that serves them at `/brand/` can use the following tags.

```html
<link rel="icon" href="/brand/favicon.ico" sizes="16x16 32x32 48x48">
<link rel="icon" href="/brand/favicon.svg" sizes="any" type="image/svg+xml">
<link rel="apple-touch-icon" href="/brand/apple-touch-icon.png" sizes="180x180">
<link rel="manifest" href="/brand/site.webmanifest">
```

## Direction studies

The kit develops [Span Return](studies/span-return.svg). [Trace Lens](studies/trace-lens.svg) centers attention on one event. [Twin Run](studies/twin-run.svg) aligns two profiles to suggest a version comparison. The [comparison sheet](studies/comparison.png) shows each at display size and at 16, 24 and 32 px.
