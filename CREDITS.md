# Credits & References

NativeForgeRom acknowledges the projects, tools, and people listed below. These references were consulted for research, implementation concepts, or supporting tooling. A credit does not, by itself, mean that source files from a project are included in NativeForgeRom.

## Original project

- **FrameworkForgePatcher — Jefino9488** ([repository](https://github.com/FrameworksForge/FrameworkForgePatcher)) — Original upstream project on which NativeForgeRom is based. The upstream license requires attribution to [Jefino9488](https://github.com/Jefino9488/FrameworkForgePatcher).

## Android integrity and framework references

- **Play Integrity Fix [INJECT] — chiteroman, KOWX712** — PIF profile formats, build-property spoofing, and related implementation concepts.
- **AlwaysStrong — Evokerr, JingMatrix, Enginex0, osm0sis, KOWX712** — Strong Integrity and keybox/attestation-related approaches.
- **TrickyStoreOSS — beakthoven** ([repository](https://github.com/beakthoven/TrickyStoreOSS)) — Studied for KeyStore attestation behavior and execution approaches. NativeForgeRom has its own implementation adapted to its architecture.
- **resetprop-rs — Enginex0** ([repository](https://github.com/Enginex0/resetprop-rs)) — External tooling reference for Android system-property operations.
- **Obito (XdPreference Inject Module)** — XML-based preference injection into Android Settings.
- **Kaorios Toolbox — hzzmonetvn** ([repository](https://github.com/hzzmonetvn/Kaorios-Toolbox)) — Android framework hook points and patching techniques.
- **FLAG_SECURE and framework hook research** — Related upstream work and Android framework component research.

## External tools and information sources

- **Keybox Hub — hzzmonetvn** ([repository](https://github.com/hzzmonetvn/keyboxhub-web)) — Keybox-related information.
- **get_the_canary_miner — Vagelis1608** ([repository](https://github.com/Vagelis1608/get_the_canary_miner)) — Information retrieval from Android Canary builds.
- **Magisk / magiskpolicy — topjohnwu** ([repository](https://github.com/topjohnwu/Magisk)) — SELinux policy inspection and modification tooling.

## Tools developed by Ahmad Wael

These tools were developed independently by Ahmad Wael before NativeForgeRom and are used as supporting utilities. They are not exclusive to this project.

- **WSMALI (WaelOS Smali Tool)** — Smali editing with method/file targeting, ordered patch pipelines, relative block matching, placeholder capture and reuse, register adjustment, and method-body replacement.
- **WDexSearcher** — Searches APK, JAR, DEX, and decoded DEX directories for classes, methods, opcodes, strings, and related references; can extract matching classes.
- **WDexUpdater** — Adds or replaces classes inside DEX files.
- **WArscTool** — Direct modification of APK `resources.arsc`, including resource updates and entry addition or deletion.

## Build and packaging tools

- **Apktool** ([iBotPeaches/Apktool](https://github.com/iBotPeaches/Apktool)) — APK resource and manifest decoding/rebuilding.
- **smali / baksmali / dexlib2** ([baksmali/smali](https://github.com/baksmali/smali)) — Dalvik bytecode assembly, disassembly, and DEX library support.
- **APKEditor** ([REAndroid/APKEditor](https://github.com/REAndroid/APKEditor)) — APK editing and processing.
- **zipalign** — APK alignment.
- **KernelSU, APatch, and Magisk** — Android root and module ecosystems considered for deployment and packaging compatibility.

## Development assistance

- **ChatGPT — OpenAI** — AI-assisted research, technical discussion, debugging, and development support. It is not a runtime dependency of NativeForgeRom.
