# Troubleshooting

- Source missing: distinguish baseline from expanded/explicit optional builds.
- No speech: check selected backend, local model/worker readiness, source activity and mixer routing; voice tests are audible.
- Echo or delayed audio: inspect monitor routing and fixed buffering delay. Avoid feedback loops; test recognition and speech on isolated paths.
- GPU memory or worker failures: check actual runtime diagnostics, resource availability and the release status. No bundled model weights or blanket live qualification.

When reporting a problem, include version, platform, OBS/browser version if relevant, the feature used, and reproducible steps. Redact account identifiers, tokens, private file paths and signed URLs from logs.

[Report an issue](https://github.com/myrqyry/live-latent-lab.sound/issues)

---

Documented against [public source aed0711](https://github.com/myrqyry/live-latent-lab.sound/tree/aed0711f9ae6ee9d9344c1ee3728d25150f9b382) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/live-latent-lab.sound/blob/main/README.md).
