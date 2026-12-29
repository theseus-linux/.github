# Theseus Linux Brand Assets

Official vector marks, wordmarks, color tokens, and preview sheets for **Theseus Linux**.

<p align="center">
  <img src="brand-sheet.png" alt="Theseus Linux Brand Sheet" width="760">
</p>

## Color Palette

### Primary Palette (`theseus-logo.svg`, `theseus-mark.svg`)

| Role | Hex | Usage |
| --- | --- | --- |
| Deep Cobalt | `#0002E6` | Upper-left sail facet |
| Azure Blue | `#007EFD` | Upper-right sail facet |
| Mint Teal | `#04EBBD` | Lower hull facet |
| Ink (Light Mode) | `#07070E` | Wordmark on light backgrounds |
| Ink (Dark Mode) | `#FFFFFF` | Wordmark on dark backgrounds (`theseus-logo-dark.svg`) |

### Air Palette (`theseus-logo-air.svg`, `theseus-mark-air.svg`)

Softer, lower-saturation palette intended for subtle UI surfaces and light chrome:

| Role | Hex |
| --- | --- |
| Indigo Air | `#5252DD` |
| Sky Air | `#5D9CFF` |
| Seafoam Air | `#4BD6CF` |
| Air Ink | `#191D2B` |

## Available Vector Files (`svg/`)

| File | Description | Recommended Surface |
| --- | --- | --- |
| [`svg/theseus-logo.svg`](svg/theseus-logo.svg) | Primary color mark + dark wordmark | Light backgrounds |
| [`svg/theseus-logo-dark.svg`](svg/theseus-logo-dark.svg) | Primary color mark + white wordmark | Dark backgrounds |
| [`svg/theseus-logo-air.svg`](svg/theseus-logo-air.svg) | Air palette mark + slate wordmark | Soft UI surfaces |
| [`svg/theseus-logo-black.svg`](svg/theseus-logo-black.svg) | Solid `#000000` monochrome lockup | Light print / single-ink |
| [`svg/theseus-logo-white.svg`](svg/theseus-logo-white.svg) | Solid `#FFFFFF` monochrome lockup | Dark or saturated brand surfaces |
| [`svg/theseus-mark.svg`](svg/theseus-mark.svg) | Primary color symbol only (`400x264`) | Avatars, favicons, badges |
| [`svg/theseus-mark-air.svg`](svg/theseus-mark-air.svg) | Air palette symbol only | UI icons |
| [`svg/theseus-mark-black.svg`](svg/theseus-mark-black.svg) | Solid `#000000` symbol | Monochrome light |
| [`svg/theseus-mark-white.svg`](svg/theseus-mark-white.svg) | Solid `#FFFFFF` symbol | Monochrome dark / cobalt |

## Raster Previews

- [`preview.png`](preview.png) — Clean horizontal wordmark lockup on white background.
- [`brand-sheet.png`](brand-sheet.png) — Overview sheet showing primary lockup alongside dark, light, and cobalt mark treatments.

## Usage Guidelines

- Keep the SVG aspect ratios (`1254:264` for lockups, `400:264` for marks) intact; do not stretch, rotate, or recolor individual facets outside the defined palettes.
- Leave clear space around the mark equal to at least half the height of the capital **T** in the wordmark.
- Prefer SVG over raster PNGs wherever scalable rendering is supported.
