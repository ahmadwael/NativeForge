# PATCH GUIDE

## 1. Download NativeForge

Download `NativeForgePatcher.zip` from [Releases](https://github.com/ahmadwael/NativeForge/releases).

## 2. Extract the archive using Termux

After the download is complete, open Termux and run:

```bash
unzip -oq /storage/emulated/0/Download/NativeForgePatcher.zip -d NativeForgePatcher && chmod -R +x NativeForgePatcher
cd NativeForgePatcher
```

## 3. Copy the required files

Go to the Termux folder and copy the needed files inside the `input_dir` folder.

**The needed files are listed below this section.**

## 4. Run NativeForge

After copying all needed files, write in Termux:

```bash
./patch.sh
```

## 5. Follow the script outputs

**Important:** Follow the script outputs.

The script will ask you to:

1. Select Android Version.
2. Choose whether you want to add the `Disable Secure Flag` patch.
3. Select the used method:
   - **Inside ROM**
   - **Root module**
4. Choose whether to patch `settings.apk` or not.

   **Important note:** If you patch `settings.apk`, you need to use apk protection remove or core patch.

   If not patching `settings.apk`, there's Native Mangaer app within the files you can use if you have root to customize NativeForge settings.

## 6. Find the patched files

After the patch is done, all files will be in the `out_dir` folder.

## Automatic tool installation

The script will automatically install needed tools if not installed, then patch files.

**Needed tools:**

- Java
- `smali.jar`
- `baksmali.jar`
- `apkeditor.jar`

---

# NEEDED FILES

Copy the files listed below to the `input_dir` folder.

## 1. For Root module use

You only need the following files.

**From:** `system/framework`

1. `framework.jar`
2. `services.jar`

## 2. For Inside ROM use

**From:** `system/framework`

1. `framework.jar`
2. `services.jar`

**From:** `/system_ext/priv-app/Settings`

1. `settings.apk`

**From:** `system_ext/etc/selinux`

1. `system_ext_sepolicy.cil`

**From:** `odm/etc/selinux`

1. `precompiled_sepolicy`

**From:** `path/to/yourUnpackedRomFolder/config`

Replace `path/to/yourUnpackedRomFolder/config` with the real config folder path.

1. `system_ext_file_contexts`
2. `system_ext_fs_config`

---

# AFTER PATCHING

## Copy and replace files from `out_dir`

For Root module use, you don't need to copy anything.

Only if you chose **Inside ROM**, copy and replace the files listed below.

**To:** `system/framework`

1. `framework.jar`
2. `services.jar`

**To:** `system_ext/etc/selinux`

1. `system_ext_sepolicy.cil`

**To:** `odm/etc/selinux`

1. `precompiled_sepolicy`

**To:** `system_ext/etc/init`

1. `init.nativespoof.ext.rc`

**To:** `system_ext/xbin`

1. `nativespoof_helper`

**To:** `system/lib64`

1. `libnativespoof.so`
