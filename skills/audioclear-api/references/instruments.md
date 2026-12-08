# AudioClear API — Supported Instruments (83 Slugs)

Valid values for the optional `instruments` array on `POST /v1/audio-to-midi` and `POST /v1/audio-to-sheet-music`.

- Omit `instruments` completely for automatic instrument detection.
- Slugs are case-insensitive on input and normalized to lowercase snake_case, with duplicates removed.
- Passing an unsupported slug returns `422 invalid_parameter` with close-match suggestions.

## Keyboards & Pianos
- `accordion`
- `celesta`
- `church_organ`
- `clavinet`
- `electric_piano`
- `harpsichord`
- `organ`
- `piano`
- `acoustic_piano`
- `reed_organ`

## Guitars & Plucked Strings
- `acoustic_guitar`
- `banjo`
- `clean_electric_guitar`
- `distorted_electric_guitar`
- `dulcimer`
- `electric_guitar`
- `harp`
- `koto`
- `orchestral_harp`
- `shamisen`
- `sitar`

## Bass
- `acoustic_bass`
- `contrabass`
- `double_bass`
- `electric_bass`
- `synth_bass`

## Bowed Strings
- `cello`
- `string_ensemble`
- `synth_strings`
- `viola`
- `violin`

## Woodwinds & Reeds
- `alto_sax`
- `bagpipe`
- `baritone_sax`
- `bassoon`
- `blown_bottle`
- `clarinet`
- `english_horn`
- `flute`
- `flutes`
- `harmonica`
- `oboe`
- `ocarina`
- `pan_flute`
- `piccolo`
- `recorder`
- `shakuhachi`
- `shanai`
- `soprano_and_alto_sax`
- `soprano_sax`
- `tenor_sax`
- `whistle`

## Brass
- `brass_section`
- `french_horn`
- `synth_brass`
- `trombone`
- `trumpet`
- `tuba`

## Drums & Percussion
- `agogo`
- `chromatic_percussion`
- `drums`
- `glockenspiel`
- `kalimba`
- `marimba`
- `melodic_tom`
- `music_box`
- `reverse_cymbal`
- `steel_drums`
- `synth_drum`
- `taiko`
- `timpani`
- `tinkle_bell`
- `tubular_bells`
- `vibraphone`
- `woodblock`
- `xylophone`

## Vocals, Synths & Effects
- `orchestra_hit`
- `sound_effect`
- `synth_fx`
- `synth_lead`
- `synth_pad`
- `synth_voice`
- `voice`
