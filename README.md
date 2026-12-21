### Acuens

*Sharpening software to its bare essential.*  
Minimal native tools, zero bloat, zero hidden dependencies, verifiable builds.

#### Artifacts

| Project | What it is | Footprint | Verification |
| :--- | :--- | :--- | :--- |
| [**otp**](https://github.com/acuens/otp) | Android TOTP 2FA authenticator in plain C — 0 Java, 0 Gradle, 0 third-party libs, 0 network permission | ~229 KB (3 ABIs) | [v1.0.0](https://github.com/acuens/otp/releases/tag/v1.0.0) · [Site](https://acuens.dev/otp/) · SLSA v1 |
| [**entropy**](https://github.com/acuens/entropy) | Offline password, BIP-39 mnemonic & key generator from one pure C99 core — 0 imports, 0 third-party libs, 0 network | 19 KB WASM + ~43–86 KB CLI | [v1.0.0](https://github.com/acuens/entropy/releases/tag/v1.0.0) · [App](https://acuens.dev/entropy/) · SLSA v1 |
| [**beam**](https://github.com/acuens/beam) | LAN computer ↔ phone file & text hub in pure C99 — QR pair, ChaCha20-Poly1305 E2EE via 10 KB WASM, no cloud or app | ~144–185 KB (Win/Linux/macOS) | [v1.0.1](https://github.com/acuens/beam/releases/tag/v1.0.1) · [Site](https://acuens.dev/beam/) · SLSA v1 |
| [**ui**](https://github.com/acuens/ui) | Pure-C99 zero-dependency vector micro UI engine — Vulkan 1.1 & Metal GPU (0-SDK, 0-black-frame takeover), compute shaders, SPIR-V 1.3, TrueType, COLR/CPAL Emoji, SVG & AVX2/NEON | ~298–318 KB demo (Linux/Win/macOS) | [v2.0.0](https://github.com/acuens/ui/releases/tag/v2.0.0) · [Site](https://acuens.dev/ui/) · SLSA v1 |
| [**synth**](https://github.com/acuens/synth) | Pure-C99 zero-dependency procedural music, SFX & broadcast mastering engine — FFT convolution reverb, BS.1770 loudness, bit-exact across compilers | ~158–167 KB CLI + ~319–368 KB Studio | [v1.0.0](https://github.com/acuens/synth/releases/tag/v1.0.0) · [Site](https://acuens.dev/synth/) · SLSA v1 |
| [**sys**](https://github.com/acuens/sys) | Pure-C99 zero-dependency hardware probe, live telemetry & local-AI GGUF fit engine (CLI + level-0 C library) | ~100–138 KB CLI (Win/Linux/macOS) | [v1.0.0](https://github.com/acuens/sys/releases/tag/v1.0.0) · [Site](https://acuens.dev/sys/) · SLSA v1 |
| [**press**](https://github.com/acuens/press) | Pure-C99 zero-dependency vector publishing engine — Markdown+, Print CSS, TeX math, charts & SVG to PDF 1.7 and EPUB 3.3 | ~391–407 KB CLI + ~455–476 KB Studio | [v1.1.5](https://github.com/acuens/press/releases/tag/v1.1.5) · [Site](https://acuens.dev/press/) · SLSA v1 |
| [**infer**](https://github.com/acuens/infer) | Pure-C99 zero-dependency GGUF inference engine (LLM, embeddings, Whisper/Cohere/FireRed ASR & VAD) on AVX2/NEON CPU and Vulkan 1.1 | ~222–249 KB CLI (Linux/Win/macOS) | [v1.0.0](https://github.com/acuens/infer/releases/tag/v1.0.0) · [Site](https://acuens.dev/infer/) · [Models](https://huggingface.co/collections/acuens/acuens-infer-v10-verified-local-gguf-models-6b26d07ea20210a27c78a5bd) · SLSA v1 |
| [**demux**](https://github.com/acuens/demux) | Pure-C99 zero-dependency audio & subtitle demuxer/decoder (MP4/MKV/WebM/WAV/FLAC/MP3/AAC-LC, SRT/ASS/WebVTT/tx3g) — 0 B video reads, 16 kHz ASR resampler | ~158–182 KB CLI (Linux/Win/macOS) | [v1.0.0](https://github.com/acuens/demux/releases/tag/v1.0.0) · [Site](https://acuens.dev/demux/) · SLSA v1 |
| [**tls**](https://github.com/acuens/tls) | Pure-C99 zero-dependency cryptography, strict X.509 & Sans-I/O TLS 1.3 with post-quantum X25519MLKEM768 (RFC 10024 / FIPS 203), no OpenSSL or sockets | ~150–164 KB CLI + 107 KB WASM | [v1.0.0](https://github.com/acuens/tls/releases/tag/v1.0.0) · [Site](https://acuens.dev/tls/) · SLSA v1 |
| [**vm**](https://github.com/acuens/vm) | Pure-C99 zero-dependency dual-backend micro-VM — Win WHPX & Linux KVM 16-core x86_64 + deterministic RV64GC, Raw/VDI/QCOW2 CoW, 9P2000.L, &lt;1 ms snapshots | ~158–189 KB CLI + 81 KB WASM | [v2.0.0](https://github.com/acuens/vm/releases/tag/v2.0.0) · [Site](https://acuens.dev/vm/) · SLSA v1 |

#### Principles

- **Radical simplicity** — cut everything that does not earn its bytes.
- **Verifiable by default** — every release is compiled from public source in GitHub Actions with SHA-256 checksums, certificate fingerprint pinning, and SLSA build provenance.
- **Privacy by architecture** — no telemetry, no accounts, no network permission unless the tool itself is networked.

---

Website: [acuens.dev](https://acuens.dev) · Models: [Hugging Face](https://huggingface.co/acuens) · Notes & build logs: [@rootdrift](https://x.com/rootdrift)
