<a href="https://www.buymeacoffee.com/itsnilith"><img alt="Buy me a coffee - empty wallet sounds" width="420" src="https://img.buymeacoffee.com/button-api/?text=*empty%20wallet%20sounds*&amp;emoji=%F0%9F%8D%B5&amp;slug=itsnilith&amp;button_colour=e292ce&amp;font_colour=000000&amp;font_family=Comic&amp;outline_colour=000000&amp;coffee_colour=FFDD00" /></a>

# klaro.

**Learning, remembered.**

klaro. is a local-first desktop learning workspace for Windows and Apple silicon Macs. It brings your video
courses, documents, notes, spaced repetition and an AI tutor into one place, and keeps
everything on your own computer unless you explicitly connect something else.

Created by **itsnilith**. Licensed under **GNU AGPL-3.0**.

---

## What it does

- **Courses and lessons** — import an existing folder of videos without moving a single
  file, or build a course by hand. Modules, ordering, progress and resume are tracked per
  lesson.
- **A real player** — play/pause, seek, speed, volume, skip, keyboard shortcuts, fullscreen
  stage, subtitle tracks generated from transcripts, and a floating player so you can read
  notes while the video keeps playing.
- **Library** — PDFs, documents, slides, code, images and media, referenced in place.
  PDFs open in an integrated viewer with page-aware notes.
- **Notes** — block editor and Markdown, saved automatically, linked to the course, lesson,
  timestamp or PDF page they came from.
- **Concept maps & outlines** — mind maps, hierarchical outlines, flowcharts and timelines,
  with guided AI prompts that help you think through missing links without writing the map
  for you.
- **Review** — flashcards with an SM-2 scheduler (Again / Hard / Good / Easy), retention
  statistics, free-recall and plain-language practice, and card generation from your own
  notes or transcripts.
- **Tutor** — chat with a local Ollama model or any OpenAI-compatible endpoint. The tutor
  receives only the context you enable, retrieves passages from your indexed material, and
  cites the source of every claim.
- **Transcription** — any OpenAI-compatible `/audio/transcriptions` endpoint, or a
  whisper.cpp executable you already have. Transcripts become searchable, timestamped
  subtitles and retrieval sources.
- **Device sync** — direct LAN pairing with a six-digit code, X25519 key agreement and
  AES-256-GCM payloads. No account and no relay.
- **Portable or installed** — run from a self-contained portable folder, use the
  per-user Windows installer, or install the Apple-silicon macOS package.

## What it deliberately does not do

- No account, no telemetry, no analytics endpoint.
- No silent uploads. A provider only sees a request when you send one.
- No bundled AI model. Models are large; you choose and install one.
- No fake data. Every number on the dashboard comes from your own activity.

## Requirements

- Windows 10/11, 64-bit, or macOS 12+ on Apple silicon (M1 or newer).
- No administrator rights to run.
- For the tutor: [Ollama](https://ollama.com) (recommended) or an OpenAI-compatible API.
- For local transcription: a whisper.cpp build, or any local server exposing an
  OpenAI-compatible transcription endpoint.

## Build from source

See [docs/BUILD.md](docs/BUILD.md). In short:

```powershell
flutter pub get
flutter build windows --release
```

On an Apple silicon Mac, install Flutter 3.47.6 and Xcode 26 command-line tools, then build:

```sh
flutter pub get
flutter analyze
flutter test
flutter build macos --release
```

The `.app` is written to `build/macos/Build/Products/Release/klaro.app`. CI packages
and verifies its installation on an Apple-silicon runner. The
`Klaro-macOS-Apple-Silicon-1.0.0.pkg` installer will be attached to the Klaro release
after CI succeeds. Builds are ad-hoc signed and not Apple-notarized, so Gatekeeper
may require approval in **System Settings → Privacy & Security**. Klaro stores its data
in `~/Library/Application Support/Klaro` on macOS.

The macOS target provides courses, media playback, documents, notes, reviews, maps,
the tutor, and local device pairing/sync. whisper.cpp configuration, Windows-native
window styling, and the Rust native acceleration DLL are Windows-only; native engine
operations use the existing Dart fallbacks on macOS.

The portable layout is produced by `tool/package.ps1`.

## Portable layout

```
Klaro/
  klaro.exe
  userdata/    SQLite database, identity, media cache
  config/      reserved for exported configuration
  models/      optional local models
  cache/       generated subtitles and thumbnails
  logs/        klaro.log
  backups/     database snapshots
  docs/        this documentation
```

If the application folder is read-only, klaro. falls back to
`%LOCALAPPDATA%\Klaro` and says so in Settings → Storage.

## Privacy

Read [docs/PRIVACY.md](docs/PRIVACY.md). The short version: your files stay where they
are, the database is local, and network access happens only when you configure a provider
and send a message.

## Known limitations in 1.0

- Device sync transfers notes, courses, cards and progress; media files are not
  transferred yet.
- Pairing uses a short numeric code as the authenticator. It is rate-limited by a
  five-minute rotation, but it is not a PAKE; do not pair on an untrusted network.
- Picture-in-picture is an in-app floating player, not an OS-level PiP window.
- PDF text extraction depends on the PDF having a text layer; scanned documents are not
  OCR'd.

## License

GNU Affero General Public License v3.0. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
