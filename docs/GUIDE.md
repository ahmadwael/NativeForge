# NativeForge Guide ( Tested on HyperOS 4/Android 17 and HyperOS 3/Android 16)

## 1. Download and Setup

1. Download `NativeForgePatcher.zip` from the Releases page.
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

**Source directory: `system_ext/priv-app/Settings`**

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
2. Choose whether to apply the **Disable Secure Flag** patch.
3. Select the installation method:
   - **Inside ROM**
   - **Root Module**
4. Choose whether to patch `Settings.apk`.

### Settings.apk Options

If you choose to patch `Settings.apk`, you may need to remove APK protection or apply a Core Patch before using the modified APK.

If you choose not to patch `Settings.apk`, you can use the included **Native Manager** application to customize NativeForge settings. Root access is required.

> Important: Follow the script's output and instructions throughout the patching process.

## 5. Output Files

After the patching process completes successfully, the generated files will be available in:

```text
out_dir/
```

### Root Module

If you selected **Root Module**, no manual file replacement inside the ROM is required.

### Inside ROM

If you selected **Inside ROM**, copy and replace the generated files in their corresponding locations:

**Destination: `system/framework`**

- `framework.jar`
- `services.jar`

**Destination: `system_ext/priv-app/Settings`**

- `Settings.apk`

**Destination: `system_ext/etc/selinux`**

- `system_ext_sepolicy.cil`

**Destination: `odm/etc/selinux`**

- `precompiled_sepolicy`

**Destination: `system_ext/etc/init`**

- `init.nativespoof.ext.rc`

**Destination: `system_ext/xbin`**

- `nativespoof_helper`

**Destination: `system/lib64`**

- `libnativespoof.so`

Replace the corresponding files in your unpacked ROM with the generated files from `out_dir`.

### ART/ODEX Cleanup

After replacing the modified JAR files, delete the corresponding ART/ODEX cache files listed below if they exist.

Check the following directories:

- `system/framework`
- `system/framework/arm`
- `system/framework/arm64`
- `system/framework/oat`
- `system_ext/framework`
- `system_ext/framework/oat`

The following filenames must be deleted wherever they are found within these directories:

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

**MIUI Services**

```text
miui-services.jar.fsv_meta
miui-services.jar.prof
miui-services.jar.prof.fsv_meta
miui-services.odex
miui-services.vdex
miui-services.oat
miui-services.art
miui-services.odex.fsv_meta
miui-services.vdex.fsv_meta
miui-services.oat.fsv_meta
miui-services.art.fsv_meta
```

> **Important:** Delete only the listed cache and metadata files if they exist. Do not delete the original JAR files.

## 6. Automatic Environment Setup

NativeForge automatically checks for and installs the required tools through `setup_environment.sh` when they are missing.

### Required Tools

- Java
- `smali.jar`
- `baksmali.jar`
- `apkeditor.jar`

You do not need to install these tools manually if the automatic environment setup completes successfully.
