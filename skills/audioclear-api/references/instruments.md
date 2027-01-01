# AudioClear API — Supported Instruments (63 Canonical Slugs)

Valid values for the optional `instruments` array (1–16 unique instruments per request) on `POST /v1/audio-to-midi` and `POST /v1/audio-to-sheet-music`.

- Omit `instruments` (or pass `null`) for automatic instrument detection. An empty array (`[]`) is rejected with `422 invalid_request`.
- Pass exact canonical lowercase `snake_case` slugs (up to **16** unique instruments per request; trimmed, matched case-insensitively, and deduplicated).
- Hyphenated or space-separated strings (e.g. `electric-guitar`, `electric guitar`) and other unknown values are rejected with `422 invalid_request` and close-match `suggestions`.

## Keys (9)
- `piano` — Piano
- `electric_piano` — Electric Piano
- `organ` — Organ
- `accordion` — Accordion
- `harpsichord` — Harpsichord
- `church_organ` — Church Organ
- `reed_organ` — Reed Organ
- `celesta` — Celesta
- `clavinet` — Clavinet

## Guitar (2)
- `acoustic_guitar` — Acoustic Guitar
- `electric_guitar` — Electric Guitar

## Bass (3)
- `electric_bass` — Electric Bass
- `double_bass` — Double Bass
- `synth_bass` — Synth Bass

## Strings (5)
- `violin` — Violin
- `cello` — Cello
- `string_ensemble` — String Ensemble
- `viola` — Viola
- `harp` — Harp

## Woodwinds (17)
- `flute` — Flute
- `clarinet` — Clarinet
- `alto_sax` — Alto Saxophone
- `tenor_sax` — Tenor Saxophone
- `oboe` — Oboe
- `bassoon` — Bassoon
- `harmonica` — Harmonica
- `baritone_sax` — Baritone Saxophone
- `recorder` — Recorder
- `piccolo` — Piccolo
- `english_horn` — English Horn
- `whistle` — Whistle
- `ocarina` — Ocarina
- `soprano_sax` — Soprano Saxophone
- `pan_flute` — Pan Flute
- `shakuhachi` — Shakuhachi
- `bagpipe` — Bagpipe

## Brass (6)
- `trumpet` — Trumpet
- `trombone` — Trombone
- `french_horn` — French Horn
- `brass_section` — Brass Section
- `tuba` — Tuba
- `synth_brass` — Synth Brass

## Voice & Synths (5)
- `voice` — Voice
- `synth_lead` — Synth Lead
- `synth_pad` — Synth Pad
- `synth_strings` — Synth Strings
- `synth_voice` — Synth Voice

## Percussion (13)
- `drums` — Drum Set
- `timpani` — Timpani
- `vibraphone` — Vibraphone
- `marimba` — Marimba
- `xylophone` — Xylophone
- `glockenspiel` — Glockenspiel
- `tubular_bells` — Tubular Bells
- `music_box` — Music Box
- `dulcimer` — Dulcimer
- `kalimba` — Kalimba
- `steel_drums` — Steel Drums
- `melodic_tom` — Melodic Tom
- `synth_drum` — Synth Drum

## Plucked Strings (3)
- `banjo` — Banjo
- `sitar` — Sitar
- `koto` — Koto
