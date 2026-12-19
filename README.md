# NativeForge

**Advanced Android Framework Modification & Patching Toolkit**

**Developer:** Ahmad Wael  
**Repository:** [ahmadwael/NativeForge](https://github.com/ahmadwael/NativeForge)

NativeForge is an independently maintained derivative project developed by **Ahmad Wael**, based on the upstream work of **Jefino9488** in FrameworkForgePatcher. NativeForge focuses on modifying and patching Android framework components. It is under active development; its patch coverage, supported Android versions, device targets, and usage documentation are still being organized and verified.

## Project scope

The current development work includes:

- Native spoofing and Play Integrity-related framework modifications.
- `FLAG_SECURE`-related framework modifications.
- Additional Android framework patches as they are developed and documented.

The exact patch list, compatibility matrix, prerequisites, and execution instructions will be documented after the corresponding code and patch workflows have been reviewed.

## Project status

NativeForge is currently in development. Do not assume that every feature is complete or compatible with every Android version, ROM, or device.

## Project authorship and attribution

- **NativeForge developer:** [Ahmad Wael](https://github.com/ahmadwael)
- **NativeForge repository:** [ahmadwael/NativeForge](https://github.com/ahmadwael/NativeForge)
- **Original upstream project:** [FrameworkForgePatcher](https://github.com/FrameworksForge/FrameworkForgePatcher)
- **Original upstream author:** [Jefino9488](https://github.com/Jefino9488)
- **Upstream repository URL specified by its license:** https://github.com/Jefino9488/FrameworkForgePatcher

NativeForge contains further development, modifications, and project integration by **Ahmad Wael**. The original FrameworkForgePatcher work remains attributed to **Jefino9488**. The original copyright notice and license are retained in [LICENSE](LICENSE); see also [NOTICE.md](NOTICE.md).

## License

NativeForge is distributed subject to the original **FrameworkForgePatcher Non-Commercial Attribution License**, which is preserved unchanged in [LICENSE](LICENSE). It requires non-commercial use, preservation of the original notice and license, documentation of modifications, and visible credit to **Jefino9488** with the upstream link specified in that license. Read the complete license before using, modifying, or redistributing NativeForge.

No commercial use or relicensing is granted by this repository.

## Reusing NativeForge

If you reuse, fork, adapt, or redistribute NativeForge, retain the original [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md), document your changes, and comply with every condition of the upstream license.

We also request that downstream projects preserve clear credit to both the NativeForge project and its upstream origin. The following attribution is recommended:

> NativeForge — developed by **Ahmad Wael**: https://github.com/ahmadwael/NativeForge  
> Based on FrameworkForgePatcher — created by **Jefino9488**: https://github.com/FrameworksForge/FrameworkForgePatcher  
> Upstream license attribution link: https://github.com/Jefino9488/FrameworkForgePatcher

The NativeForge credit above is an additional project attribution request; it does not replace, modify, or claim to add legal terms to the original upstream license.

## Documentation

The project guide and detailed patch documentation are being prepared. Until they are complete, treat the repository as a development work-in-progress.

## Credits & References

NativeForge acknowledges the projects, tools, and people below. The entries distinguish implementation research from external tools and information sources. A credit does not, by itself, indicate that source code or files from that project are included in NativeForge.

### Upstream project

- **FrameworkForgePatcher — Jefino9488** ([repository](https://github.com/FrameworksForge/FrameworkForgePatcher)) — Original project and source of the upstream work on which NativeForge is based. The original author attribution and license are preserved.

### Android integrity and spoofing references

- **Play Integrity Fix [INJECT] — chiteroman, KOWX712** — Reference for PIF profile formats, build-property spoofing, and related Play Integrity implementation concepts.
- **AlwaysStrong — Evokerr, JingMatrix, Enginex0, osm0sis, KOWX712** — Reference for Strong Integrity and keybox/attestation-related approaches.
- **TrickyStoreOSS — beakthoven** ([repository](https://github.com/beakthoven/TrickyStoreOSS)) — Studied as an implementation reference for KeyStore attestation behavior and execution approaches. NativeForge uses its own implementation, adapted to NativeForge's architecture; this credit does not describe TrickyStoreOSS files as being copied into the project.
- **resetprop-rs — Enginex0** ([repository](https://github.com/Enginex0/resetprop-rs)) — External tooling reference used during development for Android system-property operations; it is credited as a tool, not as the source of NativeForge implementation code.

### Framework and Settings references

- **Obito (XdPreference Inject Module)** — Reference for injecting XML-based preferences into Android Settings.
- **Kaorios Toolbox — hzzmonetvn** ([repository](https://github.com/hzzmonetvn/Kaorios-Toolbox)) — Reference for Android framework hook points and patching techniques.
- **FLAG_SECURE and framework hook research** — Related upstream FrameworkForgePatcher work and the documented Android framework components provide the starting reference for capture-protection modifications.

### External tools and information sources

- **Keybox Hub — hzzmonetvn** ([repository](https://github.com/hzzmonetvn/keyboxhub-web)) — External service used to obtain keybox-related information during development.
- **get_the_canary_miner — Vagelis1608** ([repository](https://github.com/Vagelis1608/get_the_canary_miner)) — External tool used to retrieve information from Android Canary builds.
- **Magisk / magiskpolicy — topjohnwu** ([repository](https://github.com/topjohnwu/Magisk)) — External tooling used for SELinux policy inspection and modification tasks.

### Tools Developed by Ahmad Wael

The following tools were independently developed by Ahmad Wael prior to NativeForge. They are used as supporting utilities in NativeForge's framework patching workflow and are not exclusive to this project.

- **WSMALI (WaelOS Smali Tool)** — Advanced Smali modification utility supporting method and file targeting, ordered patch pipelines, relative block matching, placeholder capture and reuse, register adjustment, and method-body replacement.
- **WDexSearcher** — Searches APK, JAR, DEX, and decoded DEX directories for classes, methods, opcodes, strings, and related references; can extract matching classes.
- **WDexUpdater** — Adds or replaces classes inside DEX files.
- **WArscTool** — Directly modifies APK `resources.arsc` data, including resource updates, language-resource operations, and entry addition or deletion.

### Build and packaging tools

- **Apktool** ([iBotPeaches/Apktool](https://github.com/iBotPeaches/Apktool)) — APK resource and manifest decoding/rebuilding.
- **smali / baksmali / dexlib2** ([baksmali/smali](https://github.com/baksmali/smali)) — Dalvik bytecode disassembly, assembly, and DEX library support.
- **APKEditor** ([REAndroid/APKEditor](https://github.com/REAndroid/APKEditor)) — APK editing and processing.
- **zipalign** — APK alignment.
- **KernelSU, APatch, and Magisk** — Android root and module ecosystems considered for deployment and packaging compatibility.

### Development assistance

- **ChatGPT — OpenAI** — Used as an AI-assisted tool for research, technical discussion, debugging, and development support. It is not a runtime dependency of NativeForge.

