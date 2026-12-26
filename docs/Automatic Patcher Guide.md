# Automatic Patcher Guide

**Tested on HyperOS 4 / Android 17, HyperOS 3 / Android 16, and HyperOS 2 / Android 15**

## 1. Download and Setup

1. Download `NativeForgePatcher.zip` from the [Releases page](https://github.com/ahmadwael/NativeForge/releases).
2. Open Termux and run the following commands:

```bash
termux-setup-storage
```

```bash
unzip -oq /storage/emulated/0/Download/NativeForgePatcher.zip -d NativeForgePatcher && chmod -R +x NativeForgePatcher
```

```bash
cd NativeForgePatcher
```

> Make sure the ZIP file is located in your Android Download folder.

## 2. Prepare Input Files

Copy the required files into the `input_dir` folder.

The required files depend on the installation method you intend to use. See the Required Input Files section below.

## 3. Required Input Files

**` USING THE INSIDE ROM METHOD IS ALWAYS RECOMMENDED FOR BETTER RESULTS. ROOT MODE WORKS TOO, OF COURSE, BUT THE INSIDE ROM METHOD OFFERS BETTER COMPATIBILITY AND IS LESS LIKELY TO BE DETECTED. `**

### A. Root Module

For the **Root Module** method, only these files are required:

**Source directory: `system/framework`**

- `framework.jar`
- `services.jar`

### B. Inside ROM

For the **Inside ROM** method, the following files are required:

**Source directory: `system/framework`**

- `framework.jar`
- `services.jar`

**Source directory: `system_ext/priv-app/Settings`** — *Required only if you choose to patch `Settings.apk`.*

- `Settings.apk`

**Source directory: `system_ext/etc/selinux`**

- `system_ext_sepolicy.cil`

**Source directory: `odm/etc/selinux`**

- `precompiled_sepolicy`

**Source directory: `config: path/to/yourUnpackedRomFolder/config`**

Replace `path/to/yourUnpackedRomFolder/config` with the actual config directory of your unpacked ROM.

- `system_ext_file_contexts`
- `system_ext_fs_config`

Copy all required files into `input_dir`.

## 4. Run NativeForge

After copying the required files, execute:

```bash
./patch.sh
```

Follow the script prompts carefully.

The script will ask you to:

1. Select the Android version.
2. Choose whether to apply the **Disable Secure Flag (Remove screenshots restriction)** patch.
3. Select the installation method:
   - **Inside ROM**
   - **Root Module**
4. Choose whether to patch `Settings.apk`.

### Settings.apk Options

> **Warning:** Using patched `Settings.apk` requires to use Apk protection remove or Disable Signature Verification (core patch) You can use DNA Mod By WaelOS to use one of them or use Root Module from [Amogus Discussion](https://t.me/bootloop_discussion)

    Apk Protection Remove:
    ✓ Minimal changes, safer and more stable
    ✓ Allows using modified apps when placed in Rom
    ✗ Cannot install modified apps directly
    ✗ Does NOT disable APK signature verification completely
    
    Disable Signature Verification (Core Patch):
    ✓ Allows directly installing modified APKs
    ✓ Fully disables APK signature verification
    ✓ Equivalent to Core Patch from LSPosed
    ✓ Useful for getting MIUI Launcher running on POCO devices and for installing modified apps directly

If you choose not to patch `Settings.apk`, you can use the included **`Native-Manager.apk`** application to customize NativeForge settings. Root access is required.

> Important: Follow the script's output and instructions throughout the patching process.

## 5. Output Files

After the patching process completes successfully, the generated files will be available in:

```text
out_dir/
```

### A. Root Module

If you selected **Root Module**, no manual file replacement inside the ROM is required.

### B. Inside ROM

If you selected **Inside ROM**, copy and replace the generated files in their corresponding locations:

**Destination: `system/framework`**

- `framework.jar`
- `services.jar`
- Permissions: `0644` (`rw-r--r--`)
- Owner/Group: `0:0` (`root:root`)

**Destination: `system_ext/priv-app/Settings`** — *Required only if you chose to patch `Settings.apk`.*

- `Settings.apk`
- Permissions: `0644` (`rw-r--r--`)
- Owner/Group: `0:0` (`root:root`)
- Delete `system_ext/priv-app/Settings/oat`

**Destination: `system_ext/etc/selinux`**

- `system_ext_sepolicy.cil`
- Permissions: `0644` (`rw-r--r--`)
- Owner/Group: `0:0` (`root:root`)

**Destination: `odm/etc/selinux`**

- `precompiled_sepolicy`
- Permissions: `0644` (`rw-r--r--`)
- Owner/Group: `0:0` (`root:root`)

**Destination: `system_ext/etc/init`**

- `init.nativeforge.ext.rc`
- Permissions: `0644` (`rw-r--r--`)
- Owner/Group: `0:0` (`root:root`)

**Destination: `system_ext/xbin`**

- `nativeforgehelper`
- Permissions: `0755` (`rwxr-xr-x`)
- Owner/Group: `0:0` (`root:root`)

**Destination: `system/lib64`**

- `libnativeforge.so`
- Permissions: `0644` (`rw-r--r--`)
- Owner/Group: `0:0` (`root:root`)

**Destination: `config: path/to/yourUnpackedRomFolder/config`**

Replace `path/to/yourUnpackedRomFolder/config` with the actual config directory of your unpacked ROM.

- `system_ext_file_contexts`
- `system_ext_fs_config`

Replace the corresponding files in your unpacked ROM with the generated files from `out_dir`.

### ART/ODEX Cleanup

After replacing the modified JAR files, delete the corresponding ART/ODEX cache and metadata files listed below if they exist.

Check the following directories and their subdirectories:

- `system/framework`
- `system/framework/arm`
- `system/framework/arm64`
- `system/framework/oat`
- `system_ext/framework`
- `system_ext/framework/oat`

**Framework**

```text
framework.jar.fsv_meta
framework.jar.prof
framework.jar.prof.fsv_meta
boot-framework.odex
boot-framework.vdex
boot-framework.oat
boot-framework.art
boot-framework.odex.fsv_meta
boot-framework.vdex.fsv_meta
boot-framework.oat.fsv_meta
boot-framework.art.fsv_meta
```

**Services**

```text
services.jar.fsv_meta
services.jar.prof
services.jar.prof.fsv_meta
services.odex
services.vdex
services.oat
services.art
services.odex.fsv_meta
services.vdex.fsv_meta
services.oat.fsv_meta
services.art.fsv_meta
```

> **Important:** Delete only the listed cache and metadata files if they exist. Do not delete the original JAR files.

## 6. Automatic Environment Setup

NativeForge automatically checks for and installs the required tools through `setup_environment.sh` when they are missing.

### Required Tools

- `Java`
- `smali.jar`
- `baksmali.jar`
- `apkeditor.jar`

You do not need to install these tools manually if the automatic environment setup completes successfully.
