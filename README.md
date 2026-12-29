# Qwen4-35B-A3B Family Bubble Tree

<p align="center"><img src="qwen-color.png" alt="Qwen logo" width="120"></p>

[Open the interactive visualization](https://pedramdindari.github.io/qwen4-family-tree/)

Qwen4-35B-A3B is one of the model families the community has experimented with most heavily. This visualization maps **67 notable models and variants**—fine-tunes, merges, quantizations, and drafters—and how they relate. It is a curated snapshot of models linked here, **not a complete catalog** of the Qwen4 family.

## Read the graph

- **Green** — the main Qwen4-35B-A3B model.
- **Blue** — fine-tunes and merges.
- **Red** — quantizations.
- **Half blue / half red** — a quantized model that also changes the model in a meaningful way, such as expert pruning (MoNE20), abliteration, an uncensored edit, distillation, or a merged fine-tune.
- **Grey** — draft models used for speculative decoding.
- **Shimmering gold halo** — the repository includes a standalone LoRA/adapter weight file no larger than 1 GiB; the model bubble itself may be a full model or a quantization.
- **Solid edges** — primary base-to-derived relationships, generally from Hugging Face `base_model` metadata.
- **Dashed edges** — additional relationships, such as a merge input or a shared/related quantization lineage. These are useful context, not necessarily the primary parent.

A bubble’s radius grows with the logarithm of its number of direct connections (`log(1 + degree)`), so highly connected models stand out without overwhelming the rest of the graph. Model names are hidden until you hover a bubble.

## Interact

- **Hover** over a bubble to smoothly grow it to a shared focus size and reveal its name and type *inside* the circle. Nearby bubbles move aside to make room.
- **Click** a bubble to open its Hugging Face page in a new tab.
- **Drag** a bubble to reposition it. Releasing keeps the new location as that bubble’s target position; it does **not** automatically return to its original family position.

## Layout and untangling

The initial targets form a radial tree inside an **ellipse**: the original model sits at the center, while derived branches are assigned angular sectors and spread outward by lineage depth. The ellipse gives the wide graph more horizontal room. These are preferred positions rather than fixed lanes, so the live layout can move bubbles away from them to make room or reduce visual collisions.

Every animation frame, a live layout objective nudges the graph toward fewer edge crossings and fewer lines passing through unrelated bubbles. It uses smooth surrogate penalties for crossings and line-through-bubble interference, plus bubble collision separation and a gentle spring toward each bubble’s current target. Hovering temporarily pushes nearby bubbles aside; when the pointer leaves, those displaced bubbles ease toward their family targets. Dragging is different: the dragged bubble’s target is updated to its new location, so it remains there after release while the rest of the layout continues to settle and untangle.

The crossing count is shown in the legend. The solver **prefers** fewer crossings; it is a local, animated optimization, so a difficult graph or a temporary hover arrangement can still have crossings.

## Project

The visualization is a single self-contained HTML file with no build step or external runtime dependencies. The published page is hosted with GitHub Pages from [`index.html`](./index.html). Model identities and lineage are assembled from the linked Hugging Face repositories, their model cards, and `base_model` metadata; some secondary relationships are noted explicitly where cards describe merges or related quantization builds.

- **Live page:** https://pedramdindari.github.io/qwen4-family-tree/
- **Source:** [`index.html`](./index.html)
- **Hugging Face:** click any bubble to open that model’s repository.
