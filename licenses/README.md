# Bundled license texts

Verbatim license texts for everything in the `THIRD_PARTY.md` inventory.
That table's *License text* column maps each component to its file here, and
the in-app Acknowledgements list (Settings → About) serves these files
through `GET /api/licenses/<file>`.

- `WHISPER-CPP-MIT.txt` — whisper.cpp (`whisper-cli`).
- `SILERO-VAD-MIT.txt` — Silero VAD (`ggml-silero-vad.bin`), used by both
  whisper.cpp and CrispASR.
- `APACHE-2.0.txt` — SentencePiece (statically linked into the diarization
  runtime), c2pa-rs (`cohere/libc2pa_c.dylib`, dual-licensed Apache-2.0 OR
  MIT), and the downloaded Cohere Transcribe 2 Nano 450M and 2B models.
- `NEMO-SPEECH-CPP-APACHE-2.0.txt` — NVIDIA NeMo-Speech.cpp's license verbatim
  (Apache-2.0 plus NVIDIA's retrieval disclaimer) and its NOTICE.
- `GGML-MIT.txt` — ggml, linked by the diarization runtime.
- `NEMOTRON-3-DIARIZATION-OPENMDW-1.1.txt` — the OpenMDW License Agreement 1.1
  covering the downloaded Nemotron 3 Diarization model.
- `TRANSCRIBE-CPP-MIT.txt` — transcribe.cpp, the English dictation runtime
  (`parakeet/murmur-parakeet`).
- `CRISPASR-MIT.txt` — CrispASR, the Cohere Transcribe 2 runtime
  (`cohere/crispasr`).
- `NVIDIA-OPEN-MODEL-LICENSE.txt` — the NVIDIA Open Model License covering the
  downloaded Parakeet Unified English model (“Licensed by NVIDIA Corporation
  under the NVIDIA Open Model License”).
- `FFMPEG-GPL-3.0.txt` — GNU GPL v3, covering the bundled FFmpeg build.
- `ELECTRON-MIT.txt` — Electron.
- `WHISPER-MODEL-MIT.txt` — the downloaded Whisper models (OpenAI Whisper).

Asset provenance and upstream links are listed in `THIRD_PARTY.md`.
