# Mimic Multiplayer brand assets

Use these files to link to Mimic Multiplayer, feature it in a project, or write about it.

## Logos

All logos have transparent backgrounds and work on light and dark pages. Choose the full logo when the name Mimic needs context.

| Preview | Best for | Download |
| --- | --- | --- |
| <img src="../../brand/logo/mimic_m_multiplayer.svg" alt="Mimic Multiplayer full logo" width="200"> | README headers, project pages and cards | [SVG](https://shilo.github.io/mimic/brand/logo/mimic_m_multiplayer.svg) · [PNG](https://shilo.github.io/mimic/brand/logo/mimic_m_multiplayer.png) |
| <img src="../../brand/logo/mimic_multiplayer.svg" alt="Mimic Multiplayer logo with the network-shaped mascot" width="200"> | Wide banners | [SVG](https://shilo.github.io/mimic/brand/logo/mimic_multiplayer.svg) · [PNG](https://shilo.github.io/mimic/brand/logo/mimic_multiplayer.png) |
| <img src="../../brand/logo/mimic_m.svg" alt="Mimic short logo" width="180"> | Navigation bars, footers and lists of tools | [SVG](https://shilo.github.io/mimic/brand/logo/mimic_m.svg) · [PNG](https://shilo.github.io/mimic/brand/logo/mimic_m.png)<br>Flat lettering [SVG](https://shilo.github.io/mimic/brand/logo/mimic_m_flat.svg) · [PNG](https://shilo.github.io/mimic/brand/logo/mimic_m_flat.png) |
| <img src="../../brand/logo/mimic.svg" alt="Mimic short logo with the network-shaped mascot" width="180"> | The short name beside the network-shaped mascot | [SVG](https://shilo.github.io/mimic/brand/logo/mimic.svg) · [PNG](https://shilo.github.io/mimic/brand/logo/mimic.png)<br>Flat lettering [SVG](https://shilo.github.io/mimic/brand/logo/mimic_flat.svg) · [PNG](https://shilo.github.io/mimic/brand/logo/mimic_flat.png) |

## Icons

The icons show **Mimo**, the shapeshifting mascot. They have transparent backgrounds.

| Preview | Best for | Download |
| --- | --- | --- |
| <img src="../../brand/icon/mimic.svg" alt="Mimic network-shaped icon" width="72"> | Avatars, launchers and square links | [SVG](https://shilo.github.io/mimic/brand/icon/mimic.svg) · [PNG 700 px](https://shilo.github.io/mimic/brand/icon/mimic.png) |
| <img src="../../brand/icon/mimic_invert.svg" alt="Mimic inverted icon" width="72"> | Mimic Mint backgrounds | [SVG](https://shilo.github.io/mimic/brand/icon/mimic_invert.svg) · [PNG 700 px](https://shilo.github.io/mimic/brand/icon/mimic_invert.png) |
| <img src="../../brand/icon/mimic_m.svg" alt="Mimic M-shaped icon" width="72"> | Places where the icon stands in for the letter M | [SVG](https://shilo.github.io/mimic/brand/icon/mimic_m.svg) · [PNG 700 px](https://shilo.github.io/mimic/brand/icon/mimic_m.png) |

## Social preview

The website and the GitHub repository share this 1280 × 640 image. [Download PNG](https://shilo.github.io/mimic/brand/social/og.png).

<img src="../../brand/social/og.png" alt="The Mimic Multiplayer logo above the line Clone-and-play multiplayer for Godot" width="640">

## Colors

| Name | Hex | Use |
| --- | --- | --- |
| Mimic Mint | `#65E6B8` | Mimo, lettering, buttons, links and active states |
| Midnight Ink | `#10212B` | Outlines, face, headers and text on light pages |
| Muted Text | `#49616B` | Secondary text |
| Mimic Slate | `#537D78` | Flat lettering and the MULTIPLAYER line |
| Soft Mint | `#E9FFF7` | Callouts, highlights and the social preview background |

## Link to Mimic Multiplayer

Save the full logo in your site's `/brand/` folder.

```html
<a href="https://shilo.github.io/mimic/">
  <img src="/brand/mimic_m_multiplayer.svg" alt="Mimic Multiplayer" width="224" height="110">
</a>
```

For a square link, save `mimic.svg` from the icons table in the same folder.

```html
<a href="https://shilo.github.io/mimic/">
  <img src="/brand/mimic.svg" alt="Mimic Multiplayer" width="48" height="48">
</a>
```

## Usage guidelines

- Write **Mimic Multiplayer** for the full name and **Mimic** for the short name. The mascot is **Mimo**.
- Leave at least the width of one of Mimo's eyes clear around the artwork.
- Keep the proportions and colors intact. Don't stretch, rotate, recolor or add effects to the artwork.
- Use a plain background with enough contrast. Use the inverted icon on Mimic Mint, and the icon alone if the name would be too small.
- Don't use the artwork as your own mark or suggest that Mimic Multiplayer endorses or sponsors your project.

Mimic Multiplayer uses the [MIT license](https://github.com/Shilo/mimic/blob/main/LICENSE). For questions about the artwork, [open an issue](https://github.com/Shilo/mimic/issues/new).

---

## Maintaining the brand artwork

Mimo has two shapes with the same face, rounded body, mint fill and dark outline:

- **Network Mimo** looks like a soft connection graph and hints at peers and replication. It is the primary icon. Files without `_m` use it.
- **M-shaped Mimo** becomes the first letter of Mimic. Files with `_m` use it, so their lettering reads `IMIC`.

The masters live in `brand/icon/` and `brand/logo/`. Each SVG has a matching PNG in the same folder for tools that don't read SVG reliably. The documentation build copies both folders to the website.

Icon SVGs use a `512x512` viewBox with only Mimic Mint and Midnight Ink. The body outline is `12` units wide and the smile is `24`. The inverted icon keeps the same shape with a Midnight Ink body and a Mimic Mint border and face.

Logo SVGs use outlined Fredoka lettering, so no fonts need to be installed. The Midnight Ink stroke sits behind the mint letters with `paint-order: stroke fill` and renders at about `4px` when the logo is `700px` wide. The `MULTIPLAYER` line matches the width of the line above and stays flat Mimic Slate.

The website uses **Fredoka** for major headings and **Nunito Sans** for everything else. Keep normal text at a contrast of at least `4.5:1`, and large text, icons and controls at `3:1`. Mint is an accent, not a color for small text on white.

The social preview's master is `brand/social/og.svg`, with its lettering converted to paths. After editing it, export the PNG from the repository root.

```sh
npx @resvg/resvg-js-cli brand/social/og.svg brand/social/og.png
```

After deploying, upload that exact PNG under **Settings → General → Social preview** on GitHub. Every documentation page already references the hosted image.
