### Acuens

*Sharpening software to its bare essential.*  
Minimal native tools, zero bloat, zero hidden dependencies, verifiable builds.

#### Artifacts

| Project | What it is | Footprint | Verification |
| :--- | :--- | :--- | :--- |
| [**otp**](https://github.com/acuens/otp) | Android TOTP 2FA authenticator in plain C — 0 Java, 0 Gradle, 0 third-party libs, 0 network permission | ~229 KB (3 ABIs) | [v1.0.0](https://github.com/acuens/otp/releases/tag/v1.0.0) · [Site](https://acuens.dev/otp/) · SLSA v1 |
| [**entropy**](https://github.com/acuens/entropy) | Offline password, BIP-39 mnemonic & key generator from one pure C99 core — 0 imports, 0 third-party libs, 0 network | 19 KB WASM + ~43–86 KB CLI | [v1.0.0](https://github.com/acuens/entropy/releases/tag/v1.0.0) · [App](https://acuens.dev/entropy/) · SLSA v1 |
| [**beam**](https://github.com/acuens/beam) | LAN computer ↔ phone file & text hub in pure C99 — QR pair, ChaCha20-Poly1305 E2EE via 10 KB WASM, no cloud or app | ~144–185 KB (Win/Linux/macOS) | [v1.0.1](https://github.com/acuens/beam/releases/tag/v1.0.1) · [Site](https://acuens.dev/beam/) · SLSA v1 |
| [**ui**](https://github.com/acuens/ui) | Pure-C99 zero-dependency vector micro UI engine — TrueType, COLR/CPAL Emoji, SVG icons & cursors, AVX2/NEON software renderer | ~230–252 KB demo (Linux/Win/macOS) | [v1.0.0](https://github.com/acuens/ui/releases/tag/v1.0.0) · [Site](https://acuens.dev/ui/) · SLSA v1 |

#### Principles

- **Radical simplicity** — cut everything that does not earn its bytes.
- **Verifiable by default** — every release is compiled from public source in GitHub Actions with SHA-256 checksums, certificate fingerprint pinning, and SLSA build provenance.
- **Privacy by architecture** — no telemetry, no accounts, no network permission unless the tool itself is networked.

---

Website: [acuens.dev](https://acuens.dev) · Notes & build logs: [@rootdrift](https://x.com/rootdrift)
