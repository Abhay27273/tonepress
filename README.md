# tonepress
A story to manga pannel pipeline

# Story-to-Manga Pipeline in Claude Code: Verified Tools, Build Order and a Ready-to-Upload Spec

Yes, build it in Claude Code, but use Claude Code only as the place you develop the tool, not as the place it runs. Build a standalone Python pipeline: one CLI command per stage, with JSON-schema contracts between stages. ComfyUI runs as a separate HTTP service. Start with the black-and-white "lettering → layout → export" half using placeholder images, then add ComfyUI rendering with ashukae/ComfyUI-MangaScreen as the B&W finisher. Add character consistency (Qwen-Image-Edit-2511 references first, per-character LoRAs later) only after the deterministic parts pass their tests.

## TL;DR
- **Start here:** Phase 0 is schemas plus a safety gate. Phase 1 is a lettering/layout/export path you can run without a GPU. Phase 2 adds ComfyUI over HTTP with MangaScreen finishing. Phase 3 adds consistency and QA. Phase 4 adds the web UI. The deterministic stages (tategaki lettering, RTL page assembly, CBZ with `Manga=YesAndRightToLeft`) are where most existing projects are weak, so they give you the most value.
- **Best building blocks (verified):**
  - ComfyUI-MangaScreen (MIT, about 165★, Oct 2026) for screentone finishing.
  - comfyui_controlnet_aux Manga Lineart.
  - Qwen-Image-Edit-2511 (Apache-2.0) for reference-based consistency.
  - ostris/ai-toolkit (MIT) for character LoRAs.
  - manga-ocr (Apache-2.0) and ogkalu/comic-text-and-bubble-detector (Apache-2.0) for QA.
  - The official Comfy-Org `comfy-local` plugin / `comfy-mcp`, or hybridindie/comfyui_mcp, for agent access to ComfyUI.
  - Avoid shipping GPL-3.0 components (manga-image-translator, comic-text-detector) inside a non-GPL app.
- **Licensing and safety are design constraints, not afterthoughts:**
  - Many popular anime checkpoints and editors are non-commercial: FLUX.1 Kontext [dev], Qwen-Image 2.1 (which MangaScreen's flagship workflow uses), and NoobAI. Animagine XL 4.0 (CreativeML Open RAIL++-M) and Qwen-Image-Edit-2511/2512 (Apache-2.0) allow commercial use.
  - US 18 U.S.C. §1466A and UK Coroners and Justice Act 2009 s.62 both expressly cover drawn, cartoon and manga images. So the adults-only character gate must fail closed and must be enforced in code (schemas and hooks), not only in prompts.

## Key Findings

1. **The ecosystem is young and fragmented.** Most end-to-end story-to-manga repos found in 2026 are tiny: 0–30 stars, a handful of commits. Treat them as reference designs, not dependencies. The mature, trustworthy pieces are lower-level: ComfyUI itself (about 122k★ as of July 2026; Wikipedia lists stable release 0.46.0 under GPLv3), controlnet_aux, manga-ocr, ai-toolkit, and the Qwen edit models.
2. **TTDiang2/TT_AutoManga does exist** (it was "not found" in your earlier notes). It is MIT, with 1 star and 6 commits. Its README advertises 28 MCP tools, 30 REST endpoints, a CLI and an agent skill. It also states that "the pipeline itself neither filters nor judges content." Study its agent-first API shape, but do not inherit its lack of a content policy. adachi0130/comic-pipeline, onebluecloud/book-to-comic and pr0h0/OpenManga were not searched again in this pass and remain unverified.
3. **MangaScreen's flagship workflow depends on Qwen-Image 2.1 Turbo, which is under the non-commercial Qwen Research License.** The MangaScreen nodes themselves are MIT, use numpy/OpenCV, and work on any image. For a commercial product, feed them images from Apache-2.0 Qwen-Image-2512 or Animagine XL 4.0.
4. **Character consistency: use references first, LoRAs second.**
   - Qwen-Image-Edit-2511 (released 22–23 Dec 2025 depending on source, Apache-2.0, 20B) is described in Qwen's official blog as "featuring multiple improvements—including notably better consistency." It improves multi-person consistency and has day-one ComfyUI support.
   - Per-character LoRAs are the escalation path for recurring leads. ai-toolkit supports Qwen-Image and Qwen-Image-Edit-2511. Per LocalAIMaster's guide, it ships a `train_lora_qwen_image_edit_32gb.yaml` reference config, though Ostris said a 3-bit Accuracy Recovery Adapter lets you "finetune it at 3bit with <24GB of VRAM."
   - IP-Adapter is what the small reference projects use (prakashganta207/Manga-Maker, imattau/hypotaxis). It works for single characters but is the weakest option for multi-character panels.
5. **Claude Code best practice maps cleanly onto a pipeline.** Anthropic's docs describe CLAUDE.md as always-on context, skills as on-demand workflows, hooks as deterministic enforcement, subagents as context isolation, and MCP for external systems. Put the safety and license rules in hooks and the app's own validators, not in skills. Skills are advice; hooks and code are enforcement.
6. **Legal reality for the safety gate.** 18 U.S.C. §1466A criminalizes obscene visual depictions "of any kind, including a drawing, cartoon, sculpture, or painting" of minors in sexually explicit conduct. Subsection (c) adds: "It is not a required element of any offense under this section that the minor depicted actually exist." The UK CPS prosecution guidance "Indecent and Prohibited Images of Children" describes s.62 CJA 2009 as targeting "non-photographic images including Computer-Generated Images (CGIs), cartoons, manga images and drawings." UK firm Eventum Legal notes that possession could mean up to three years' imprisonment. A manga generator must therefore enforce adult-only characters and block youthful depictions in any sensitive context. Content-neutral defaults are the safe product posture.

## Ranked, Verified Repo / Tool / Skill Table

Legend: ✅ = existence and license confirmed from the repo, model card or official docs in this pass. ⚠️ = exists, but license, stars or date not fully confirmed. ❓ = not verified. Star counts and dates are as of Oct–Dec 2026 and change quickly.

| # | Repo / tool | License | Maturity / activity | Use it for / caveat |
|---|---|---|---|---|
| 1 | Comfy-Org/ComfyUI | GPL-3.0 ✅ | ~122k★ (Jul 2026); v0.46.0, 18 Nov 2026 | Rendering engine. Run it as a separate service over HTTP so GPL obligations stay with ComfyUI. |
| 2 | ashukae/ComfyUI-MangaScreen | MIT ✅ | ~165★, 10 commits, published 17 Oct 2026 | Manga Finish/Panel/Levels nodes: real 45° halftone, solid blacks, panel frames. Caveat: the flagship workflow uses non-commercial Qwen-Image 2.1 Turbo. |
| 3 | Fannovel16/comfyui_controlnet_aux | Apache-2.0 ✅ (repo LICENSE.txt) | 4,313★; v1.1.6, last updated 28 Sep 2026 (Comfy Cloud listing) | Manga Lineart (lineart_anime_denoise) preprocessor feeding MangaScreen. Check the license of each individual preprocessor model. |
| 4 | Qwen-Image-Edit-2511 (Alibaba) | Apache-2.0 ✅ | Released 22–23 Dec 2025; native ComfyUI support | Reference-based character consistency, multi-person edits, up to 3 reference images. Needs 20B-class VRAM; FP8 and GGUF variants exist. |
| 5 | Qwen-Image-2512 | Apache-2.0 ✅ | Current | Commercial-safe text-to-image base with strong text rendering. |
| 6 | ostris/ai-toolkit | MIT ✅ | ~11.6k★ (Aug 2026), active | Per-character LoRA for Qwen-Image, Qwen-Image-Edit-2511, FLUX.2 and SDXL. The license covers the tool only; the base model's license governs the LoRA. |
| 7 | kohya-ss/sd-scripts | ⚠️ | Mature | SDXL/FLUX.1 LoRAs, e.g. on Animagine. Does not cover Qwen-Image or FLUX.2 according to a third-party comparison. |
| 8 | Animagine XL 4.0 (Cagliostro) | CreativeML Open RAIL++-M ✅ | SDXL fine-tune, 8.4M images | Commercial-permitted anime base, including the "Zero" variant for LoRA training. Its use restrictions (Attachment A) apply. |
| 9 | Comfy-Org/comfy-skills (`comfy-cloud`, `comfy-sdk`, `comfy-local`) | MIT ✅ (per listings) | `comfy-local` added 2 Dec 2026 | Official Claude Code plugins. `comfy-local` bundles the stdio `comfy-mcp` server (pinned `>=0.11,<0.12`) for local ComfyUI. Use it in development. |
| 10 | hybridindie/comfyui_mcp ("comfyui-mcp-secure") | ⚠️ | Active | MCP with path sanitization, rate limiting, audit logging and workflow inspection. The safest third-party choice. |
| 11 | ildargiv/comfy-mcp | ⚠️ | v1.1.0, 2 Dec 2026 | MCP plus a companion `skills/comfyui` and a generated `profile.md` of server facts. A good pattern to copy. |
| 12 | TuesdayCrowd/mcp-comfyui | ⚠️ | Active | Drives comfy-cli. `launch_comfyui` is gated behind `MCP_COMFYUI_ALLOW_LAUNCH=1`, which is good least-privilege design. |
| 13 | artokun/comfyui-mcp | ⚠️ | ~900–990★ (third-party counts) | Feature-rich: a fork lists 108 tools and 29 skills, while another source says 38 tools and 42 skills. Large permission surface, so audit it before enabling. |
| 14 | kha-white/manga-ocr | Apache-2.0 (model card) ⚠️ | ~2.8k★; PyPI 0.1.16 | QA: OCR the rendered bubbles and compare against the dialogue JSON. |
| 15 | ogkalu/comic-text-and-bubble-detector | Apache-2.0 ✅ | RT-DETR-v2, trained on 11k comics, ONNX | QA: detect bubbles and text regions, check overlap with faces, check for missing bubbles. |
| 16 | zyddnys/manga-image-translator | GPL-3.0 ✅ | ~10.7k★; updated 18 Nov 2026 | Study its typesetting and vertical rendering code only. Do not vendor it into a non-GPL app. |
| 17 | dmMaze/comic-text-detector | GPL-3.0 ✅ | ~390★ | Same GPL caveat. Prefer the Apache-2.0 detector above. |
| 18 | anansi-project/comicinfo | Schema ✅ | v2.0 stable, v2.1 draft | ComicInfo.xsd. `Manga=YesAndRightToLeft` sets RTL reading. The file must sit at the archive root. |
| 19 | ahmet360/manga-studio | MIT (earlier pass) ⚠️ | Active 2026 | Reference: per-panel ComfyUI graph builder (`comfy_workflow.py`), LM Studio prompts, PIL bubbles. |
| 20 | Kataage/ComfyUI-Manga-Autopilot | Apache-2.0 ✅ | 1★, 97 commits, PR merged 9 Oct 2026; issue #218 reports install/output problems | Reference: state machine, character manager, vertical bubbles, PDF. Immature. |
| 21 | prakashganta207/Manga-Maker | ⚠️ | Small | Reference: Writer/Director/Character-Designer agents. Validates the schema and retries up to 2 times on errors. IP-Adapter, CLIP consistency scores, `/object_info` discovery. Closest in spirit to your architecture. |
| 22 | imattau/hypotaxis | ⚠️ | Small | Reference: non-LLM-heavy story adaptation (embeddings, LexRank, spaCy NER for speaker attribution, Qwen2.5-3B). |
| 23 | Saeyeon-developer/agent-comic-kit | ⚠️ | 8★, pushed 4 Dec 2026 | Claude Code/Codex skill plus a Python CLI (`comic init / cast approve / gen page / letter / export`). Uses GPT Image, not ComfyUI. Best example of the CLI-plus-skill pattern. |
| 24 | quinteroac/ComfyUI-MangaMakerStudio | No license ⚠️ (all rights reserved) | 0★, 20 commits | Ideas only (polygonal panels, bubbles, `mcp/` folder). Do not copy code. |
| 25 | yamasoo/ComfyUI-Manga-Screentone | ⚠️ | Small | Region-aware screentone (person, background, skin, hair, clothes masks), paper texture, style filters. Alternative or complement to MangaScreen. |
| 26 | statsu/ComfyUI Comic Creator | ⚠️ | v1.71.0, 30★, registry-listed | Page SPA inside ComfyUI with templates, balloons, font manager and halftone tools. Study its UI ideas. |
| 27 | dmMaze/sketch2manga | ⚠️ | Older | BlendScreentone node (diffusion-based screentone). |
| 28 | jianzongwu/DiffSensei (CVPR 2025) + MangaZero | ⚠️ (check license) | Checkpoint and inference code released Dec 2024; training code Feb 2025 | Research: MLLM identity adapter, masked attention for multi-character layout. MangaZero dataset terms need checking before any training use. |
| 29 | MangaFlow (arXiv 2605.28173) | Paper + code | 2026 | Architecture reference: planning → section memory → explicit layout (manual, extracted or agent-generated) → reference-conditioned rendering → composition → lettering. |
| 30 | TTDiang2/TT_AutoManga | MIT ✅ | 1★, 6 commits | Agent-first API design (MCP + REST + CLI). README disclaims content filtering. |

Also seen but low priority: stockedge/manga-generator (Codex-oriented, Japanese, updated 26 Oct 2026); feifeixp/story-to-manga (a bilingual fork of victorhuangwq/story-to-manga with a resumable four-step flow, Oct 2026); diegochagas/comic-skills and huynhcongdac/comic-skill (comic agent skills); annchenn/Manga2Animate (2026, storyboard planning); koesan/Manga-Panel-LayoutGAN and ktrk115/const_layout (learned layout generation); HuangYuChuh/ComfyUI_Skills_OpenClaw (about 421★, ComfyUI workflow skills); danjitosaka/sd-forge-mangascreen (a Forge port of MangaScreen); LykosAI Inference-Core Manga Lineart.

## Details by Research Area

### 1. B&W finishing in ComfyUI
- **Recommended chain:** render (grayscale-friendly prompt) → controlnet_aux Manga Lineart (optional line reinforcement) → MangaScreen `Manga Finish`.
  - Default parameters documented by the Forge port: `screen_lines` 250, `white_point`/`black_point` 0.80/0.30, `light_tone`/`dark_tone` 0.18/0.42, `screen_angle` 45°.
  - Then `Manga Levels` for print contrast.
  - Do panel framing in your own layout module, not with `Manga Panel`, so that page geometry has a single owner.
- yamasoo's pack adds region-specific tone (skin, hair, clothes) and paper texture. Use it if MangaScreen's global tone looks flat.
- **Print upscaling:** render at about 2 MP (MangaScreen's working size), upscale before tone is applied, then apply the halftone at final DPI so dots don't get resampled.
- **Speed lines and focus lines:** no dedicated, verified ComfyUI node was found in this pass. Implement them deterministically in Python (radial or parallel line generators masked by panel polygon). That is simple and fully controllable.

### 2. Character consistency and models
- **Tier 1 (default):** a character bible with 3–5 approved reference sheet images per character. Panels are generated with Qwen-Image-Edit-2511 using those references (2511 accepts up to 3 references, so cap multi-character panels at 3 identities).
- **Tier 2 (recurring leads):** a per-character LoRA trained with ai-toolkit on approved sheets. Diffusion Doodles' ai-toolkit guide says a good character LoRA can be trained "on as few as 15-20 images," and that "a network dim of 16 is sufficient, with a network dim of 32 being at the high end." Ensure the base model license permits it.
- **Multi-character panels:** regional prompting or masks per character, or generate characters separately and composite. DiffSensei's masked cross-attention shows why global conditioning fails for multiple characters.
- **IP-Adapter/PuLID:** the face-ID models behind PuLID are tuned for photoreal faces and transfer poorly to stylized anime faces. Treat this as an engineering judgment, not a verified benchmark.
- **Model license matrix (verified from model cards or official licenses):**

| Model | License | Commercial outputs | Notes |
|---|---|---|---|
| Qwen-Image-Edit-2511 / 2509, Qwen-Image-2512 | Apache-2.0 | Yes | Preferred commercial stack |
| Qwen-Image 2.1 / Turbo | Qwen Research License | No (non-commercial) | Used by MangaScreen's flagship workflow |
| FLUX.1 Kontext [dev] | FLUX.1 [dev] Non-Commercial License v1.1.1 | Model card says outputs may be used commercially, but generation must be non-commercial/non-production; legally ambiguous | Avoid for a commercial product without a BFL commercial license |
| FLUX.2 Klein (some versions) | Apache-2.0 (per Wikipedia summary) ⚠️ | Verify per version | FLUX.2 dev is non-commercial |
| Animagine XL 4.0 | CreativeML Open RAIL++-M | Yes, with use restrictions | Commercial-friendly anime SDXL |
| Illustrious XL | v0.1 FAIPL-1.0-SD; v2.0 listed as creativeml-openrail-m ⚠️ | Check per version | Licensing is disputed in community sources |
| NoobAI-XL | FAIPL-1.0-SD + added "Commercial Prohibition" | No | Trained partly on e621 and tagged not-for-all-audiences. Exclude from defaults |

### 3. Layout
- No mature, licensed Python library for manga page layout surfaced. Build a small one:
  - templates as normalized polygons (0–1000 × 0–1500 coordinate space, as a Japanese practitioner on note.com used for LLM layout prompts);
  - gutters as polygon insets;
  - slants as per-edge offsets;
  - reading order computed RTL (top-to-bottom bands, right-to-left within each band — the same ordering PDF-Manager's manga mode uses for bubbles).
- **LLM-driven planner:** the LLM chooses a template ID and assigns beats to slots, with weights for panel size, but never emits raw coordinates. Coordinates come from code.
- MangaFlow's three layout sources (manual, extracted from reference pages, agent-generated) are a good roadmap. LayoutGAN-based repos are an optional research add-on.

### 4. Lettering
- **Tategaki options, in order of recommendation:**
  1. Playwright/Chromium with CSS `writing-mode: vertical-rl`, `text-orientation: mixed` and `text-combine-upright` for tate-chū-yoko, plus ruby. This gives the best typographic correctness: kinsoku, punctuation rotation, furigana. Render each bubble's text to a transparent PNG.
  2. A pure-Pillow vertical renderer like the one in NopeNopeGuy/hayai-ocr-synth (vertical-rl, furigana, tate-chū-yoko, 10–25 ms per image). Fast, but you own the edge cases.
  3. Pango/Cairo vertical gravity. Viable, but not re-verified in this pass.
- **Line breaking:** BudouX, as used by sepiablue-ai's PH3-Manga per its author.
- **Bubbles:** generate SVG ellipses or clouds or jagged shapes with a tail as a polygon (a quadratic curve to the speaker's anchor point), rasterize at page DPI. Place bubbles by avoiding face and character masks and respecting RTL order (first speaker top-right).
- **SFX:** render as outlined, rotated or warped text layers in a display font (Otomanopee suits this). Keep them as separate layers so QA can skip them.
- **Fonts (OFL-1.1):** GL-NovantiquaMinamoto (anti-goshi manga dialogue style), Otomanopee (hand-lettered SFX feel), Noto Sans CJK JP / Source Han Sans, M PLUS. OFL allows embedding in output and bundling, but not selling the fonts on their own. Keep the license text with them.
- **QA OCR:** manga-ocr (Apache-2.0) for Japanese plus the Apache-2.0 bubble detector. Avoid GPL detectors in shipped code.

### 5. QA gates
- **Character drift:** use an embedding similarity between each panel crop and the approved character sheet, plus Claude vision as a judge ("does panel X show character A per the bible: hair, eyes, outfit, scar?"). Manga-Maker computes CLIP consistency scores, a useful precedent. For anime faces, use an anime-trained embedder rather than photoreal face-ID. Thresholds must be calibrated on your own approved panels.
- **Missing panels:** a manifest diff (storyboard panel IDs vs rendered files vs placed slots).
- **Text overflow:** the renderer reports glyph bounding box vs bubble interior; hard-fail if outside. Round-trip OCR confirms legibility.
- **Hands/anatomy:** a vision-LLM checklist per panel with a structured JSON verdict. Auto-retry at most N times, then send to the human queue.
- **Benchmarks:** MangaFlow's MangaGen-MetaBench and the vistorybench metrics bundled in Manga2Animate are the closest open evaluation code found.

### 6. Export
- **PDF:** img2pdf for lossless image-to-PDF wrapping (license not re-verified in this pass), or ReportLab for page furniture.
- **CBZ:**
  - a ZIP with zero-padded page names;
  - `ComicInfo.xml` at the root;
  - `<Manga>YesAndRightToLeft</Manga>`, `<BlackAndWhite>Yes</BlackAndWhite>`, `<LanguageISO>ja</LanguageISO>`, plus `AgeRating`;
  - store images uncompressed (the Go longbox library does this).
- **EPUB fixed-layout:** EPUB 3 `rendition:layout` set to `pre-paginated` and spine `page-progression-direction="rtl"`. This comes from standards knowledge and was not re-verified in this pass.
- **Webtoon:** stack panels vertically, colored preset only, slice at about 1280 px height on gutter rows, never through a bubble.

### 7. Claude Code structure and orchestration
- **CLAUDE.md** (under about a page): stack, commands, the non-negotiable rules (safety gate, license registry, never edit `schemas/` without a migration).
- **`.claude/skills/<name>/SKILL.md`:** procedures. Keep descriptions tight; one guide cites a 1,536-character cap on description plus `when_to_use`. Use `context: fork` for heavy review tasks.
- **Subagents:** `story-analyst`, `storyboarder`, `qa-reviewer`, `license-auditor`, each with a minimal `tools` list.
  - Plugin subagents ignore `hooks`, `mcpServers` and `permissionMode`, so define security-relevant subagents in the project, not via plugins.
- **Hooks:** `PreToolUse` blocks edits to `config/safety.yaml` and `config/models.yaml` without an approval marker. `PostToolUse` runs `pytest -q tests/contracts` after edits to `schemas/` or `pipeline/`.
- **MCP:** a ComfyUI MCP only in development (for building and inspecting workflows). The production app talks to ComfyUI with its own HTTP client.
- **Third-party skill security:** skills and MCP servers run with your agent's permissions. Pin to a commit SHA, read every script, prefer servers with path sanitization and audit logs, and never give an MCP server write access outside `./workspace`.
- **Orchestration (engineering recommendation, not benchmarked here):**
  - Start with a single-GPU worker that consumes a SQLite/Redis-backed job table, with idempotent jobs keyed by `(panel_id, input_hash)`.
  - Move to Celery+Redis or RQ when you need multiple workers.
  - Choose Prefect if you want flow-level retries and a UI.
  - Choose Temporal only if you need long-running human approval waits with durable state across days.
  - ComfyUI's own queue already serializes GPU work, so keep only one in-flight prompt per GPU.

### 8. Legal checklist (summary)
- **ComfyUI GPL-3.0:** call it over HTTP as a separate program. Don't import its Python modules into your app, and don't distribute a combined binary. If you ship custom ComfyUI nodes, license them GPL-compatible.
- **Models:** keep a machine-readable license registry, block non-commercial models when `project.commercial=true`, and record the model hash in every panel's metadata.
- **Fonts:** prefer OFL fonts and keep the license files.
- **Training data:** train LoRAs only on images you generated or own. Avoid named living artists' styles in presets or prompts. No style preset may name a real artist.
- **Safety:** see the gate below. The laws cited above cover drawings and manga explicitly.

---

## Ready-to-Upload Project Specification (save as `CLAUDE.md` + `docs/SPEC.md`)

```markdown
# CLAUDE.md — mangaforge

## Goal
Turn an uploaded story into a finished manga (PDF/CBZ/EPUB/webtoon) via staged, resumable,
human-approved pipeline. Priority style: Japanese B&W screentone. Also: seinen, shonen,
colored anime/manga. Claude Code is the DEV environment only; the app runs without it.

## Non-negotiable rules
1. Every stage is a CLI command reading/writing JSON validated against /schemas (JSON Schema 2020-12).
2. Safety gate (pipeline/safety) runs before storyboard, before every render, and on every rendered panel. Fail closed.
3. All characters are fictional adults: age_years >= 18 and age_verified_by_human == true. No exceptions, no overrides via CLI flags.
4. Default content rating is "general". Sexually explicit content is out of scope for this product.
5. Models/fonts/nodes must exist in config/licenses.yaml; if project.commercial == true, any non-commercial asset aborts the run.
6. No style preset or prompt may reference a real, named artist.
7. ComfyUI is reached only via HTTP (services/comfy_client). Never import ComfyUI code.
8. Never edit config/safety.yaml, config/licenses.yaml or /schemas without an explicit human instruction.

## Commands
make setup | make test | make contracts | mf <stage> --project <dir>
```

```markdown
# SPEC.md

## 1. Architecture
apps/web (Next.js) -> apps/api (FastAPI) -> job table (SQLite dev / Redis prod) -> worker(s)
worker -> pipeline/<stage> -> services/comfy_client (HTTP+WS) -> ComfyUI (separate process, GPL-3.0)
LLM provider abstraction: anthropic | openai-compatible | local (LM Studio/vLLM) | mock.
Artifacts live in projects/<id>/ (git-friendly JSON + images); DB stores job state only.

## 2. Tech stack
Python 3.11, FastAPI, Pydantic v2 (models generated from /schemas), Typer CLI, Pillow, OpenCV,
Playwright (tategaki), BudouX, img2pdf/ReportLab, pytest; Next.js 15 + TypeScript (types generated from /schemas).
ComfyUI + ComfyUI-MangaScreen + comfyui_controlnet_aux; Qwen-Image-Edit-2511 / Qwen-Image-2512 / Animagine XL 4.0 (user-selected).

## 3. Repo layout
mangaforge/
  CLAUDE.md  docs/SPEC.md  Makefile  pyproject.toml
  schemas/ project.schema.json character.schema.json storyboard.schema.json panel.schema.json dialogue.schema.json
  config/ styles.yaml licenses.yaml safety.yaml layouts/*.yaml
  pipeline/ ingest/ analyze/ bible/ storyboard/ render/ finish/ letter/ layout/ assemble/ export/ qa/ safety/
  services/ comfy_client/ llm/ vision_judge/
  workflows/ (ComfyUI API-format JSON templates with named injection points)
  apps/api/  apps/web/  worker/
  fonts/ (OFL fonts + LICENSE files)
  tests/ contracts/ golden/ safety/
  .claude/ settings.json skills/ agents/ hooks/
  projects/ (gitignored user data)

## 4. Stage CLI contract (each: --project DIR, exit 0 ok / 2 needs-approval / 3 safety-block / 1 error)
mf ingest      story.txt|.md|.docx      -> project.json, chapters/*.txt
mf analyze     -> analysis.json (chapters, scenes, beats, speakers)
mf bible       -> characters/<id>.json (+ gate A: human approves; safety check)
mf sheets      -> characters/<id>/sheet_*.png (render; gate B: human approves refs)
mf storyboard  --chapter N -> storyboard/ch N.json (pages, layout template ids, panels, dialogue)  (gate C)
mf render      --chapter N [--panel ID] -> panels/<id>/raw.png + render.json
mf finish      -> panels/<id>/finished.png (lineart + screentone per style)
mf letter      -> panels/<id>/lettered.png + letter.json (bubble geometry, overflow report)
mf assemble    -> pages/p###.png (layout, gutters, RTL)
mf qa          -> qa/report.json (blocking/non-blocking issues)                        (gate D)
mf export      --format pdf|cbz|epub|webtoon -> exports/*
Every stage is idempotent: skips work whose input_hash matches the stored output.

## 5. JSON schemas (abridged; full files in /schemas)
project: {id, title, language:"ja"|"en"|..., reading_direction:"rtl"|"ltr", style_id, commercial:bool,
  content_rating:"general"|"teen"|"mature-nonexplicit", page_size:{w_mm,h_mm,dpi}, models:{t2i,edit,lora[]}, created_at}
character: {id, name, role, age_years:int(min 18), age_category:"adult", age_rationale:str(min 20 chars),
  age_verified_by_human:bool, appearance:{height_cm(min 150), build, face, hair, eyes, distinguishing_marks[], adult_cues[] (min 2)},
  outfits[{id, desc}], ref_images[], lora:{path, base_model, license_id}|null, voice:{speech_style, bubble_style}, safety:{status:"approved"|"blocked", checked_at, checker_version}}
storyboard: {chapter, pages[{index, template_id, panels[panel_id]}]}
panel: {id, page, slot, shot:"wide|medium|close|ecu|splash", angle, characters[{id, outfit, region?, expression, pose}],
  setting, action, mood, sfx[], dialogue_ids[], prompt?:{pos, neg}, render?:{model, seed, workflow, input_hash}, status}
dialogue: {id, panel_id, speaker_id|null, kind:"speech|thought|shout|whisper|narration|sfx", text, orientation:"vertical|horizontal", order}

## 6. Style registry (config/styles.yaml)
styles:
  - id: jp_bw_screentone
    label: "Japanese B&W screentone (default)"
    color: false
    reading_direction: rtl
    prompt_prefix: "monochrome manga illustration, clean ink lineart, high contrast, no color"
    negative: "color, photo, 3d render, watermark, text"
    finish:
      lineart: {node: "Manga Lineart (controlnet_aux)", strength: 0.6}
      screentone: {node: "MangaScreen.Manga Finish", screen_lines: 250, white_point: 0.80, black_point: 0.30,
                   light_tone: 0.18, dark_tone: 0.42, gradation: 1.0, pen_threshold: 0.30, screen_angle: 45}
      levels: {node: "MangaScreen.Manga Levels"}
    lettering: {orientation: vertical, font_dialogue: "GL-NovantiquaMinamoto", font_sfx: "Otomanopee"}
    page: {size: B5, dpi: 600, gutter_mm: 5, bleed_mm: 3}
  - id: seinen_bw  (inherits jp_bw_screentone; heavier blacks: black_point 0.45, denser hatching, grounded proportions)
  - id: shonen_bw  (inherits; speed-line generator on action panels, bolder SFX, coarser screen_lines 200)
  - id: anime_color (color: true; finish: none; lettering horizontal optional; webtoon export enabled)

## 7. ComfyUI integration
Workflows saved in API format with marked inputs (title prefix "IN:"). comfy_client: discover via /object_info,
validate required nodes, inject params, POST /prompt, follow WS progress, fetch /history/{id} → /view.
Pin ComfyUI + custom-node commits in comfy.lock. One in-flight prompt per GPU.

## 8. Lettering / layout / export modules
layout: template polygons (0-1000 x 0-1500), gutters, slants, RTL order; LLM picks template ids only.
letter: BudouX breaks → Playwright vertical-rl render → fit loop (shrink font to min size, else flag) → SVG bubble + tail → composite avoiding face masks.
export: img2pdf; CBZ (ComicInfo.xml at root, Manga=YesAndRightToLeft, BlackAndWhite=Yes); EPUB3 FXL (pre-paginated, rtl); webtoon slicer on gutters.

## 9. Human-in-the-loop gates
A characters approved (incl. human age verification) · B reference sheets approved · C storyboard approved ·
D QA report reviewed, flagged panels redrawn or accepted · E final export sign-off. Gates are DB flags; CLI exits 2 until set.

## 10. QA gates (pipeline/qa)
blocking: missing panel, text overflow, OCR mismatch > threshold, safety flag, license violation.
non-blocking (to review queue): identity similarity < calibrated threshold, vision-judge anatomy/hands issue, bubble covering face.

## 11. Safety gate (pipeline/safety) — fail closed
S1 schema: age_years>=18, age_category=adult, adult_cues>=2, age_verified_by_human=true.
S2 text lint on bible/storyboard/prompts: youth-indicating terms list (config/safety.yaml) → block; ambiguous → human review.
S3 prompt builder always injects adult descriptors per character; negative prompt includes youth descriptors.
S4 vision check on every sheet & panel: structured verdict {apparent_age_band, youthful_features, sexual_content, confidence};
    any minor-like or uncertain verdict → block render, quarantine image, require human decision; sexual_content → block (out of scope).
S5 audit log (who approved what, model hashes); never auto-override; no CLI flag disables S1–S4.
S6 provider policies: obey each model license's use restrictions and each API's acceptable-use policy; record policy version in licenses.yaml.

## 12. License registry (config/licenses.yaml)
- id: qwen-image-edit-2511, license: Apache-2.0, commercial: true
- id: qwen-image-2512, license: Apache-2.0, commercial: true
- id: qwen-image-2.1, license: Qwen-Research, commercial: false
- id: flux1-kontext-dev, license: FLUX.1-dev-NC-1.1.1, commercial: false
- id: animagine-xl-4.0, license: CreativeML-OpenRAIL++-M, commercial: true, use_restrictions: attachment_A
- id: comfyui, license: GPL-3.0, integration: separate-process-http
- id: gl-novantiqua-minamoto, license: OFL-1.1 ; id: otomanopee, license: OFL-1.1

## 13. Claude Code skills (.claude/skills/*/SKILL.md outlines)
- schema-change: when editing /schemas → bump version, write migration, regenerate Pydantic+TS types, run make contracts.
- comfy-workflow-author: build/modify workflows/*.json via dev MCP; mark IN: nodes; record required custom nodes in comfy.lock.
- add-style-preset: add styles.yaml entry, golden test page, license check, no artist names.
- storyboard-review: (context: fork) check pacing, RTL flow, panel count per page, dialogue length per bubble.
- qa-triage: read qa/report.json, group issues, propose re-render params; never edit safety config.
- license-audit: diff licenses.yaml vs models/fonts/nodes actually referenced; fail on unknowns.
Subagents (.claude/agents): story-analyst (Read only), qa-reviewer (Read, Bash(pytest)), license-auditor (Read, Grep).
Hooks (.claude/settings.json): PreToolUse deny Edit/Write on config/safety.yaml, config/licenses.yaml, schemas/** unless file .claude/APPROVED_CHANGE exists; PostToolUse on pipeline/** → pytest -q tests/contracts tests/safety.

## 14. Phased TODO (Claude Code executes in order; each phase must pass its acceptance tests)
P0 Contracts & safety: write 5 schemas, Pydantic/TS codegen, safety S1–S2 + tests (rejects missing/under-18/unverified ages; rejects youth terms), licenses.yaml + checker.
   Accept: make contracts green; 20 safety test cases pass; commercial project with NC model aborts.
P1 No-GPU vertical slice: ingest→analyze (mock LLM)→storyboard→placeholder panels→letter (tategaki)→assemble RTL→export PDF+CBZ.
   Accept: 8-page sample exports; CBZ validates against ComicInfo v2.0 XSD with YesAndRightToLeft; zero text overflow on golden set.
P2 ComfyUI: comfy_client, jp_bw_screentone workflow (t2i → lineart → MangaScreen), idempotent re-render, S3–S4 vision safety.
   Accept: 1 chapter renders unattended; re-run is a no-op; every panel has a safety verdict + model hash.
P3 Consistency & QA: character sheets, Qwen-Image-Edit-2511 reference rendering, optional ai-toolkit LoRA job, QA gates.
   Accept: identity score above calibrated threshold on ≥90% of panels in test chapter; all blocking QA issues surfaced.
P4 Web app: upload, style picker, approval gates A–E, panel redraw, job progress.
   Accept: non-developer completes a chapter using only the UI.
P5 More styles/exports: seinen, shonen (speed lines), colored, EPUB FXL, webtoon slicing.

## 15. Repos to clone and study
- ashukae/ComfyUI-MangaScreen: Manga Finish params, lite workflow JSON, how lines/tones are separated.
- Fannovel16/comfyui_controlnet_aux: Manga Lineart node inputs/outputs.
- ahmet360/manga-studio: comfy_workflow.py per-panel graph builder; prompt files for story design/outline/page.
- prakashganta207/Manga-Maker: agents/runner.py schema-validate-and-retry loop; comfy/ object_info discovery; CLIP scoring.
- Kataage/ComfyUI-Manga-Autopilot: state machine and character manager; read open issues for failure modes.
- Saeyeon-developer/agent-comic-kit: CLI verbs + skill packaging; cast approve gate.
- imattau/hypotaxis: speaker attribution with spaCy; LexRank panel-budget compression.
- ildargiv/comfy-mcp & hybridindie/comfyui_mcp: generated server profile; path sanitization/audit log.
- Comfy-Org/comfy-skills: plugin.json/.mcp.json/marketplace.json structure.
- anansi-project/comicinfo: schema/v2.0/ComicInfo.xsd for CBZ validation.
- NopeNopeGuy/hayai-ocr-synth: Pillow vertical-rl renderer (furigana, tate-chu-yoko) as a fallback.
- jianzongwu/DiffSensei + MangaFlow paper: multi-character masked attention; section memory; layout sources.
- zyddnys/manga-image-translator (READ ONLY, GPL-3.0): typesetting/fit logic ideas; do not copy code.
```

## Recommendations

1. **Week 1 (P0–P1):** create the repo from the spec, then have Claude Code implement the schemas, safety S1–S2, the license checker, and the no-GPU slice. This de-risks lettering and export, which existing projects handle worst.
2. **Week 2–3 (P2):** add ComfyUI over HTTP. Start with Qwen-Image-2512 or Animagine XL 4.0 → Manga Lineart → MangaScreen. Use the official `comfy-local` plugin only while authoring workflows.
3. **Week 4+ (P3):** Qwen-Image-Edit-2511 references, then LoRAs for leads, then calibrated QA thresholds.
4. Decide commercial vs non-commercial on day 1. It determines whether Qwen-Image 2.1, FLUX Kontext dev and NoobAI-family models are allowed at all.

## Caveats
- Star counts, commit dates and some licenses were captured from search snippets, registries or third-party trackers, not the GitHub API. Items marked ⚠️ need `api.github.com/repos/<owner>/<repo>` checks (`license.spdx_id`, `pushed_at`) before you depend on them.
- adachi0130/comic-pipeline, onebluecloud/book-to-comic and pr0h0/OpenManga remain unverified. TTDiang2/TT_AutoManga is now verified to exist.
- artokun/comfyui-mcp tool counts conflict between sources (38 vs 108 tools).
- The FLUX.1 [dev] output-use terms have changed across license versions and are debated; get legal advice before commercial use.
- Illustrious and NoobAI license enforceability is disputed in community sources. This report does not resolve it; excluding them is the conservative choice.
- Orchestration choices, IP-Adapter/PuLID limits for anime faces, EPUB FXL details, and the img2pdf/ReportLab licenses come from engineering judgment or standards knowledge and were not re-verified in this pass.
- This is not legal advice. Laws on drawn depictions vary by jurisdiction (e.g. Canada and Australia also regulate them), so get counsel before distributing.
