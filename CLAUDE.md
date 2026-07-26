# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A pure static HTML/CSS recreation of the São Paulo metropolitan rail network map (Metrô/CPTM), drawn entirely with absolutely-positioned `<li>` elements — no SVG, no JavaScript, no build system, no package manager, no tests. Every station dot and route-segment stroke is a single `<li>` pixel-positioned via its own CSS rule.

- Entry point: `mapametrospcss.html` — open it directly in a browser, no server or build step needed.
- Shared visual rules: `css/reset.css` (Eric Meyer reset) then `css/styles.css` (base station/route/label styling).
- One CSS file per line/service, loaded after the shared files: `css/azul.css`, `css/verde.css`, `css/vermelha.css`, `css/amarela.css`, `css/lilas.css`, `css/rubi.css`, `css/diamante.css`, `css/esmeralda.css`, `css/turquesa.css`, `css/coralexp.css`, `css/coral.css`, `css/safira.css`, `css/prata.css`, `css/expresso.css`, `css/orca.css`, `css/abd.css`.

There is no lint, build, or test command — this is hand-authored markup/CSS. To check a change, open `mapametrospcss.html` in a browser (or render it to an image) and visually compare against a reference map.

## Architecture

### HTML structure

Each line is a `<ul id="{linha}" class="linha">` inside `<section id="mapa">`, e.g. `<ul id="azul" class="linha">`. `{linha}` is the line's internal short name (color-based: `azul`, `verde`, `vermelha`, `amarela`, `lilas`, `rubi`, `diamante`, `esmeralda`, `turquesa`, `coral`/`coralexp`, `safira`, `prata`, `expresso`, `orca`, `abd`).

Each `<ul>` contains `<li>` items of two kinds, both identified by a unique id `{linha}{NNN}` (zero-padded, not necessarily contiguous/ordered — ids are reused/skipped as stations were inserted/removed over time):

- `class="estacao"` — a station dot. Contains a `<strong>` label (optionally with a `<small>` sub-label and `<br>`), positioned via `.direita`/`.esquerda` (label to the right/left of the dot) and `.extenso` (prevents label wrapping).
- `class="rota"` — a route/track segment between stations, rendered as a diamond via CSS. No visible label.

Modifier classes on `<li>`:
- `.rot45` / `.rot315` — rotate a `rota` diamond (or a station's elevador icon) 45°/315° to angle a track segment.
- `.elevador` — marks an accessible/elevator station; present in the HTML but currently has **no matching CSS rule** (a no-op class today).

Modifier classes on the `<ul class="linha">` itself change the base dot/segment size:
- `.monotrilho` — monorail line (Prata): smaller station dots and route diamonds.
- `.expresso` — express rail (Expresso, Orca): much smaller route diamonds.
- `.corredor` — bus corridor (ABD): medium route diamonds.

### CSS positioning model

`#mapa` is a fixed-size canvas (`1326px` × `1046px`, `position: relative`). Every `.linha li` is `position: absolute`. Placement is entirely manual: each per-line CSS file sets `left`/`top` (and sometimes `height`/`width` for elongated `rota` connectors) for every individual `#{linha}{NNN}` id, plus per-id overrides for `strong`/`small` label offsets when the default `.direita`/`.esquerda` placement collides with something (e.g. `#azul010 strong { left: 12px; }`).

Each line file also sets its brand color once via `#{linha} .rota { background-color: ... }` (station dot color comes from `styles.css`'s shared `.estacao` background, currently a single blue regardless of line — this is a known inconsistency, not something to "fix" without checking intent first).

To add or move a station/segment: add/edit the `<li id="{linha}{NNN}">` in `mapametrospcss.html`, then add/edit the matching `#{linha}{NNN} { left: …; top: …; }` rule in `css/{linha}.css`. There is no coordinate-generation tooling — positions were hand-tuned against a reference map image, so new work should follow the same visual-diff-against-reference approach.

## Known project state

The agreed current goal is to finish the historical snapshot first as fixed-size CSS art. Do not modernize the network, convert the project to SVG/JavaScript, add responsiveness, or change the single-page static architecture unless explicitly asked.

The route geometry is much further along than the station placement. Many non-Metro station elements exist in the HTML but still need individual `left` and `top` positioning rules.
