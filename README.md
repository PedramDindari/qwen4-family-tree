# Qwen4-35B-A3B Family Bubble Tree

<p align="center"><img src="qwen-color.png" alt="Qwen logo" width="120"></p>

[Open the interactive visualization](https://pedramdindari.github.io/qwen4-family-tree/)

Qwen4-35B-A3B is one of the model families the community has experimented with most heavily. This visualization maps **71 notable models and variants**—fine-tunes, merges, quantizations, and drafters—and how they relate. It is a curated snapshot of models linked here, **not a complete catalog** of the Qwen4 family.

## Read the graph

- **Green** — the main Qwen4-35B-A3B model.
- **Blue** — fine-tunes and merges.
- **Red** — quantizations.
- **Half blue / half red** — a quantized model that also changes the model in a meaningful way, such as expert pruning (MoNE20), abliteration, an uncensored edit, distillation, or a merged fine-tune.
- **Grey** — draft models used for speculative decoding.
- **Shimmering gold halo** — the repository includes a standalone LoRA/adapter weight file no larger than 1 GiB; the model bubble itself may be a full model or a quantization.
- **Solid edges** — primary base-to-derived relationships, generally from Hugging Face `base_model` metadata.
- **Dashed edges** — additional relationships, such as a shared/related quantization lineage. These are useful context, not necessarily the primary parent. Uni-Merge's component edges are primary solid connections, drawn and treated like other primary edges.

A bubble’s radius grows with the logarithm of its number of direct connections (`log(1 + degree)`), so highly connected models stand out without overwhelming the rest of the graph. Model names are hidden until you hover a bubble; on mobile/touchscreen browsers they are always shown (see below).

## Interact

- **Hover** over a bubble to smoothly grow it to a shared focus size and reveal its name and type *inside* the circle. Nearby bubbles move aside to make room.
- **Click** a bubble to open its Hugging Face page in a new tab.
- **Drag** a bubble to reposition it. Releasing keeps the new location as that bubble’s target position; it does **not** automatically return to its original family position.
- **On mobile or touchscreen browsers** (detected from touch capability/mobile user agent, not screen shape), the whole canvas is zoomable: **pinch** to zoom in/out around your fingers, and **drag** to pan the canvas (dragging never moves bubbles). **Tap** a bubble to open its Hugging Face page. Touch labels are shortened to just the model name after `/` (no creator, type, or note text), and a label is shown only while its bubble is large enough on screen — zoom in and labels appear, zoom back out and they hide; the canvas transform scales the text, so fonts never resize.

## Layout and untangling

The initial targets form a radial tree inside an **ellipse**: the original model sits at the center, while derived branches are assigned angular sectors and spread outward by lineage depth. The ellipse gives the wide graph more horizontal room. These are preferred positions rather than fixed lanes, so the live layout can move bubbles away from them to make room or reduce visual collisions.

Every animation frame, a live layout objective nudges the graph toward fewer edge crossings and fewer lines passing through unrelated bubbles. It uses smooth surrogate penalties for crossings and line-through-bubble interference, plus bubble collision separation and a gentle spring toward each bubble’s current target. Hovering temporarily pushes nearby bubbles aside; when the pointer leaves, those displaced bubbles ease toward their family targets. Dragging is different: the dragged bubble’s target is updated to its new location, so it remains there after release while the rest of the layout continues to settle and untangle.

Dashed secondary edges are excluded from the crossing loss altogether, so they do not force bubbles into asymmetric positions just to untangle those chords; the crossing objective applies to solid edges only. The crossing count in the legend likewise counts solid-edge crossings only. The solver still **prefers** fewer crossings among solid edges, but it is a local, animated optimization, so a difficult graph or a temporary hover arrangement can still have crossings. On mobile/touchscreen, the tree is laid out in a world matching the aspect ratio of the area between the header and footer overlays (like on desktop) and fitted into that area, so pinch-zooming reveals it at desktop-like proportions instead of squeezing it into the small viewport.

## Models

All 71 models shown in the visualization, sorted by all-time Hugging Face downloads.

| Name | Creator | Downloads (all time) |
|---|---|---:|
| [Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | [unsloth](https://huggingface.co/unsloth) | 48,935,010 |
| [Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | [AtomicChat](https://huggingface.co/AtomicChat) | 21,114,061 |
| [Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | [SC117](https://huggingface.co/SC117) | 12,648,693 |
| [Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | [ISTA-DASLab](https://huggingface.co/ISTA-DASLab) | 8,096,410 |
| [Qwen4-35B-A3B-Heretic-GGUF](https://huggingface.co/synthetic0x/Qwen4-35B-A3B-Heretic-GGUF) | [synthetic0x](https://huggingface.co/synthetic0x) | 5,845,572 |
| [Huihui-Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF) | [huihui-ai](https://huggingface.co/huihui-ai) | 4,832,295 |
| [Qwen4-35B-A3B-Unbound-GGUF](https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound-GGUF) | [nokeepai](https://huggingface.co/nokeepai) | 4,174,736 |
| [Qwen4-35B-A3B-Uncensored-Heretic-v3-GGUF](https://huggingface.co/OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v3-GGUF) | [OS-Software](https://huggingface.co/OS-Software) | 4,068,463 |
| [Qwen4-35B-A3B-Cyber-GGUF](https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF) | [sergiogmn](https://huggingface.co/sergiogmn) | 3,455,618 |
| [Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) | [strata-engine](https://huggingface.co/strata-engine) | 3,055,439 |
| [Qwen4-35B-A3B-uncensored-GGUF](https://huggingface.co/spellbreak/Qwen4-35B-A3B-uncensored-GGUF) | [spellbreak](https://huggingface.co/spellbreak) | 2,964,265 |
| [Swift-Qwen4-35B-A3B-GGUF](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B-GGUF) | [ukisai](https://huggingface.co/ukisai) | 1,985,456 |
| [Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF](https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF) | [banyohavlusu23](https://huggingface.co/banyohavlusu23) | 1,049,093 |
| [Qwen4-35B-A3B-CHiPS-Abliterated-GGUF](https://huggingface.co/Kujirachan/Qwen4-35B-A3B-CHiPS-Abliterated-GGUF) | [Kujirachan](https://huggingface.co/Kujirachan) | 868,618 |
| [Swift-Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B-GSQ-RCO-GGUF) | [ukisai](https://huggingface.co/ukisai) | 780,754 |
| [Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF) | [orcarouter](https://huggingface.co/orcarouter) | 620,271 |
| [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | [Qwen](https://huggingface.co/Qwen) | 600,651 |
| [Swift-Qwen4-35B-A3B-Uncensored-Heretic-GGUF](https://huggingface.co/OS-Software/Swift-Qwen4-35B-A3B-Uncensored-Heretic-GGUF) | [OS-Software](https://huggingface.co/OS-Software) | 581,187 |
| [Qwen4-35B-A3B-Uncensored-GSQ-RCO-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GSQ-RCO-GGUF) | [AtomicChat](https://huggingface.co/AtomicChat) | 450,084 |
| [Qwen4-35B-A3B-GGUF](https://huggingface.co/QUASAR-QAT/Qwen4-35B-A3B-GGUF) | [QUASAR-QAT](https://huggingface.co/QUASAR-QAT) | 446,625 |
| [Qwen4-35B-A3B-Unbound-Strata](https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound-Strata) | [nokeepai](https://huggingface.co/nokeepai) | 312,045 |
| [Qwen4-35B-A3B-Ora-GGUF](https://huggingface.co/oracomputing/Qwen4-35B-A3B-Ora-GGUF) | [oracomputing](https://huggingface.co/oracomputing) | 231,203 |
| [Agent-Venus-35BA3B-GGUF](https://huggingface.co/bartowski/Agent-Venus-35BA3B-GGUF) | [bartowski](https://huggingface.co/bartowski) | 229,364 |
| [Qwen4-35B-A3B-Uncensored-Strata-GSQ-RCO](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-Strata-GSQ-RCO) | [AtomicChat](https://huggingface.co/AtomicChat) | 186,446 |
| [Swift-Qwen4-35B-A3B-GGUF](https://huggingface.co/QUASAR-QAT/Swift-Qwen4-35B-A3B-GGUF) | [QUASAR-QAT](https://huggingface.co/QUASAR-QAT) | 139,826 |
| [Nail-Qwen4-35B-A3B-GGUF](https://huggingface.co/peculiar-ragdoll/Nail-Qwen4-35B-A3B-GGUF) | [peculiar-ragdoll](https://huggingface.co/peculiar-ragdoll) | 98,613 |
| [ThinkingCap-Qwen4-35B-A3B-GGUF](https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B-GGUF) | [bottlecapai](https://huggingface.co/bottlecapai) | 89,464 |
| [Cyber-Frost-35B-GGUF](https://huggingface.co/freakyskittle/Cyber-Frost-35B-GGUF) | [freakyskittle](https://huggingface.co/freakyskittle) | 84,046 |
| [Swift-Qwen4-35B-A3B-LiberShift-MACaQ-GGUF](https://huggingface.co/akumaburn/Swift-Qwen4-35B-A3B-LiberShift-MACaQ-GGUF) | [akumaburn](https://huggingface.co/akumaburn) | 64,140 |
| [Swift-Qwen4-35B-A3B-Abliterated-GGUF](https://huggingface.co/andrewting/Swift-Qwen4-35B-A3B-Abliterated-GGUF) | [andrewting](https://huggingface.co/andrewting) | 30,644 |
| [APUS-Reflex4-GGUF-Q4_K_M](https://huggingface.co/apus-ailab/APUS-Reflex4-GGUF-Q4_K_M) | [apus-ailab](https://huggingface.co/apus-ailab) | 28,348 |
| [Qwen4-35B-A3B-Uncensored](https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored) | [OpenUncensored](https://huggingface.co/OpenUncensored) | 28,089 |
| [LeanQwen-35B-A3B-GGUF](https://huggingface.co/headroomlabs/LeanQwen-35B-A3B-GGUF) | [headroomlabs](https://huggingface.co/headroomlabs) | 28,059 |
| [Qwen4-35B-A3B-Blackweave](https://huggingface.co/Phrourios/Qwen4-35B-A3B-Blackweave) | [Phrourios](https://huggingface.co/Phrourios) | 14,582 |
| [Qwen4-35B-A3B-DSpine2-b8](https://huggingface.co/tencent/Qwen4-35B-A3B-DSpine2-b8) | [tencent](https://huggingface.co/tencent) | 14,397 |
| [Uni-Merge-Qwen4-35B-A3B-General-10in1](https://huggingface.co/inclusionAI/Uni-Merge-Qwen4-35B-A3B-General-10in1) | [inclusionAI](https://huggingface.co/inclusionAI) | 14,320 |
| [Qwen4-35B-A3B-Thinkingless-GGUF](https://huggingface.co/Ash-Eriga/Qwen4-35B-A3B-Thinkingless-GGUF) | [Ash-Eriga](https://huggingface.co/Ash-Eriga) | 12,721 |
| [Swift-Qwen4-35B-A3B](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B) | [ukisai](https://huggingface.co/ukisai) | 11,987 |
| [Tenet-Qwen4-12B-A3B-UltraCompact-Terse-Unslop-v4-GGUF](https://huggingface.co/tenet-lab/Tenet-Qwen4-12B-A3B-UltraCompact-Terse-Unslop-v4-GGUF) | [tenet-lab](https://huggingface.co/tenet-lab) | 11,159 |
| [Agent-Venus-35BA3B-GGUF](https://huggingface.co/netprojects/Agent-Venus-35BA3B-GGUF) | [netprojects](https://huggingface.co/netprojects) | 11,110 |
| [Tenet-Qwen4-16B-A3B-Compact-Terse-Unslop-v4-GGUF](https://huggingface.co/tenet-lab/Tenet-Qwen4-16B-A3B-Compact-Terse-Unslop-v4-GGUF) | [tenet-lab](https://huggingface.co/tenet-lab) | 10,514 |
| [Qwen4-35B-A3B-Unbound-Lucid-GGUF](https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Unbound-Lucid-GGUF) | [banyohavlusu23](https://huggingface.co/banyohavlusu23) | 10,217 |
| [Qwen4-35B-A3B-Unbound](https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound) | [nokeepai](https://huggingface.co/nokeepai) | 10,216 |
| [Tenet-Qwen4-35B-A3B-Terse-Unslop-v4-GGUF](https://huggingface.co/tenet-lab/Tenet-Qwen4-35B-A3B-Terse-Unslop-v4-GGUF) | [tenet-lab](https://huggingface.co/tenet-lab) | 9,602 |
| [Tess-4.5-Qwen4-35B-A3B-GGUF](https://huggingface.co/migtissera/Tess-4.5-Qwen4-35B-A3B-GGUF) | [migtissera](https://huggingface.co/migtissera) | 8,768 |
| [Dark-Frost-35B-GGUF](https://huggingface.co/freakyskittle/Dark-Frost-35B-GGUF) | [freakyskittle](https://huggingface.co/freakyskittle) | 8,721 |
| [Agent-Venus-35BA3B](https://huggingface.co/inclusionAI/Agent-Venus-35BA3B) | [inclusionAI](https://huggingface.co/inclusionAI) | 7,776 |
| [ThinkingCap-Qwen4-35B-A3B-RCO-GGUF](https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B-RCO-GGUF) | [bottlecapai](https://huggingface.co/bottlecapai) | 6,615 |
| [Qwen4-35B-A3B-Dystopia-UNCENSORED-Turbo-Brilliance-2.0-200x-i1-GGUF](https://huggingface.co/mradermacher/Qwen4-35B-A3B-Dystopia-UNCENSORED-Turbo-Brilliance-2.0-200x-i1-GGUF) | [mradermacher](https://huggingface.co/mradermacher) | 6,162 |
| [Qwen4-35B-A3B-abliterated](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated) | [orcarouter](https://huggingface.co/orcarouter) | 5,896 |
| [Agent-Venus-35BA3B-VAL-APEX-MiniPlus-V3-GGUF](https://huggingface.co/IsValorum/Agent-Venus-35BA3B-VAL-APEX-MiniPlus-V3-GGUF) | [IsValorum](https://huggingface.co/IsValorum) | 5,379 |
| [Dark-Frost-35B-RCO-Imatrix-GGUF](https://huggingface.co/Zapdev-Labs/Dark-Frost-35B-RCO-Imatrix-GGUF) | [Zapdev-Labs](https://huggingface.co/Zapdev-Labs) | 5,235 |
| [Cyber-Frost-35B](https://huggingface.co/Blackfrost-AI/Cyber-Frost-35B) | [Blackfrost-AI](https://huggingface.co/Blackfrost-AI) | 4,522 |
| [Pack-of-Pups](https://huggingface.co/LoyalAI/Pack-of-Pups) | [LoyalAI](https://huggingface.co/LoyalAI) | 4,067 |
| [Ternary-Bonsai-3-35B-A3B-GGUF](https://huggingface.co/Tdamre/Ternary-Bonsai-3-35B-A3B-GGUF) | [Tdamre](https://huggingface.co/Tdamre) | 3,440 |
| [Qwen4-35B-A3B-StyleTune](https://huggingface.co/Gryphe/Qwen4-35B-A3B-StyleTune) | [Gryphe](https://huggingface.co/Gryphe) | 2,981 |
| [Qwen4-35B-A3B-Thinkingless](https://huggingface.co/Ash-Eriga/Qwen4-35B-A3B-Thinkingless) | [Ash-Eriga](https://huggingface.co/Ash-Eriga) | 2,773 |
| [Qwen4-35B-A3B-Cyber](https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber) | [sergiogmn](https://huggingface.co/sergiogmn) | 2,724 |
| [Dark-Frost-35B-GSQ-RCO-GGUF](https://huggingface.co/Cold-ServeLabs/Dark-Frost-35B-GSQ-RCO-GGUF) | [Cold-ServeLabs](https://huggingface.co/Cold-ServeLabs) | 2,565 |
| [Cyber-Frost-35B-DFlash2](https://huggingface.co/Blackfrost-AI/Cyber-Frost-35B-DFlash2) | [Blackfrost-AI](https://huggingface.co/Blackfrost-AI) | 2,512 |
| [ThinkingCap-Qwen4-35B-A3B](https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B) | [bottlecapai](https://huggingface.co/bottlecapai) | 2,038 |
| [Qwen4-35B-A3B-Heavy-Deckard-UNCENSORED-Turbo-Brilliance-2.0-200x](https://huggingface.co/DavidAU/Qwen4-35B-A3B-Heavy-Deckard-UNCENSORED-Turbo-Brilliance-2.0-200x) | [DavidAU](https://huggingface.co/DavidAU) | 1,435 |
| [Dark-Frost-35B](https://huggingface.co/Blackfrost-AI/Dark-Frost-35B) | [Blackfrost-AI](https://huggingface.co/Blackfrost-AI) | 988 |
| [Cyber-Frost-35B-DFlash2-GGUF](https://huggingface.co/freakyskittle/Cyber-Frost-35B-DFlash2-GGUF) | [freakyskittle](https://huggingface.co/freakyskittle) | 877 |
| [Swift-Qwen4-35B-A3B-Abliterated](https://huggingface.co/andrewting/Swift-Qwen4-35B-A3B-Abliterated) | [andrewting](https://huggingface.co/andrewting) | 672 |
| [Swift-Qwen4-35B-A3B-LiberShift](https://huggingface.co/akumaburn/Swift-Qwen4-35B-A3B-LiberShift) | [akumaburn](https://huggingface.co/akumaburn) | 609 |
| [Qwen4-35B-A3B-speculator.dflash2](https://huggingface.co/RedHatAI/Qwen4-35B-A3B-speculator.dflash2) | [RedHatAI](https://huggingface.co/RedHatAI) | 521 |
| [Qwen4-35B-A3B-Dystopia-UNCENSORED-Turbo-Brilliance-2.0-200x](https://huggingface.co/DavidAU/Qwen4-35B-A3B-Dystopia-UNCENSORED-Turbo-Brilliance-2.0-200x) | [DavidAU](https://huggingface.co/DavidAU) | 462 |
| [APUS-Reflex4-10M](https://huggingface.co/apus-ailab/APUS-Reflex4-10M) | [apus-ailab](https://huggingface.co/apus-ailab) | 385 |
| [Tess-4.5-Qwen4-35B-A3B](https://huggingface.co/migtissera/Tess-4.5-Qwen4-35B-A3B) | [migtissera](https://huggingface.co/migtissera) | 183 |
| [Qwen4-35B-A3B-MoNE20](https://huggingface.co/RedHatAI/Qwen4-35B-A3B-MoNE20) | [RedHatAI](https://huggingface.co/RedHatAI) | 158 |

## Project

The visualization is a single self-contained HTML file with no build step or external runtime dependencies. The published page is hosted with GitHub Pages from [`index.html`](./index.html). Model identities and lineage are assembled from the linked Hugging Face repositories, their model cards, and `base_model` metadata; some secondary relationships are noted explicitly where cards describe merges or related quantization builds.

- **Live page:** https://pedramdindari.github.io/qwen4-family-tree/
- **Source:** [`index.html`](./index.html)
- **Hugging Face:** click any bubble to open that model’s repository.
