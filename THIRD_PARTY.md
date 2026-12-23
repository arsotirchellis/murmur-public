# Bundled third-party software

The packaged app (`Murmur.app`) bundles the following, all running
locally:

This table is machine-read: the in-app **Settings → About → Open Source
Acknowledgements** list is served from it (`GET /api/acknowledgements`), so
keep the column layout intact and point every row's *License text* at a file
in `licenses/`.

| Component | Version | License | Source | License text |
|-----------|---------|---------|--------|--------------|
| whisper.cpp (`whisper-cli`, static build) | 1.9.1 | MIT | https://github.com/ggml-org/whisper.cpp | `licenses/WHISPER-CPP-MIT.txt` |
| Silero VAD model (`ggml-silero-vad.bin`, GGML conversion, used by whisper.cpp and CrispASR) | v5.1.2 | MIT | https://github.com/snakers4/silero-vad | `licenses/SILERO-VAD-MIT.txt` |
| NVIDIA NeMo-Speech.cpp diarization runtime (`nemotron/murmur-diar` + `libnemo_speech_asr*`, CPU build) | 0.1.0 @ 97a15af | Apache-2.0 | https://github.com/NVIDIA/NeMo-Speech.cpp | `licenses/NEMO-SPEECH-CPP-APACHE-2.0.txt` |
| ggml (`nemotron/libggml*`, dynamically linked by the diarization runtime) | 0.12.0 @ c03b4e2 | MIT | https://github.com/ggml-org/ggml | `licenses/GGML-MIT.txt` |
| transcribe.cpp English dictation runtime (`parakeet/murmur-parakeet`, Metal, ggml statically linked) | @ 7045d1c | MIT | https://github.com/anomalyco/transcribe.cpp | `licenses/TRANSCRIBE-CPP-MIT.txt` |
| CrispASR Cohere Transcribe 2 runtime (`cohere/crispasr`, arm64 Metal) | v0.8.57 @ 328e046 | MIT | https://github.com/CrispStrobe/CrispASR | `licenses/CRISPASR-MIT.txt` |
| c2pa-rs (`cohere/libc2pa_c.dylib`, dynamically linked by CrispASR) | 0.89.3 | Apache-2.0 OR MIT | https://github.com/contentauth/c2pa-rs | `licenses/APACHE-2.0.txt` |
| SentencePiece (statically linked into the diarization runtime) | @ 17d7580 | Apache-2.0 | https://github.com/google/sentencepiece | `licenses/APACHE-2.0.txt` |
| FFmpeg (static arm64 build) | 9.1 | **GPL v3** | build `1795207104_9.1` by https://ffmpeg.martin-riedl.de (upstream https://git.ffmpeg.org/ffmpeg.git) | `licenses/FFMPEG-GPL-3.0.txt` |
| Electron | 43.x | MIT | https://www.electronjs.org | `licenses/ELECTRON-MIT.txt` |
| Whisper speech models (`tiny`, `base`, `small`, `large-v3-turbo-q5_0`, `large-v3-turbo`, `large-v3`; downloaded on request, not bundled) | HF rev 5359861 | MIT (OpenAI Whisper) | https://huggingface.co/ggerganov/whisper.cpp | `licenses/WHISPER-MODEL-MIT.txt` |
| NVIDIA Nemotron 3 Diarization model, Q8 GGUF (downloaded on setup, not bundled; released checkpoint, not the `-preview`) | HF rev f667ed7 | OpenMDW-1.1 | https://huggingface.co/nvidia/Nemotron-3-Diarization | `licenses/NEMOTRON-3-DIARIZATION-OPENMDW-1.1.txt` |
| NVIDIA Parakeet Unified English 0.6B model, Q8 GGUF (downloaded on request for English dictation, not bundled) | HF rev 7e948f2 (GGUF conversion of `nvidia/parakeet-unified-en-0.6b`) | NVIDIA Open Model License | https://huggingface.co/handy-computer/parakeet-unified-en-0.6b-gguf | `licenses/NVIDIA-OPEN-MODEL-LICENSE.txt` |
| Cohere Transcribe 2 Nano 450M model, Q8 GGUF (downloaded on request, not bundled) | HF rev 9a191d6 (GGUF conversion of `CohereLabs/cohere-transcribe-2.0-nano`) | Apache-2.0 | https://huggingface.co/cstr/cohere-transcribe-2.0-nano-GGUF | `licenses/APACHE-2.0.txt` |
| Cohere Transcribe 2 2B model, Q8 GGUF (downloaded on request, not bundled) | HF rev 2965d84 (GGUF conversion of `CohereLabs/cohere-transcribe-2.0`) | Apache-2.0 | https://huggingface.co/cstr/cohere-transcribe-2.0-GGUF | `licenses/APACHE-2.0.txt` |

System audio is captured with a macOS Core Audio process tap (`bin/syscap`,
built from `tools/syscap.swift`) — no third-party audio driver is bundled or
required.

The packaged app includes all license texts listed above under
`Contents/Resources/app.asar` (`licenses/`) together with this inventory. All
bundled binaries are staged reproducibly by `tools/stage-bin.sh`: `whisper-cli`
is built statically by `tools/build-whisper.sh` from pinned `whisper.cpp`
v1.9.1; the diarization runtime is built reproducibly by
`tools/build-nemotron.sh` from the pinned revisions above (linking none of
NeMo-Speech.cpp's optional ASR language-model dependencies: KenLM, Flashlight
Text); the English dictation runtime is built by `tools/build-parakeet.sh` from
the pinned transcribe.cpp revision above (statically linked ggml); the Cohere
Transcribe 2 runtime (`cohere/crispasr` + `cohere/libc2pa_c.dylib`) is staged
by `tools/stage-cohere.sh` from the pinned CrispASR macOS arm64 release archive
(SHA-256 verified); FFmpeg is staged by `tools/stage-ffmpeg.sh` (SHA-256
verified); and `bin/ggml-silero-vad.bin` is staged by `tools/stage-vad.sh`
(SHA-256 verified GGML conversion of Silero VAD v5.1.2 from
`ggml-org/whisper-vad`).

Builds before the Nemotron engine shipped sherpa-onnx with pyannote
segmentation-3.0 and TitaNet-small models. Those files may remain in an
existing `models/diarization/` folder (they are never deleted automatically)
but this build neither bundles, downloads nor runs them.

## FFmpeg GPL v3 Source Code

Murmur bundles an unmodified static arm64 build of **FFmpeg 9.1** (`1795207104_9.1` by [martin-riedl.de](https://ffmpeg.martin-riedl.de)), licensed under the **GNU General Public License v3** ([`licenses/FFMPEG-GPL-3.0.txt`](licenses/FFMPEG-GPL-3.0.txt)). The complete corresponding upstream source code is available at https://git.ffmpeg.org/ffmpeg.git (tag `n9.1`).
