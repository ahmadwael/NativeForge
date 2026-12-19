# NativeForge

**Advanced Android Framework Modification & Patching Toolkit**

NativeForge is a toolkit for modifying and patching Android framework components. It is under active development; its patch coverage, supported Android versions, device targets, and usage documentation are still being organized and verified.

## Project scope

The current development work includes:

- Native spoofing and Play Integrity-related framework modifications.
- `FLAG_SECURE`-related framework modifications.
- Additional Android framework patches as they are developed and documented.

The exact patch list, compatibility matrix, prerequisites, and execution instructions will be documented after the corresponding code and patch workflows have been reviewed.

## Project status

NativeForge is currently in development. Do not assume that every feature is complete or compatible with every Android version, ROM, or device.

## Attribution

NativeForge is a derivative project based on work from **Jefino9488**.

- Original project: [FrameworkForgePatcher](https://github.com/FrameworksForge/FrameworkForgePatcher)
- Original author repository (as specified by the upstream license): [Jefino9488/FrameworkForgePatcher](https://github.com/Jefino9488/FrameworkForgePatcher)

The original copyright notice and license are retained. See [LICENSE](LICENSE) and [NOTICE](NOTICE.md).

NativeForge contains further modifications and development by **Ahmad Wael**. This attribution does not claim authorship of the original upstream components.

## License

NativeForge includes and remains subject to the original **FrameworkForgePatcher Non-Commercial Attribution License**. Read the complete [LICENSE](LICENSE) before using, modifying, or redistributing this project.

The license imposes non-commercial and attribution requirements. No commercial use or relicensing is granted by this repository.

## Documentation

The project guide and detailed patch documentation are being prepared. Until they are complete, treat the repository as a development work-in-progress.

## Credits & References

NativeForge acknowledges the projects, tools, and people below. They were consulted as development references, implementation resources, or tooling; this list does not imply that their code is included in NativeForge.

### Upstream project

- **FrameworkForgePatcher — Jefino9488** ([repository](https://github.com/FrameworksForge/FrameworkForgePatcher)) — Original project and source of the upstream work on which NativeForge is based. The original author attribution and license are preserved.

### Android integrity and spoofing references

- **Play Integrity Fix [INJECT] — chiteroman, KOWX712** — Reference for PIF profile formats, build-property spoofing, and related Play Integrity implementation concepts.
- **AlwaysStrong — Evokerr, JingMatrix, Enginex0, osm0sis, KOWX712** — Reference for Strong Integrity and keybox/attestation-related approaches.
- **TrickyStoreOSS — beakthoven** ([repository](https://github.com/beakthoven/TrickyStoreOSS)) — Open-source KeyStore attestation project consulted for attestation behavior and implementation concepts.
- **resetprop-rs (nativespoof_helper) — Enginex0** ([repository](https://github.com/Enginex0/resetprop-rs)) — Rust implementation of Android's `resetprop`, referenced for native system-property operations.

### Framework and Settings references

- **Obito (XdPreference Inject Module)** — Reference for injecting XML-based preferences into Android Settings.
- **Kaorios Toolbox — hzzmonetvn** ([repository](https://github.com/hzzmonetvn/Kaorios-Toolbox)) — Reference for Android framework hook points and patching techniques.
- **FLAG_SECURE and framework hook research** — Related upstream FrameworkForgePatcher work and the documented Android framework components provide the starting reference for capture-protection modifications.

### Supporting projects and services

- **Keybox Hub — hzzmonetvn** ([repository](https://github.com/hzzmonetvn/keyboxhub-web)) — Keybox discovery, status checking, certificate-chain inspection, and XML-related web tooling.
- **get_the_canary_miner — Vagelis1608** ([repository](https://github.com/Vagelis1608/get_the_canary_miner)) — Automation for retrieving fingerprint information from Android Canary builds.
- **Magisk / magiskpolicy — topjohnwu** ([repository](https://github.com/topjohnwu/Magisk)) — Magisk project and SELinux policy tooling used as a reference for policy inspection and modification workflows.

### Build and packaging tools

- **Apktool** — APK resource and manifest decoding/rebuilding.
- **smali / baksmali** — Dalvik bytecode assembly and disassembly.
- **zipalign** — APK alignment.
- **KernelSU, APatch, and Magisk** — Android root and module ecosystems considered for deployment and packaging compatibility.

### Development assistance

- **ChatGPT — OpenAI** — Used as an AI-assisted tool for research, technical discussion, debugging, and development support. It is not a runtime dependency of NativeForge.

