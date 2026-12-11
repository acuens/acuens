### Acuens

*Sharpening software to its bare essential.*  
Minimal native tools, zero bloat, zero hidden dependencies, verifiable builds.

#### Artifacts

| Project | What it is | Footprint | Verification |
| :--- | :--- | :--- | :--- |
| [**otp**](https://github.com/acuens/otp) | Android TOTP 2FA authenticator in plain C — 0 Java, 0 Gradle, 0 third-party libs, 0 network permission | ~230 KB (3 ABIs) | [v1.0.0](https://github.com/acuens/otp/releases/tag/v1.0.0) · SLSA v1 |

#### Principles

- **Radical simplicity** — cut everything that does not earn its bytes.
- **Verifiable by default** — every release is compiled from public source in GitHub Actions with SHA-256 checksums, certificate fingerprint pinning, and SLSA build provenance.
- **Privacy by architecture** — no telemetry, no accounts, no network permission unless the tool itself is networked.

---

Notes & build logs: [@rootdrift](https://x.com/rootdrift)
