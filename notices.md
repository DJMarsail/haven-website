# Haven: third-party components

Haven 0.9.0 includes the open-source software and models below. The full
licence text of every bundled component is in the app (Settings → About
and licences → *Show all third-party licences*) and in
`resources\haven\dist\licenses\THIRD_PARTY_LICENSES.txt` in Haven's
installation folder; Electron's and Chromium's notices are in
`LICENSE.electron.txt` and `LICENSES.chromium.html` next to `Haven.exe`.
Generated from the built installer by `packaging/licenses.py`.

## Models

| Model | Licence | Notes |
|---|---|---|
| Qwen3.5-9B / Qwen3.5-4B (Qwen team, Alibaba Cloud), Q4_K_M GGUF by Unsloth | Apache 2.0 | Downloaded on first launch from Hugging Face, pinned commit, SHA-256 checked. Qwen publishes the Apache 2.0 text as its LICENSE; Unsloth's copies are tagged Apache 2.0 |
| Whisper base.en (OpenAI), CTranslate2 conversion by SYSTRAN | MIT | Bundled |
| Silero VAD (Silero Team) | MIT | Bundled in faster-whisper |
| Pocket TTS weights (Kyutai) | CC BY 4.0 | Bundled, unmodified. Attribution in Settings → About and licences. Kyutai's use restrictions (no voice impersonation or cloning without consent, no deception, no illegal or harmful content) are passed on in `TERMS.md` |
| "Alba" voice embedding (Alba MacKenna, via Kyutai's tts-voices) | CC BY 4.0 | Bundled with Pocket TTS; not used by Haven's voices. Credited in the app |
| Haven's built-in voices | Haven's own | Synthetic (VoxCPM2 voice design, Apache 2.0) |

## Software

| Component | Licence |
|---|---|
| Electron 45, Chromium, Node.js | MIT, BSD-3-Clause and others (Electron's notices) |
| CPython 3.12.16 (python-build-standalone) | PSF-2.0 (with bundled OpenSSL, zlib, SQLite, libffi, bzip2, xz licences in its LICENSE) |
| llama.cpp b13032, Vulkan build | MIT, plus its vendored licences and LLVM OpenMP |
| faster-whisper 1.2.1, CTranslate2 4.9.2 | MIT |
| ONNX Runtime 1.32.0 | MIT |
| Pocket TTS 4.0.1 (code, github.com/kyutai-labs/pocket-tts) | MIT |
| PyTorch 2.15.0 (CPU) | BSD-3-Clause family (Apache-2.0, LLVM exception, BSL-1.0, ISC, MIT, Zlib in its notices); includes Intel OpenMP (`libiomp5md.dll`), redistributable |
| NumPy, SciPy (with OpenBLAS), psutil, soundfile, Uvicorn | BSD-3-Clause |
| Pillow | MIT-CMU |
| huggingface_hub, tokenizers, safetensors, sentencepiece | Apache 2.0 |
| FastAPI, Pydantic, einops, and other pure-Python helpers | MIT, BSD, ISC, Apache 2.0 (each listed in the full text) |
| certifi (CA certificates), tqdm (progress bars) | MPL-2.0 (tqdm: MPL-2.0 and MIT); their source ships unmodified with the app |
| KaTeX | MIT |

## LGPL components

`libsndfile_x64.dll` (soundfile's prebuilt library, from
[libsndfile-binaries](https://github.com/bastibe/libsndfile-binaries) commit
`1ac5f9412ced`, whose file matches Haven's byte for byte) was built with
vcpkg on 2024-12-30 and contains libsndfile 1.2.2 (LGPL 2.1+), mpg123
1.32.9 (LGPL 2.1; vcpkg's version since 2024-11-26) and LAME 3.100 (LGPL
2+), with FLAC 1.4.3, Ogg, Vorbis 1.3.7 and Opus 1.5.2 (BSD). Compliance:

- dynamically loaded from a separate file in Haven's folder, which users
  may replace;
- LGPL 2.1 text included with the full licences;
- written source offer in the licences text and the app;
- the complete corresponding source is packaged for the
  [release](https://github.com/DJMarsail/haven-website/releases) as `Haven-0.9.0-LGPL-sources.zip`
  (checksum in `SHA256SUMS-lgpl-sources.txt`): the upstream archives, the
  vcpkg port files and patches, and libsndfile-binaries' build
  configuration (`packaging/lgpl_sources.py`). mpg123 1.32.7 is included
  too, in case the build machine's vcpkg predated 1.32.9.

## Not shipped

PyAV and FFmpeg (removed: PyAV's wheel bundles GPL-licensed x264 and x265,
and Haven never decodes audio files; a stub keeps faster-whisper's import
working), F5-TTS, VoxCPM2, Ollama, NVIDIA CUDA libraries, openWakeWord.
