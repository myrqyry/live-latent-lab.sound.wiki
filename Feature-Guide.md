# Feature guide

### Speech workflows
Use STT for rolling captions with a selected provisioned recognition backend. Add one **lll.sound TTS** source, then select its speech backend; each remembers its voice. **Test voice (on source output)** plays through the normal OBS mix, not privately. Kokoro/Piper and other documented local workers differ from TikTok/Edge online synthesis, which sends text externally. Check the execution route explicitly.

### Separate stems
The expanded HTDemucs buffered stem path shares a four-stem stereo mix and independent stem output sources with a fixed 12-second delay. The optional RoFormer two-stem path has a fixed 2.1-second delay. Choose the correct profile and plan A/V synchronization; these are not zero-delay effects.

### Explore optional local synthesis and conversion
RVC, DDSP, neural codec and Stable Audio 3 features require explicit opt-in builds and compatible runtimes/models. Check each feature guide for source routing, fixed delay, resource and model requirements before using it. Voice/reference material must be authorized.

## Detailed references

- [README](https://github.com/myrqyry/live-latent-lab.sound/blob/aed0711f9ae6ee9d9344c1ee3728d25150f9b382/README.md)
- [expanded build](https://github.com/myrqyry/live-latent-lab.sound/blob/aed0711f9ae6ee9d9344c1ee3728d25150f9b382/docs/expanded-build.md)
- [stem api](https://github.com/myrqyry/live-latent-lab.sound/blob/aed0711f9ae6ee9d9344c1ee3728d25150f9b382/docs/stem-api.md)
- [stem api v2](https://github.com/myrqyry/live-latent-lab.sound/blob/aed0711f9ae6ee9d9344c1ee3728d25150f9b382/docs/stem-api-v2.md)
- [stt runtime packaging](https://github.com/myrqyry/live-latent-lab.sound/blob/aed0711f9ae6ee9d9344c1ee3728d25150f9b382/docs/stt-runtime-packaging.md)
- [reader runtime packaging](https://github.com/myrqyry/live-latent-lab.sound/blob/aed0711f9ae6ee9d9344c1ee3728d25150f9b382/docs/reader-runtime-packaging.md)
- [audio diffusion](https://github.com/myrqyry/live-latent-lab.sound/blob/aed0711f9ae6ee9d9344c1ee3728d25150f9b382/docs/audio-diffusion.md)
- [RELEASE STATUS](https://github.com/myrqyry/live-latent-lab.sound/blob/aed0711f9ae6ee9d9344c1ee3728d25150f9b382/RELEASE_STATUS.md)

---

Documented against [public source aed0711](https://github.com/myrqyry/live-latent-lab.sound/tree/aed0711f9ae6ee9d9344c1ee3728d25150f9b382) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/live-latent-lab.sound/blob/main/README.md).
