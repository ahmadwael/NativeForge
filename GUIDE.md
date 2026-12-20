# NativeForge Guide

This guide explains how to prepare the required files, run NativeForge, and use the generated output.

> **Project status:** NativeForge is under active development. Supported Android versions, devices, and patch combinations are still being tested. Always keep an untouched copy of your original files before patching.

## 1. Download NativeForge

1. Open the [NativeForge Releases](https://github.com/ahmadwael/NativeForge/releases) page.
2. Download the project archive provided with the release.
3. Extract the archive to a directory that Termux can access.

The examples below assume that the extracted directory is named `NativeForgePatcher`. If your downloaded archive uses a different directory name, replace that name in the commands.

## 2. Prepare Termux

Open Termux and grant storage access:

```bash
termux-setup-storage
```

Change to the directory where you extracted NativeForge. For example:

```bash
cd /sdcard/Download/NativeForgePatcher
```

Allow the patch script to run:

```bash
chmod +x patch.sh
```

Run the script from the NativeForge directory:

```bash
./patch.sh
```

Do not run the script from a different working directory unless the script's instructions explicitly tell you to do so.

## 3. Prepare the input files

Before starting, identify which patching mode you intend to use. The required input files depend on whether you are preparing a **root-module output** or modifying files for use inside a ROM.

Place the required input files in the locations requested by the script. Use files extracted from the same ROM/build whenever the patch operation requires matching framework components.

### Required inputs

| Input | Purpose |
|---|---|
| Android framework files | Provide the framework components that NativeForge patches. |
| `Settings.apk` | Required when applying patches that target Android Settings. |
| Other files requested by the selected patch | Provide the additional components needed by that patch. |

Use the exact files requested by the script. Do not substitute files from another Android version or ROM build unless compatibility has been verified.

## 4. Run NativeForge

Start NativeForge using:

```bash
./patch.sh
```

Follow the prompts displayed by the script. Depending on the current version, the prompts may ask you to:

1. Select the Android version or target configuration.
2. Choose whether to apply the **Disable Secure Flag** patch.
3. Select the patching method or output mode.
4. Provide the path to `Settings.apk` when a Settings patch is selected.

The available choices and exact prompts are determined by the version of NativeForge you downloaded. Select only options supported by your target ROM.

## 5. Understand the output

NativeForge writes the patched files to its output directory.

The output mode determines how those files should be used:

### Root-module output

Use this mode when the generated files are intended to be installed through a root/module environment.

- Review the generated module/output directory.
- Check that the expected files are present before installing.
- Install the generated output using the installation method provided by the release.
- Reboot only after confirming that the output matches your target device and ROM.

### Inside-ROM output

Use this mode when you are integrating the patched files directly into a ROM.

- Review every generated file.
- Replace only the corresponding original file in the ROM working directory.
- Preserve the original directory structure and file names.
- Rebuild or repack the ROM using your normal ROM workflow.

If you patched `Settings.apk`, use the generated patched APK from the output directory and replace the matching Settings APK in your ROM. The exact destination depends on the ROM's partition and directory layout; do not assume that every ROM stores Settings in the same location.

## 6. Automatic environment setup

NativeForge may prepare required command-line tools automatically through its environment setup script. Depending on the release, this can include:

- Java runtime
- `smali.jar`
- `baksmali.jar`
- `apkeditor.jar`

Allow the setup process to finish before running the patch operation. If setup reports a download, extraction, checksum, or permission error, resolve that error before continuing.

Do not manually replace downloaded tools with arbitrary versions. Use the versions specified by the NativeForge release so that the patching process uses a known toolchain.

## 7. Before installing or flashing

Use this checklist before applying generated files:

- [ ] Keep an untouched backup of the original ROM files.
- [ ] Confirm that the input files belong to the intended ROM/build.
- [ ] Confirm that the selected Android version and patch options are correct.
- [ ] Review the generated output and check for missing files or errors.
- [ ] Do not mix output from different NativeForge runs.
- [ ] Have a recovery method available before replacing system or framework files.

## Troubleshooting

**The script does not start**

Confirm that you are in the extracted NativeForge directory and that the script is executable:

```bash
chmod +x patch.sh
./patch.sh
```

**A required file cannot be found**

Check the path entered at the prompt and confirm that the file exists. Use the exact input files required by the selected patch.

**Environment setup fails**

Check your internet connection and available storage, then read the complete error printed by the setup script. Do not continue with an incomplete tool installation.

**The patched ROM does not boot or a system app crashes**

Restore the original file from your backup. Recheck that all inputs came from the same ROM/build and that the selected patch is supported by the target Android version. Do not repeatedly flash the same failing output without identifying the cause.

---

For project changes, compatibility notes, and release-specific instructions, see the [NativeForge repository](https://github.com/ahmadwael/NativeForge) and its [Releases](https://github.com/ahmadwael/NativeForge/releases).
