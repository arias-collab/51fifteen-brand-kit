# Typography

The 51fifteen site uses a curated mix of an elegant script, a refined condensed/wide
sans-serif system, and a clean utility sans. The pairing creates a "fine-dining editorial"
feel: expressive display type over highly legible, airy body text.

## Typefaces in use (from the live site)

| Role | Typeface | Notes |
|------|----------|-------|
| Display / accent | **Marion (Regular)** | A refined serif used for elegant display moments. |
| Headlines / nav | **Acumin Pro Semi Condensed** | Adobe Acumin — modern humanist sans, used condensed for headings. |
| Light display / hero | **Acumin Pro Wide / Thin** | Wide + thin weights for spacious, luxe hero and section type. |
| Body / UI | **Roboto (Thin/Light)** | Loaded full-weight (100–900) via Google Fonts; used light for body & UI. |

CSS variables found on the site:

```
--wp--preset--font-family--marion-regular
--wp--preset--font-family--acumin-pro-semi-condensed
--wp--preset--font-family--acumin-pro-wide-thin
--wp--preset--font-family--roboto-thin
```

> The **logo wordmark itself** is custom lettering: an elegant slab/serif "51" beside a
> flowing connected script "fifteen". Treat it as artwork, not a system font (see `logo.md`).

## Recommended roles & pairing for Claude Design

- **Hero / brand statements:** Acumin Pro Wide, Thin weight, generous letter-spacing, large
  sizes. Reserve **Marion** serif for the most elegant accent lines (e.g. "Elevate your
  dining experience").
- **Headings (H1–H3):** Acumin Pro Semi Condensed, medium weight, often uppercase or
  small-caps for menu sections and navigation.
- **Body copy:** Roboto Light/Regular, comfortable line-height (1.6–1.8), restrained sizes.
- **Micro / labels (hours, captions, tags):** Roboto, uppercase, wide letter-spacing.

## Pairing principles

1. **Contrast in feeling, not chaos:** one expressive face (Marion / script logo) against
   two neutral workhorses (Acumin Pro, Roboto).
2. **Lean light:** thin and light weights dominate to signal refinement and space.
3. **Letter-spacing as luxury:** tracked-out uppercase for labels and section dividers.

## Fallback stacks

```css
/* Display / headings */
font-family: "acumin-pro-wide", "acumin-pro-semi-condensed",
             "Marion", Georgia, "Times New Roman", serif;

/* Body / UI */
font-family: "Roboto", "Helvetica Neue", Arial, system-ui, sans-serif;
```

### Open-source substitutes (if Acumin/Marion are unavailable)

- Acumin Pro → **Archivo** / **Barlow Semi Condensed** (sans, condensed/wide options)
- Marion → **Cormorant Garamond** / **EB Garamond** (elegant serif)
- Roboto → Roboto is itself open-source (Google Fonts)
