### Acuens

*Sharpening software to its bare essential.*  
Minimal native tools, zero bloat, zero hidden dependencies, verifiable builds.

#### Live Browser Apps & Offline Labs ([acuens.app](https://acuens.app/))

| App / Workbench | What runs locally in your browser (0 uploads · 0 servers) | Direct Links |
| :--- | :--- | :--- |
| [**Acuens VM**](https://acuens.app/vm/) | Real 64-bit RISC-V Linux, OpenWrt 25.12, Alpine 3.25, C99/Lua/JS/MicroPython & MIT xv6 in **115 KB** zero-dependency WASM with `< 1 ms` CoW rollback | [Catalog](https://acuens.app/vm/) · [OpenWrt 25.12 Lab](https://acuens.app/vm/openwrt/) · [OpenWrt Guide](https://acuens.app/vm/openwrt-playground/) · [C & Scripting](https://acuens.app/vm/compiler/) · [Alpine](https://acuens.app/vm/alpine/) · [MIT xv6](https://acuens.app/vm/xv6/) |
| [**Acuens PDF**](https://acuens.app/pdf/) | Private offline PDF workbench — Privacy X-Ray, permanent PII redaction, forensics audit, contract compare, honest compression, Bates numbering & batch pipeline | [Open PDF Suite](https://acuens.app/pdf/) · [PII Redaction](https://acuens.app/pdf/redact-pii/) · [Forensics](https://acuens.app/pdf/forensics/) · [Security](https://acuens.app/pdf/security/) |

#### Open-Source Artifacts (MIT & Corresponding Sources)

| Project | What it is | Footprint | Verification |
| :--- | :--- | :--- | :--- |
| [**otp**](https://github.com/acuens/otp) | Android TOTP 2FA authenticator in plain C — 0 Java, 0 Gradle, 0 third-party libs, 0 network permission | ~229 KB (3 ABIs) | [v1.0.0](https://github.com/acuens/otp/releases/tag/v1.0.0) · [Site](https://acuens.dev/otp/) · SLSA v1 |
| [**entropy**](https://github.com/acuens/entropy) | Offline password, BIP-39 mnemonic & key generator from one pure C99 core — 0 imports, 0 third-party libs, 0 network | 19 KB WASM + ~43–86 KB CLI | [v1.0.0](https://github.com/acuens/entropy/releases/tag/v1.0.0) · [App](https://acuens.dev/entropy/) · SLSA v1 |
| [**beam**](https://github.com/acuens/beam) | LAN computer ↔ phone file & text hub in pure C99 — QR pair, ChaCha20-Poly1305 E2EE via 10 KB WASM, pagination, deletion, zero-plaintext logs & live inbox sync, no cloud or app | ~152–154 KB (Win/Linux) | [v1.1.1](https://github.com/acuens/beam/releases/tag/v1.1.1) · [Site](https://acuens.dev/beam/) · SLSA v1 |
| [**sys**](https://github.com/acuens/sys) | Pure-C99 zero-dependency hardware probe, live telemetry & local-AI GGUF fit engine (CLI + level-0 C library) | ~100–138 KB CLI (Win/Linux/macOS) | [v1.0.0](https://github.com/acuens/sys/releases/tag/v1.0.0) · [Site](https://acuens.dev/sys/) · SLSA v1 |
| [**tls**](https://github.com/acuens/tls) | Pure-C99 zero-dependency cryptography, strict X.509 & Sans-I/O TLS 1.3 with post-quantum X25519MLKEM768 (RFC 10024 / FIPS 203), no OpenSSL or sockets | ~150–164 KB CLI + 107 KB WASM | [v1.0.0](https://github.com/acuens/tls/releases/tag/v1.0.0) · [Site](https://acuens.dev/tls/) · SLSA v1 |
| [**pack**](https://github.com/acuens/pack) | Pure-C99 zero-dependency compression, archives, hashes & FastCDC — Deflate/gzip, Zstandard (RFC 8878 + dicts), ZIP64, TAR, BLAKE3, no zlib/libzstd/libm | ~154–181 KB CLI + 94 KB WASM | [v1.0.0](https://github.com/acuens/pack/releases/tag/v1.0.0) · [Site](https://acuens.dev/pack/) · SLSA v1 |
| [**pty**](https://github.com/acuens/pty) | Pure-C99 zero-dependency pseudo terminals with process-tree control (ConPTY + Job Object / POSIX) & 0-alloc DEC VT500/xterm virtual screen | ~62–100 KB CLI + 22 KB WASM | [v1.0.0](https://github.com/acuens/pty/releases/tag/v1.0.0) · [Site](https://acuens.dev/pty/) · SLSA v1 |
| [**net**](https://github.com/acuens/net) | Pure-C99 networking stack & native event loop (`IOCP` / `io_uring` / `epoll` / `kqueue`) with post-quantum TLS 1.3 (acuens/tls) — DNS, pooled HTTP/1.1 & HTTP/2 (HPACK), SSE, WebSocket, server, proxies & local IPC | ~258–269 KB CLI (~158–169 KB plain) | [v1.1.0](https://github.com/acuens/net/releases/tag/v1.1.0) · [Site](https://acuens.dev/net/) · SLSA v1 |
| [**image**](https://github.com/acuens/image) | Pure-C99 integer-exact image codecs (JPEG, PNG + palette quant, WebP lossless/lossy, QOI, BMP, ICO), linear-light resizing, lossless EXIF/GPS strip & pHash/dHash | ~206–229 KB CLI + 155 KB WASM | [v1.0.0](https://github.com/acuens/image/releases/tag/v1.0.0) · [Site](https://acuens.dev/image/) · SLSA v1 |
| [**sh**](https://github.com/acuens/sh) | Pure-C99 forkless POSIX/Bash shell with ~70 built-in Unix tools (`find`, `grep`, `rg`, `jq`, `sed`, `awk`, `tar`, `unzip`, `zstd`), threaded pipelines & interactive UX | ~386–395 KB CLI (Linux/Win) | [v1.1.1](https://github.com/acuens/sh/releases/tag/v1.1.1) · [Site](https://acuens.dev/sh/) · SLSA v1 |
| [**git**](https://github.com/acuens/git) | Pure-C99 standalone Git client & stateless C library — 29 commands, `--json` everywhere, post-quantum HTTPS TLS 1.3, no OpenSSL/libcurl/MSYS2 | ~406–415 KB CLI (~230–232 KB offline) | [v1.0.0](https://github.com/acuens/git/releases/tag/v1.0.0) · [Site](https://acuens.dev/git/) · SLSA v1 |
| [**audio**](https://github.com/acuens/audio) | Pure-C99 zero-dependency real-time audio I/O (WASAPI + loopback, ALSA/PipeWire, CoreAudio), lock-free 0-malloc ring, bit-exact sinc resampler & RF64 WAV | ~65–70 KB CLI + 18 KB WASM | [v1.0.0](https://github.com/acuens/audio/releases/tag/v1.0.0) · [Site](https://acuens.dev/audio/) · SLSA v1 |
| [**vm-sources**](https://github.com/acuens/vm-sources) | Self-hosted GPL-2.0 / MIT corresponding sources, minimal Linux 7.3.11 RV64 & BusyBox 1.38.0 configs, patches & deterministic recipes for `acuens.app/vm/` | Full source archive | [v1.6.1](https://github.com/acuens/vm-sources/releases/tag/v1.6.1) · [Live Lab](https://acuens.app/vm/openwrt/) |

#### Core Engines (Private Source)

| Engine | What it powers | Footprint | Overview |
| :--- | :--- | :--- | :--- |
| **ui** | Pure-C99 zero-dependency vector micro UI engine — Vulkan 1.1 & Metal GPU (0-SDK, 0-black-frame takeover), compute shaders, SPIR-V 1.3, TrueType, COLR/CPAL Emoji, SVG & AVX2/NEON | ~298–318 KB demo (Linux/Win/macOS) | [acuens.dev/ui](https://acuens.dev/ui/) |
| **synth** | Pure-C99 zero-dependency procedural music, SFX & broadcast mastering engine — FFT convolution reverb, BS.1770 loudness, bit-exact across compilers | ~158–167 KB CLI + ~319–368 KB Studio | [acuens.dev/synth](https://acuens.dev/synth/) |
| **press** | Pure-C99 zero-dependency vector publishing engine — Markdown+, Print CSS, TeX math, charts & SVG to PDF 1.7 and EPUB 3.3 | ~394–399 KB CLI + ~457–466 KB Studio | [acuens.dev/press](https://acuens.dev/press/) |
| **infer** | Pure-C99 zero-dependency GGUF inference engine (LLM, embeddings, Whisper/Cohere/FireRed ASR & VAD) on AVX2/NEON CPU and Vulkan 1.1 (`VK_EXT_shader_object`, low-prio GPU & KV rewind) | ~222–226 KB CLI (Linux/Win) | [acuens.dev/infer](https://acuens.dev/infer/) · [Models](https://huggingface.co/collections/acuens/acuens-infer-v10-verified-local-gguf-models-6b26d07ea20210a27c78a5bd) |
| **demux** | Pure-C99 zero-dependency audio & subtitle demuxer/decoder (MP4/MKV/WebM/Ogg/WAV/FLAC/MP3/AAC-LC/Opus/Vorbis/AC-3 & E-AC-3 7.1, SRT/ASS/WebVTT/tx3g) — 0 B video reads, 16 kHz ASR resampler | ~282–296 KB CLI (Linux/Win/macOS) | [acuens.dev/demux](https://acuens.dev/demux/) |
| **vm** | Pure-C99 zero-dependency dual-backend micro-VM — Win WHPX & Linux KVM 16-core x86_64 + deterministic RV64GC, multi-disk AVMCOW1, 4× 9P2000.L jails, user NAT, host seccomp/Job sandbox & compressed snapshots | ~210–243 KB CLI + 91 KB WASM | [acuens.dev/vm](https://acuens.dev/vm/) |

#### Principles

- **Radical simplicity** — cut everything that does not earn its bytes.
- **Verifiable by default** — open-source releases are compiled from public source in GitHub Actions with SHA-256 checksums, certificate fingerprint pinning, and SLSA build provenance.
- **Privacy by architecture** — no telemetry, no accounts, no network permission unless the tool itself is networked.

---

Apps: [acuens.app](https://acuens.app/) · Engineering: [acuens.dev](https://acuens.dev/) · Models: [Hugging Face](https://huggingface.co/acuens) · Notes & build logs: [@rootdrift](https://x.com/rootdrift)
