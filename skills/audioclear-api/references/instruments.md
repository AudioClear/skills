# AudioClear API — Supported Instruments (63 Canonical Slugs)

Valid values for the optional `instruments` array (up to **16** unique instruments per request) on `POST /v1/audio-to-midi` and `POST /v1/audio-to-sheet-music`.

- Omit `instruments` completely for automatic instrument detection.
- Slugs are case-insensitive on input and normalized to canonical lowercase snake_case, with duplicates removed.
- Retired legacy aliases (`acoustic_piano` -> `piano`, `orchestral_harp` -> `harp`, `clean_electric_guitar` / `distorted_electric_guitar` -> `electric_guitar`, `contrabass` / `acoustic_bass` -> `double_bass`, `soprano_and_alto_sax` -> `alto_sax`, `flutes` -> `flute`) are automatically normalized to their canonical slug.
- Passing an unsupported slug returns `422 invalid_request` with close-match suggestions.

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
