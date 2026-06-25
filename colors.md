# Color Palette

51fifteen's identity is anchored by a single, confident **deep navy** carried by the logo
and UI, set against clean white and supported by quiet neutrals. The result reads as
sophisticated, calm, and timeless — luxury without flash.

## Core palette (confirmed from the site & logo)

| Swatch | Name | HEX | RGB | Role |
|--------|------|-----|-----|------|
| 🟦 | **Brand Navy** | `#273959` | 39, 57, 89 | Primary brand color — logo, headings, key UI |
| 🟦 | **Navy (deep variant)** | `#233B61` | 35, 59, 97 | Secondary navy for depth, hovers, gradients |
| ⬛ | **Slate Gray** | `#474C5F` | 71, 76, 95 | Muted text, borders, secondary UI |
| ⬜ | **White** | `#FFFFFF` | 255, 255, 255 | Primary background, negative space |
| ⬛ | **Black** | `#000000` | 0, 0, 0 | True black for max contrast / photography |

> The site is built on WordPress/Elementor; its default editor palette (amber, cyan, vivid
> red, etc.) appears in the source but is **not** part of the brand — ignore those. The
> meaningful, repeated brand value is the navy `#273959`.

## Recommended supporting palette (inferred — fine-dining extension)

These are **not** literal site values; they are tasteful extensions consistent with the navy
core and upscale positioning. Use or override as desired.

| Swatch | Name | HEX | Role |
|--------|------|-----|------|
| 🟨 | **Champagne Gold** | `#C9A86A` | Accent for luxury moments — rules, icons, CTA highlights |
| 🟫 | **Warm Brass** | `#A8853E` | Deeper gold for hover/pressed accent states |
| ⬜ | **Ivory / Cream** | `#F6F2EA` | Warm off-white background alternative to pure white |
| ⬜ | **Stone Gray** | `#E5E3DD` | Subtle dividers, card backgrounds |

## Usage guidance

- **Dominant:** White/ivory backgrounds with **navy** type and structure — keep it airy.
- **Accent sparingly:** Gold only for emphasis (one CTA, a thin rule, an icon). Overuse
  cheapens the elegance.
- **Photography:** Let rich food/interior imagery carry color; UI stays navy + neutral so
  the plates and the space are the heroes.
- **Dark mode / hero:** Deep navy (`#233B61`/`#273959`) backgrounds with white type and a
  single gold accent reads as evening / cocktails / live music.

## Contrast / accessibility

- Navy `#273959` on white → contrast ratio ~10.9:1 ✅ (AAA for normal text).
- White on Navy `#273959` → same ~10.9:1 ✅.
- Gold `#C9A86A` on navy → use for large/decorative elements; verify ~3:1+ before using on
  small body text.

## Tokens

```css
:root {
  --color-navy:        #273959;
  --color-navy-deep:   #233B61;
  --color-slate:       #474C5F;
  --color-white:       #FFFFFF;
  --color-black:       #000000;
  /* inferred accents */
  --color-gold:        #C9A86A;
  --color-brass:       #A8853E;
  --color-ivory:       #F6F2EA;
  --color-stone:       #E5E3DD;
}
```
