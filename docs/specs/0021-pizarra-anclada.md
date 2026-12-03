# SPEC-0021 — «Pizarra anclada»

- **Status:** In review
- **Realizes:** [R-0021](../requirements/0021-pizarra-anclada.md)
- **Created:** 2026-12-03
- **Module(s):** `guion-profesor` (`clase`, `linea`, `main`, one line of `dibujo`)

## 1. Motivation

Realizes R-0021 in one change inside `guion-profesor`. No other crate is
touched and no dependency is added, so the layering of `CLAUDE.md` §2 is
unaffected.

## 2. Design

### Module layout

```
guion-profesor/src/
├── clase.rs   # Beat.pizarra: Vec<String> → Vec<Nota>
│              # + Nota { texto, en: Option<String>, clave: bool }
│              # + NotaTabla (private, deny_unknown_fields) + impl Deserialize for Nota
│              # + Error::Ancla { beat, nota, frase }; validate() checks every `en`
├── linea.rs   # + Trazo { t, texto, clave } (Serialize + Deserialize)
│              # + Linea::pizarra(&Clase) -> Vec<Trazo>; fn momento (interpolation)
├── main.rs    # + Sidecar.pizarra; the sidecar is built by fn sidecar() (testable)
└── dibujo.rs  # draws `nota.texto` where it drew the string (same picture)
```

### The TOML (AC1, AC2)

```toml
[[beat]]
say = "Frena a cuatro metros por segundo cada segundo."
pizarra = [
  "a = 4 m/s²",                                                     # beat start
  { texto = "v = v₀ − a·t", en = "cada segundo", clave = true },  # anchored, key idea
]

[[beat]]
say = "Y se detiene en dos segundos."
[[beat.pizarra]]
texto = "t = v₀ / a = 2 s"
en = "dos segundos"
```

### String or table (AC2, AC3)

`Nota` implements `Deserialize` by hand with a `Visitor` and
`deserialize_any`:

- `visit_str` → `Nota { texto, en: None, clave: false }`;
- `visit_map` → `NotaTabla::deserialize(MapAccessDeserializer::new(map))`.
  `NotaTabla` derives `Deserialize` with `deny_unknown_fields`, so serde's own
  «unknown field `x`, expected one of `texto`, `en`, `clave`» and «missing
  field `texto`» reach the TOML error with their line and column.

`#[serde(untagged)]` was rejected: it replaces both messages with «data did
not match any variant of untagged enum» (R-0021 decision log).

### Validation (AC5)

In `validate()`, after the beat's `say` and `demo` checks, for each note
`k` of beat `i`, with `en = Some(f)`:

1. `f.trim().is_empty()` → `Error::Invalid("beat[i].pizarra[k].en: empty phrase …")`;
2. `!say.contains(f)` → `Error::Ancla { beat: i, nota: k, frase: f }`, shown as
   `beat[i].pizarra[k].en: "f" is not a phrase of beat[i].say`.

The traversal order is fixed (beats, then notes), so the first error is
deterministic. `load` fails before `run` creates the output folder, so a bad
anchor writes nothing.

### Timing (AC1, AC4)

`Linea::pizarra` zips beats with their `Tramo`s and maps each note through
`momento(say, nota, tramo)`:

- no `en` → `tramo.t0`;
- `en` at byte index `i` (first occurrence, `str::find`) →
  `t0 + (habla − t0) × say[..i].chars().count() / say.chars().count()`.

The result is `round3`'d, and the vector is stably sorted by `t`
(`f64::total_cmp`). Notes of different beats never swap: a beat's notes lie
in `[t0, habla]`, and the next beat starts at `t1 ≥ habla`. The
interpolation is documented as a limitation in R-0021 §4.1.

### Sidecar (AC6, AC7, AC8)

`Sidecar` (`<slug>.json`) gains, for the first beat of the example above
spoken from 0 s to 4 s (`cada segundo` starts after 34 of 47 characters):

```json
"pizarra": [
  { "t": 0.0,   "texto": "a = 4 m/s²",   "clave": false },
  { "t": 2.894, "texto": "v = v₀ − a·t", "clave": true }
]
```

`board` is built from `nota.texto`, so it lists the same lines as before.
Building the sidecar moves from `run` into `fn sidecar(clase, plan, cues)`,
the same code, so a test can check it without `say` or `ffmpeg`.

## 3. Acceptance-criteria checklist

All tests are in `crates/guion-profesor/src/`; `cargo test -p guion-profesor r0021`
runs them.

| AC | Test |
|----|------|
| AC1 | `linea::tests::r0021_ac1_a_plain_note_is_written_at_its_beat_start` |
| AC2 | `clase::tests::r0021_ac2_a_note_is_a_string_or_a_table_inline_or_as_array_of_tables` |
| AC3 | `clase::tests::r0021_ac3_a_misspelled_note_key_fails_at_load_naming_it` |
| AC4 | `linea::tests::r0021_ac4_an_anchored_note_is_timed_inside_its_beat` |
| AC5 | `clase::tests::r0021_ac5_an_anchor_not_in_say_names_the_beat_and_the_phrase` |
| AC6 | `linea::tests::r0021_ac6_clave_passes_through`; `tests::r0021_ac7_ac8_the_sidecar_adds_the_timed_board_and_keeps_the_old_one` |
| AC7 | `linea::tests::r0021_ac7_the_timed_board_round_trips_as_json`; `tests::r0021_ac7_ac8_the_sidecar_adds_the_timed_board_and_keeps_the_old_one` |
| AC8 | `clase::tests::r0021_ac8_the_existing_classes_load_unchanged`; `tests::r0021_ac7_ac8_the_sidecar_adds_the_timed_board_and_keeps_the_old_one` |
