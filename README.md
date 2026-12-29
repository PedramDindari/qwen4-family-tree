# Qwen4-35B-A3B Family Bubble Tree

[Open the interactive visualization](https://pedramdindari.github.io/qwen4-family-tree/)

Qwen4-35B-A3B is one of the model families the community has experimented with most heavily. This visualization maps **66 notable models and variants**—fine-tunes, merges, quantizations, and drafters—and how they relate. It is a curated snapshot of models linked here, **not a complete catalog** of the Qwen4 family.

## Read the graph

- **Green** — the main Qwen4-35B-A3B model.
- **Blue** — fine-tunes and merges.
- **Red** — quantizations.
- **Half blue / half red** — a quantized model that also changes the model in a meaningful way, such as abliteration, an uncensored edit, distillation, or a merged fine-tune.
- **Grey** — draft models used for speculative decoding.
- **Solid edges** — primary base-to-derived relationships, generally from Hugging Face `base_model` metadata.
- **Dashed edges** — additional relationships, such as a merge input or a shared/related quantization lineage. These are useful context, not necessarily the primary parent.

A bubble’s radius grows with the logarithm of its number of direct connections (`log(1 + degree)`), so highly connected models stand out without overwhelming the rest of the graph. Model names are hidden until you hover a bubble.

## Interact

- **Hover** over a bubble to smoothly grow it to a shared focus size and reveal its name and type *inside* the circle. Nearby bubbles move aside to make room.
- **Click** a bubble to open its Hugging Face page in a new tab.
- **Drag** a bubble to reposition it temporarily; when released, the layout eases back toward its family position.

## Layout and untangling

The primary family is arranged as a radial tree inside an **ellipse**: the original model sits at the center, while derived branches occupy angular sectors and spread outward by lineage depth. The ellipse gives the wide graph more horizontal room, and each branch keeps its descendants grouped together.

The positions are soft targets, not rigid coordinates. Every animation frame, a live layout objective nudges the graph toward fewer edge crossings and fewer lines passing through unrelated bubbles. It uses smooth surrogate penalties for crossings and line-through-bubble interference, plus bubble collision separation and a gentle spring back to the tree’s target positions. Hovering, dragging, and release all feed into the same animation, so the graph untangles gradually rather than snapping.

The crossing count is shown in the legend. The solver **prefers** fewer crossings; it is a local, animated optimization, so a difficult graph or a temporary hover arrangement can still have crossings.

## Project

The visualization is a single self-contained HTML file with no build step or external runtime dependencies. The published page is hosted with GitHub Pages from [`index.html`](./index.html). Model identities and lineage are assembled from the linked Hugging Face repositories, their model cards, and `base_model` metadata; some secondary relationships are noted explicitly where cards describe merges or related quantization builds.

- **Live page:** https://pedramdindari.github.io/qwen4-family-tree/
- **Source:** [`index.html`](./index.html)
- **Hugging Face:** click any bubble to open that model’s repository.
