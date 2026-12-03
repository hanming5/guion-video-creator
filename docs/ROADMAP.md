# Roadmap

The milestone plan for `guion`, and an honest account of what is built versus
designed. It expands the milestones of
[RFC-0001 §10](RFC-0001-guion-framework.md#10-milestones-proposed) into a
requirement board.

## How to read this

Two different things get tracked, and conflating them is how roadmaps lie:

- **Doc state** — the lifecycle of a requirement/spec *document*:
  `Backlog → Discussing → Spec'd → In progress → In review → Done`.
- **Build state** — whether *code* exists and passes its acceptance criteria:
  `— (none) · partial · green`.

A requirement can be **built green while its document is still `Discussing`**
(the owner has not formally signed the spec off) — that is exactly the situation
`guion-core` is in today, and this board shows it rather than hiding it.

---

## Milestone summary

| Milestone | Theme | State |
|-----------|-------|-------|
| **M0** | Foundation — repo, methodology, adopt the RFC | **in progress** (this repo) |
| **M1** | First screenplay — schema → assemble → frames | **in progress** (core built) |
| M2 | Delivery — ffmpeg + audio + vertical presets | in progress ([R-0005](requirements/0005-delivery.md)) |
| M3 | Brand — theme, LUTs, fonts, post-fx | designed |
| M4 | Physics motion — the `Model` × `Source` split | designed |
| M5 | Creators — `new`, templates, `models`, `doctor` | designed |

---

## M0 — Foundation

Adopt the methodology and stand up the repository. No product code.

| Item | State |
|------|-------|
| `guion` repo as a Rust workspace per [RFC-0001 §3.3](RFC-0001-guion-framework.md#33-workspace--crate-layout) | **done** (this tree) |
| Founding design doc adopted (`docs/RFC-0001`) | **done** |
| Architecture / design / roadmap docs written | **done** |
| Methodology files (`CONTRIBUTING.md`, `CLAUDE.md`, `requirements/`, `specs/`, `decisions/`) | **done** |
| CI (fmt + clippy + test) green | **done** |
| Decisions recorded: model interop = `.wasm`; format = TOML | **done** ([decisions/](decisions/)) |
| Seams pinned to real `motoreel`/`physics-lab`/`garust` versions | not started — those repos are not yet vendored |
| `guion doctor` stub | M5 |

M0 is substantially complete for the parts that do not require the sibling
engine repositories to be present.

---

## M1 — First screenplay

Turn a keyframe-only screenplay into rendered frames through `motoreel`. This
realizes `motoreel`'s backlogged R-0008 ("declarative scenes") inside `guion`.
Physics-sourced motion is deferred to M4; M1 proves the
authoring → assembly → render slice with the authored timeline only.

| Req | Capability | Crate | Spec | Doc state | Build state |
|-----|------------|-------|------|-----------|-------------|
| [R-0001](requirements/0001-screenplay-schema.md) | schema + loader + validator | `guion-core` | [SPEC-0001](specs/0001-screenplay-schema.md) | Discussing | **green** — 21 tests, all 9 ACs |
| [R-0006](requirements/0006-binding-tokens.md) | binding tokens + resolution | `guion-core` | SPEC-0006 *(pending)* | Discussing | **green** — grammar + resolution built & tested |
| [R-0002](requirements/0002-scene-assembly.md) | screenplay → `motoreel::Scene` | `guion-assemble` | [SPEC-0002](specs/0002-scene-assembly.md) | Discussing | — |
| [R-0003](requirements/0003-cli-render.md) | `guion render` → frame sequence | `guion-cli` | [SPEC-0003](specs/0003-cli-render.md) | Discussing | — |

**Where M1 stands.** The creator-facing contract — the schema, the loader, the
validator, and the binding language — is *built and verified*. What remains for
M1 is the assembly seam to `motoreel` (R-0002) and the CLI that wires it
(R-0003); both are specced and blocked only on a `motoreel` dependency being
available to this workspace. M1 deliberately stops at frames on disk so the
vertical slice is provable without the delivery layer.

---

## M2 — Delivery

`guion-encode`: numbered frames → branded, audio-mixed vertical `.mp4`.
Reproduces and generalizes the current ffmpeg + audio flow, with named format
presets (`vertical`, `square`, `wide`) carrying safe-area metadata. Earmarked as
`R-0005+`. Designed in [RFC-0001 §6](RFC-0001-guion-framework.md#6-rendering--delivery-pipeline-guion-encode).

[R-0005](requirements/0005-delivery.md) ships the delivery core: BT.709
tagged colour and `+faststart` on every output, an in-memory `Encoder`, ordered
parallel encoding (byte-identical to serial) and audio at −14 LUFS / −1 dBTP.

[R-0007](requirements/0007-cue-list-narration.md) (in review) adds narration
from a cue list: deterministic Piper, lines laid out with fixed pauses, and the
measured times of every line and sentence, with no screenplay (the screenplay
API moves behind the default feature `screenplay`). First consumer: the
`rotorf-sico` studio's `narra`.

[R-0008](requirements/0008-synthesis.md) (in review) adds `guion-audio::synth`:
generic, deterministic synthesis for a reel's sound (oscillators, envelopes,
seeded noise per sound, zero-phase filters, a level-stable room, constant-power
pan, buses, ducking under the voice, 16-bit stereo WAV). First consumer: the
`rotorf-sico` studio's `sonido` (its reels' sound as data, `sonido.toml`).

[R-0009](requirements/0009-reel-studio.md) (in review) adds `guion-reel`, the
studio for scenes written as code (a pure `frame(t)` of motoreel primitives):
the MP4 in parallel and byte-identical to one thread, review frames, a contact
sheet labelled with the events, one clock file (`events.json`) for the sound,
the narration timeline (`voz.json`) and subtitle layout measured by the
caller. First consumer: the `rotorf-sico` motor (its `estudio` and `voz`).

[R-0010](requirements/0010-instagram-export.md) (in review) adds
`guion-publish`: a post's `caption.md` → the `caption.txt` and `alt-text.txt`
a person pastes in Instagram, refusing more than 5 hashtags or more than 2 200
characters before writing anything. Meant for `rotorf-sico`'s
`publicar.sh`, which still runs its own `caption` (byte-identical on its 20 captions).

[R-0021](requirements/0021-pizarra-anclada.md) (in review) times the
teacher's board notes in `guion-profesor`: a `pizarra` entry may be a table
with an anchor phrase of the beat's `say` (`en`) and a key-idea flag
(`clave`). The class's sidecar gains a `pizarra` array, `{t, texto, clave}`,
which Akademos plays beside the video. The video itself is unchanged.

[R-0020](requirements/0020-voz-externa.md) (in review) adds an external
voice: `[voz] externa` names a file with a program guion runs for each block
(sentences on stdin, a WAV with exact zeros at the cuts back). Its takes are
kept like Piper's, so the reel stays byte-identical. The first one is
Qwen3-TTS, cloned from a sample the owner chose by ear
(`tools/voz-qwen/`).

[R-0019](requirements/0019-voz-natural.md) (in review) adds the natural
voice: Piper's prosody noise on (the owner's preset «C»), each utterance
spoken once and kept as a take in the post (`voz.tomas/`, committed) so the
clock stays byte-identical, and lines and sentences cut at the exact zeros
Piper writes between sentences. Lines with no blank line between them are
one block, spoken as one utterance; text reaches espeak-ng composed (NFD lost
the stress), and a pronunciation lexicon (a starter list for the house's
terms) rewrites what the voice says, never what is written. A `voz.toml`
opts in with `prosodia = "natural"`; without it the voice is the legacy one,
byte for byte.

## M3 — Brand

`guion-brand` + `themes/fbf`: port the físico buen físico identity (palettes,
LUTs, fonts, halftone, grain, title treatments, mark primitives) into a
reusable, overridable theme so other creators can bring their own. Designed in
[RFC-0001 §5](RFC-0001-guion-framework.md#5-the-brand-kit-guion-brand).

## M4 — Physics motion

`guion-motion`: the load-bearing `Model` × `Source` split — `InPlace`
(closed-form via `physics-lab` `.wasm`), `Stepped` (live integration), and
`Played` (bake once, scrub freely, incl. `garust`/`record`). This is where the
`in_place`/`stepped` motion that M1 only parses becomes resolvable state over
time, and where a token's *field* part is finally validated against a model's
declared outputs. Earmarked as `R-0004+`. Designed in
[RFC-0001 §3.2](RFC-0001-guion-framework.md#32-the-one-load-bearing-idea-model-what--source-how).

## M5 — Creators

The creator toolkit: `guion new --template <t>`, a template catalogue,
`guion models` (list available `physics-lab` models), and `guion doctor`
(check sibling engines are present, compatible, and green). Designed in
[RFC-0001 §8](RFC-0001-guion-framework.md#8-how-other-creators-use-it).

---

## Migration from the Python pipeline

Independent of the milestones, the existing `fisicobuenfisico/tools/` reels are
retired incrementally, never in a big bang
([RFC-0001 §9](RFC-0001-guion-framework.md#9-migration-path-from-the-current-python-pipeline)):
extract 1–2 reels' physics into tested `physics-lab` models → build the M1→M2
vertical slice → port the brand kit → re-cut existing reels as screenplays. The
Python tools stay until each reel has a screenplay equivalent.
