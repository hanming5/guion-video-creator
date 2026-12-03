# R-0021 — «Pizarra anclada»: board notes timed by an anchor phrase

- **Status:** In review
- **Milestone:** M2
- **Owner:** the house (first consumer: Akademos, the learning app)
- **Created:** 2026-12-03
- **Depends on:** `guion-profesor` (teacher mode: `[[beat]]` with `say` and
  `pizarra`, the `<slug>.json` sidecar)
- **Realized by:** [SPEC-0021](../specs/0021-pizarra-anclada.md)
- **QA:** `cargo test -p guion-profesor r0021`

## 1. Statement

Akademos shows a live board beside a class video, and the board writes each
note at the moment the teacher says it. A `pizarra` entry of a beat may name
an **anchor phrase** (`en`), an exact phrase of the beat's `say`; the note is
written when that phrase starts being spoken. A note may also be marked as
the class's key idea (`clave`). `guion-profesor` writes the timed board into
the sidecar it already emits (`<slug>.json`, key `pizarra`). Other consumers
may ignore it, and the video itself is drawn exactly as before.

## 2. Rationale

Until now a beat's `pizarra` was `Vec<String>`: «Lines the teacher writes on
the board during this beat», with no time inside the beat. The sidecar
carried them as `board`, a formula sheet grouped by chapter. That is enough
for a summary, not for a board that follows the voice.

The owner chose «campo con ancla» (2026-12-03): the time comes from a phrase
the teacher says, written next to the note, rather than from a number of
seconds that would go stale with every change to the voice or the line.

Alternatives considered:

| Option | Why not |
|---|---|
| Seconds from the beat's start (`t = 1.4`) | Breaks whenever the voice, its speed or the line changes; the author cannot know the number before the render |
| Inline markers inside `say` (`… {pizarra:1} …`) | Changes the field every other tool reads and speaks; markers would have to be stripped before the voice and the subtitles |
| **An `en` field holding a phrase of `say`** (chosen) | The line stays as written; the anchor is checked against it at load; a tool that does not care ignores the field |

## 3. Acceptance criteria

- **AC1. A plain string is today's note.** `pizarra = ["v₀ = 8 m/s"]` still
  loads, and the note is timed at the beat's start.
- **AC2. A note may be a table.** Each entry is either a string or a table
  with `texto` (required), `en` (optional string) and `clave` (optional
  bool, default `false`). The table can be written inline,
  `{ texto = "…", en = "frase ancla", clave = true }`, or as
  `[[beat.pizarra]]`. Strings and inline tables can be mixed in one array.
- **AC3. Fail loud on the unknown.** The table denies unknown fields: a
  misspelled key fails at load (`Error::Toml`). The message names the key,
  its line and column, and the valid keys `texto`, `en`, `clave`. A table
  without `texto` fails at load naming `texto`.
- **AC4. The anchor sets the time.** A note with `en` is timed when that
  phrase starts being spoken, inside its beat's speech `[t0, habla]`.
  The time is interpolated by character position (§4.1).
- **AC5. An anchor must be in the line.** An `en` that is not an exact
  substring of the beat's `say` (case and accents matter) fails at
  validation with the typed `Error::Ancla { beat, nota, frase }`. Its
  message names `beat[i].pizarra[k].en` and the phrase. An empty or blank
  `en` is refused at validation by name. Neither case panics, and nothing is
  written.
- **AC6. `clave` passes through.** Each note's `clave` reaches the sidecar
  unchanged (`false` when absent or for a plain string).
- **AC7. The sidecar carries the timed board.** `<slug>.json` gains a
  `pizarra` array of `{"t": seconds, "texto": "…", "clave": bool}`, in time
  order (ties keep the file's order), with `t` rounded to the millisecond.
  It round-trips through JSON. This is how Akademos reads the board; other
  consumers may ignore the key.
- **AC8. Nothing else changes.** The four classes in
  `crates/guion-profesor/clases/` load unchanged. The sidecar's `board` (the
  formula sheet) lists the same lines whether they are written as strings or
  as tables. The video draws the board as before: the note's `texto`, with
  the same pacing.

## 4. Constraints & non-goals

### 4.1 Timing limitation: no sub-beat voice timing

`guion-profesor` speaks each beat as **one** clip (macOS `say`) and measures
only that clip's length. It has no sentence or word aligner. The aligners of
R-0019 and R-0020 live in `guion-audio` for reels, and `guion-profesor` does
not use them. So a phrase inside a line is **placed by interpolation**:

```
t = t0 + (habla − t0) × chars(say before the first occurrence of en) / chars(say)
```

Characters are Unicode scalar values. This assumes a uniform speaking rate
over the line, the same assumption the transcript cues already make
sentence by sentence. The error grows with the line's length, with pauses
at commas and periods, and with words whose spoken length differs from
their written length (numbers and symbols such as «v₀», «m/s²»). For an
exact time, open a new beat at the phrase: a beat's start is measured, not
estimated. When `guion-profesor` gets sub-beat timing, this formula is the
one thing to replace (SPEC-0021, `linea::momento`).

### 4.2 Other constraints

- The anchor is the **first** occurrence of `en` in `say`. If a phrase
  repeats, a longer anchor picks the later one.
- The on-video board is unchanged and does **not** use the anchors. It keeps
  revealing a beat's notes evenly over its speech. Within a beat, the video
  and Akademos may write a note at slightly different moments; across beats
  they agree.
- The `pizarra` array does not repeat the chapter wipes. A consumer that
  wipes its board per chapter reads `chapters[].t` from the same sidecar.
- `[[beat.pizarra]]` attaches to the last `[[beat]]`, and the keys after it
  belong to the note until the next header. Write the beat's own keys
  (`say`, `capitulo`, …) above it.
- No new dependencies (`serde_json` was already a dependency of the crate).

## 5. Decision log

- 2026-12-03 — **The owner: «campo con ancla».** Notes are timed by an
  anchor phrase of the beat's `say`, in an optional field, so that tools
  which do not care can ignore them.
- 2026-12-03 — **Extend the existing sidecar, not a new file.** The
  request allowed `<slug>.pizarra.json` or extending an existing sidecar,
  and preferred extending. `guion-profesor` already writes `<slug>.json` for the
  classroom player, so the timed board is its `pizarra` key. `board` stays
  as it was for its current readers.
- 2026-12-03 — **A custom `Deserialize`, not `#[serde(untagged)]`.** An
  untagged string-or-table enum reports every bad table as «data did not
  match any variant», which loses the misspelled key AC3 requires.
- 2026-12-03 — **Errors name the key and its line, not a dotted path.** A
  misspelled key fails in the TOML parser, which reports the line, the
  column, the key and the valid keys, not `beat[i].pizarra[k]`. This is the
  house's existing behaviour for every `deny_unknown_fields` struct
  (ADR-0004). A dotted path would need `serde_path_to_error`, a new
  dependency, for no more than the line already shows. Validation errors
  (AC5), raised after parsing, do carry the dotted path.
- 2026-12-03 — **Time order in the sidecar.** Within a beat an anchored note
  can come before a plain one written above it in the file. The array is
  sorted by `t` (stable) so a player can append notes as the clock passes
  them.
- 2026-12-03 — **Exact, case-sensitive match; a blank `en` is refused.** «An
  exact phrase of `say`», taken literally. A blank anchor would match at
  position 0, which only means «leave `en` out».

## Changelog

- 2026-12-03 — created and realized (AC1–AC8).
