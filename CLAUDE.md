# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Go guitar synthesizer built on the Karplus-Strong plucked-string algorithm. It is a Go port of the Real Python article "Build a Guitar Synthesizer: Play Musical Tablature in Python". Module: `github.com/adambezecny/digitar`. The only dependency is `gopkg.in/yaml.v3`.

The repo is also teaching material. Two long documents explain the code and should be kept in sync with it:
- `README.md` explains the Karplus-Strong algorithm in plain language, using the standalone `main.go`.
- `synth-tutorial.md` is the step-by-step port of the Python article and walks through the real packages. It quotes code from them, so when you change a function it shows, update the tutorial too.

The writing style is plain, simple English for beginners, and the code comments explain *why*.

## Commands

```bash
go build ./...                                    # build everything
go vet ./...
go run main.go                                    # standalone single-file demo (writes /tmp/pluck.wav)
go run ./examples/monophonic && afplay monophonic.wav   # also: pitches, polyphonic, arpeggio, instruments
go run ./cmd/play-chorus && afplay chorus.wav
go run ./cmd/play-diablo && afplay diablo.wav
go run ./cmd/play-tab demo/tabs/diablo-intro.yaml && afplay diablo-intro.wav
go run ./cmd/play-tab -o out.wav path/to/tab.yaml
```

There are no tests yet. Output is always WAV, because the standard library has no MP3 encoder (convert with `ffmpeg -i x.wav x.mp3`). The programs write their output to the current directory, so run them from the repo root. Relative impulse-response paths depend on this.

`demo/ir/` is currently empty. The Convolution effect needs `demo/ir/acoustic.wav`. `play-diablo` skips the effect if the file is missing, but `play-tab` on `diablo-intro.yaml` returns an error.

## Architecture

There are two independent layers.

1. **`main.go` (root, `package main`)**: a self-contained Karplus-Strong demo that uses only the standard library. The README discusses it line by line. It does not use the packages below. Keep it standalone.

2. **The library packages** follow this pipeline: tab → synthesis → mixing → effects → WAV.
   - `synth`: the core. `Pitch` is parsed from scientific notation (`A4`, `C#3`) and moved by `Adjust(semitones)`. `PluckedStringInstrument` has a tuning, a default vibration time and a damping value. `Synthesizer.Vibrate` runs Karplus-Strong for one string, using a `BurstGenerator` for the initial noise, and memoizes results in a map keyed by (frequency, duration, damping). `StrumStrings` turns a `Chord` plus a `Velocity` (direction and delay between strings) into a mix built with `Overlay`. `AudioTrack.AddAt` places samples at a `time.Duration` instant. `Timeline` and `MeasuredTimeline` track the current position. `RemoveDC` and `Normalize` handle post-processing.
   - `effects`: `Effect` is `func(samples []float64, sampleRate int) []float64`, and effects are composed with `Chain`. The package has Gain, LowShelfFilter (biquad), Reverb (allpass) and Convolution with an impulse-response WAV (FFT in `fft.go`). These are hand-written replacements for Python's Pedalboard.
   - `audio`: 16-bit PCM WAV read and write.
   - `tablature`: YAML song model (`models.go`) and `Play` (`player.go`). `Play` synthesizes each track, mixes the tracks by `Weight`, normalizes the result and writes it. Effect names and parameter keys follow Pedalboard's naming (`gain_db`, `cutoff_frequency_hz`, `impulse_response_filename`). Unknown effects are skipped with a warning, so tabs written for the Python version still play. Relative paths in a tab are resolved against the tab file's directory.
   - `cmd/*` are songs and the `play-tab` CLI. `examples/*` are the small step-by-step programs from the tutorial.

### Conventions that are easy to get wrong

- **String order:** `Chord` and `StringTuning.Strings` start with the *highest-pitched* string, the same order as the lines of a guitar tab. `TuningFromNotes` takes notes in the usual order, lowest to highest (`E2 … E4`), and reverses them. A YAML `frets` array is in tab order, high to low.
- A muted string is `synth.Muted` (`-1`). In YAML it is written `~`, and the `Frets` field is `[]*int`.
- Time is always `time.Duration`. Note offsets are exact fractions of a whole note, calculated with `synth.Fraction(d, num, den)` in integer maths. Avoid floats for time.
- `damping` must be in (0, 0.5]. 0.5 is a plain average, and lower values fade faster.
- In `tablature/models.go`, each `UnmarshalYAML` fills in defaults by decoding into a local method-less `plain` type, which avoids recursion. Use the same pattern when you add a field with a default. Validation lives in the `validate()` methods.
- The sample rate is `synth.AudioCDSampleRate` (44100) throughout.
