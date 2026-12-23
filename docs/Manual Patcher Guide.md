# Manual Patcher Guide

**Tested on HyperOS 4 / Android 17 and HyperOS 3 / Android 16**

This guide describes the manual framework-patching steps represented by the current NativeForge patch script. It is intended for users who want to apply the framework and services hooks themselves instead of running the automatic patcher.


## 1. Requirements and Preparation

Before starting:

- Extract the ROM you intend to modify.
- Make backup copies of every original file before changing it.
- Decompile or extract the Smali classes from `framework.jar` and `services.jar`.
- Have a Smali assembler and DEX/JAR editing tool available.
- Obtain the matching NativeForge DEX and native files from the same project release.

The hook calls in this guide target:

```smali
Landroid/security/NativeForge/NativeForgeHook;
```

Make sure the injected NativeForge DEX contains this exact class and the methods referenced below. Class names and package paths are case-sensitive.

## 2. Register Selection

Some hooks must reuse registers that already exist in the target Smali method. Register names can differ between ROM or Android versions, so do not copy register numbers from an example without checking your own method.

Find the value required by the hook in the nearby original instructions, then use the register that currently holds that value. For example, if the original instruction stores its result in `v5`:

```smali
move-result v5
```

and the hook must replace that result, write the replacement into `v5` as well. The hook's temporary result must use a different available register.

The two hooks below show how to identify the required registers in the original instructions. Other hooks in this guide use fixed method parameters or local registers and do not require this register-tracing explanation.


## 3. Patch framework.jar

Apply the following changes to the indicated classes and methods.

### 3.1 Import the NativeForge DEX

Before making any framework Smali changes, import the NativeForge DEX file named `classesNative.dex` into `framework.jar`.

Importing the DEX first ensures that the NativeForge hook class is included in the framework JAR while you apply the Smali calls that reference it.

### 3.2 Initialize NativeForge

**Class:** `Landroid/app/ActivityThread;`

**Method:**
`handleBindApplication(Landroid/app/ActivityThread$AppBindData;)V`

Find the instruction that assigns the bound application data to `mBoundApplication`, for example:

```smali
iput-object v9, v1, Landroid/app/ActivityThread;->mBoundApplication:Landroid/app/ActivityThread$AppBindData;
```

Insert the initialization call immediately after it:

```smali
invoke-static {v9}, Landroid/security/NativeForge/NativeForgeHook;->init(Ljava/lang/Object;)V
```

Use the actual source register from the `iput-object` instruction in your framework version. In the example above, that register is `v9`.

### 3.3 Intercept System Feature Checks

**Class:** `Landroid/app/ApplicationPackageManager;`

**Method:**
`hasSystemFeature(Ljava/lang/String;I)Z`

Insert this block at the beginning of the method, after its `.locals` or `.registers` declaration and parameter annotations:

```smali
invoke-static {p1, p2}, Landroid/security/NativeForge/NativeForgeHook;->hasSystemFeature(Ljava/lang/String;I)Ljava/lang/Boolean;

move-result-object v0

if-eqz v0, :cond_nativeforge_skip

invoke-virtual {v0}, Ljava/lang/Boolean;->booleanValue()Z

move-result v0

return v0

:cond_nativeforge_skip
```

Ensure that `v0` is a valid local register. If necessary, increase the method's local-register count without changing the parameter references.

### 3.4 Intercept System Properties

**Class:** `Landroid/os/SystemProperties;`

Insert each block at the beginning of its corresponding method, after the method's register declaration and any parameter or method annotations.

**Method:** `get(Ljava/lang/String;)Ljava/lang/String;`

```smali
invoke-static {p0}, Landroid/security/NativeForge/NativeForgeHook;->onGetProperty(Ljava/lang/String;)Ljava/lang/String;

move-result-object v0

if-eqz v0, :cond_nativeforge_skip

return-object v0

:cond_nativeforge_skip
```

**Method:** `get(Ljava/lang/String;Ljava/lang/String;)Ljava/lang/String;`

```smali
invoke-static {p0, p1}, Landroid/security/NativeForge/NativeForgeHook;->onGetProperty(Ljava/lang/String;Ljava/lang/String;)Ljava/lang/String;

move-result-object v0

if-eqz v0, :cond_nativeforge_skip

return-object v0

:cond_nativeforge_skip
```

**Method:** `getBoolean(Ljava/lang/String;Z)Z`

```smali
invoke-static {p0, p1}, Landroid/security/NativeForge/NativeForgeHook;->onGetBooleanProperty(Ljava/lang/String;Z)Ljava/lang/Boolean;

move-result-object v0

if-eqz v0, :cond_nativeforge_skip

invoke-virtual {v0}, Ljava/lang/Boolean;->booleanValue()Z

move-result v0

return v0

:cond_nativeforge_skip
```

**Method:** `getInt(Ljava/lang/String;I)I`

```smali
invoke-static {p0, p1}, Landroid/security/NativeForge/NativeForgeHook;->onGetIntProperty(Ljava/lang/String;I)Ljava/lang/Integer;

move-result-object v0

if-eqz v0, :cond_nativeforge_skip

invoke-virtual {v0}, Ljava/lang/Integer;->intValue()I

move-result v0

return v0

:cond_nativeforge_skip
```

Use a label that is unique within each method. Ensure `v0` is a valid local register in each method.

### 3.5 Intercept Key-Pair Generation

**Class:** `Landroid/security/keystore2/AndroidKeyStoreKeyPairGeneratorSpi;`

**Method:**
`generateKeyPair()Ljava/security/KeyPair;`

Insert the following block at the beginning of the method, after its register declaration:

```smali
invoke-static {p0}, Landroid/security/NativeForge/NativeForgeHook;->createSoftwareKeyPair(Ljava/lang/Object;)Ljava/security/KeyPair;

move-result-object v1

if-eqz v1, :cond_nativeforge_skip

return-object v1

:cond_nativeforge_skip
```

The example uses `v1`, matching the current patch script. Confirm that this local register is available in the target method; adjust the local-register count if required.

### 3.6 Modify the Certificate Chain

**Class:** `Landroid/security/keystore2/AndroidKeyStoreSpi;`

**Method:**
`engineGetCertificateChain(Ljava/lang/String;)[Ljava/security/cert/Certificate;`

Find the method's final certificate-array assignment and return sequence. In the current layout it resembles:

```smali
const/4 v4, 0x0

aput-object v2, v3, v4

return-object v3
```

Insert the hook between `aput-object` and `return-object`:

```smali
invoke-static {p0, p1, v3}, Landroid/security/NativeForge/NativeForgeHook;->buildCertificateChainWhenRequired(Ljava/lang/Object;Ljava/lang/String;[Ljava/security/cert/Certificate;)[Ljava/security/cert/Certificate;

move-result-object v3
```

Keep the existing return instruction after the inserted block.

### 3.7 Make Build Fields Mutable (Android 17+)

The current patch script performs these field changes only when the selected Android version is **17+**.

**Class:** `Landroid/os/Build;`

For each field below, remove the `final` modifier and use the mutable declaration shown. Preserve the existing visibility annotations and other modifiers.

| Field | Mutable declaration |
|---|---|
| `BRAND` | `.field public static whitelist BRAND:Ljava/lang/String; = null` |
| `DEVICE` | `.field public static whitelist DEVICE:Ljava/lang/String; = null` |
| `FINGERPRINT` | `.field public static whitelist FINGERPRINT:Ljava/lang/String; = null` |
| `HARDWARE` | `.field public static whitelist HARDWARE:Ljava/lang/String; = null` |
| `ID` | `.field public static whitelist ID:Ljava/lang/String; = null` |
| `MANUFACTURER` | `.field public static whitelist MANUFACTURER:Ljava/lang/String; = null` |
| `MODEL` | `.field public static whitelist MODEL:Ljava/lang/String; = null` |
| `PRODUCT` | `.field public static whitelist PRODUCT:Ljava/lang/String; = null` |
| `TAGS` | `.field public static whitelist TAGS:Ljava/lang/String; = null` |
| `TYPE` | `.field public static whitelist TYPE:Ljava/lang/String; = null` |
| `USER` | `.field public static whitelist USER:Ljava/lang/String; = null` |
| `TIME` | `.field public static whitelist TIME:J = 0x0L` |

The following attestation fields in the same class must also be mutable:

- `BRAND_FOR_ATTESTATION`
- `DEVICE_FOR_ATTESTATION`
- `MANUFACTURER_FOR_ATTESTATION`
- `MODEL_FOR_ATTESTATION`
- `PRODUCT_FOR_ATTESTATION`

For each one, remove `final` while preserving its `blacklist` annotation and `Ljava/lang/String;` type. Use the corresponding declaration format:

```smali
.field public static blacklist FIELD_NAME:Ljava/lang/String; = null
```

Replace `FIELD_NAME` with the exact field name.

**Class:** `Landroid/os/Build$VERSION;`

For Android 17+, remove `final` from these fields:

- `DEVICE_INITIAL_SDK_INT:I` — preserve its existing `blacklist` annotation.
- `INCREMENTAL:Ljava/lang/String;` — preserve its existing `whitelist` annotation.
- `RELEASE:Ljava/lang/String;` — preserve its existing `whitelist` annotation.
- `RELEASE_OR_CODENAME:Ljava/lang/String;` — preserve its existing `whitelist` annotation.
- `RELEASE_OR_PREVIEW_DISPLAY:Ljava/lang/String;` — preserve its existing `whitelist` annotation.
- `SECURITY_PATCH:Ljava/lang/String;` — preserve its existing `whitelist` annotation.

Do not add fields that do not already exist in the target Android build. Verify the original declarations before editing them.

## 4. Patch services.jar

### 4.1 Add App-Hiding Hook

**Class:** `Lcom/android/server/pm/ComputerEngine;`

**Method:**
`shouldFilterApplication(Lcom/android/server/pm/pkg/PackageStateInternal;ILandroid/content/ComponentName;IIZZ)Z`

Find the existing caller check. It has this general structure:

```smali
invoke-virtual {p0, v3, v2}, Lcom/android/server/pm/ComputerEngine;->isCallerSameApp(Ljava/lang/String;I)Z

move-result v3

if-eqz v3, :cond_xxx

return v1

:cond_xxx
```

The condition label may have a different name in your build. Insert the following block immediately after the target label:

```smali
invoke-interface {p1}, Lcom/android/server/pm/pkg/PackageStateInternal;->getPackageName()Ljava/lang/String;

move-result-object v3

invoke-static {v2, v3, p5}, Landroid/security/NativeForge/NativeForgeHook;->shouldHideApp(ILjava/lang/String;I)Z

move-result v4

if-eqz v4, :cond_nativeforge_skip

const/4 v4, 0x1

return v4

:cond_nativeforge_skip
```

#### How to select the registers

The first argument of `shouldHideApp(ILjava/lang/String;I)Z` must be the caller UID. In the original `isCallerSameApp` call, the UID is the integer argument passed after the package-name string.

For example:

```smali
invoke-virtual {p0, v3, v2}, Lcom/android/server/pm/ComputerEngine;->isCallerSameApp(Ljava/lang/String;I)Z
move-result v3
if-eqz v3, :cond_xxx
return v1
:cond_xxx
```

Here, `v2` is the caller UID because it is the integer argument to `isCallerSameApp`. Therefore, the first argument of the NativeForge hook must use `v2`:

```smali
invoke-static {v2, v3, p5}, Landroid/security/NativeForge/NativeForgeHook;->shouldHideApp(ILjava/lang/String;I)Z
```

The other two arguments are prepared by the inserted code: `p1` is used to obtain the target package name, which is stored in `v3`, and `p5`.

If your ROM uses different register names in the `isCallerSameApp` call, identify the register carrying the integer caller UID and use that register as the hook's first argument. Do not assume it will always be `v2`.



Check the target method's register layout before inserting the block. If the required local registers are not available, increase the local-register count and ensure that no live values are overwritten. Keep the existing method flow after the skip label.

### 4.2 Optional: Disable Secure Flag Hooks

Apply this subsection only if you want the **Disable Secure Flag (Remove screenshots restriction)** feature.

**Class:** `Lcom/android/server/devicepolicy/DevicePolicyCacheImpl;`

**Method:** `isScreenCaptureAllowed(I)Z`

Insert at the beginning of the method: increase `.registers` by 1

```smali
invoke-static {}, Landroid/security/NativeForge/NativeForgeHook;->isDisableSecureWindowEnabled()Z

move-result v0

if-eqz v0, :cond_nativeforge_skip

const/4 v0, 0x1

return v0

:cond_nativeforge_skip
```

**Class:** `Lcom/android/server/wm/WindowManagerService;`

**Method:** the `captureDisplay` method containing the call to:

```smali
invoke-interface {...}, Lcom/android/server/wm/WindowManagerServiceStub;->notAllowCaptureDisplay(Lcom/android/server/wm/RootWindowContainer;I)Z

move-result ...
```

Immediately after that `move-result` instruction, insert the following logic. Replace the register placeholders with the correct registers for your method:

```smali
invoke-static {}, Landroid/security/NativeForge/NativeForgeHook;->isDisableSecureWindowEnabled()Z

move-result vX

if-eqz vX, :cond_nativeforge_skip

const/4 vY, 0x0

:cond_nativeforge_skip
```

#### How to select the registers

The hook must replace the boolean result produced by `notAllowCaptureDisplay`. Therefore, the register used by the original `move-result` must also be used by `const/4 ... 0x0` in the inserted hook. The other register used by the hook's `move-result` stores the feature-enabled check and must be a suitable temporary register.

Example 1 — original method:

```smali
invoke-interface {v5, v6, p1}, Lcom/android/server/wm/WindowManagerServiceStub;->notAllowCaptureDisplay(Lcom/android/server/wm/RootWindowContainer;I)Z
move-result v5
```

The original result is in `v5`, so the inserted hook uses `v5` for the override and `v6` for the feature check:

```smali
invoke-static {}, Landroid/security/NativeForge/NativeForgeHook;->isDisableSecureWindowEnabled()Z
move-result v6
if-eqz v6, :cond_nativeforge_skip
const/4 v5, 0x0
:cond_nativeforge_skip
```

Example 2 — if the same call uses different registers:

```smali
invoke-interface {v3, v2, p1}, Lcom/android/server/wm/WindowManagerServiceStub;->notAllowCaptureDisplay(Lcom/android/server/wm/RootWindowContainer;I)Z
move-result v3
```

The original result is now in `v3`, and the second register in the invoke list is `v2`. The hook must therefore use `v2` for its feature check and `v3` for the override:

```smali
invoke-static {}, Landroid/security/NativeForge/NativeForgeHook;->isDisableSecureWindowEnabled()Z
move-result v2
if-eqz v2, :cond_nativeforge_skip
const/4 v3, 0x0
:cond_nativeforge_skip
```

Use the registers from your own `captureDisplay` method. In particular, do not assume that the original result register is always `v5`. Also verify that the temporary register used for the feature check can safely be overwritten at this point in the method.

**Class:** `Lcom/android/server/wm/WindowState;`

**Method:** `isSecureLocked()Z`

Insert at the beginning of the method: increase `.registers` by 1

```smali
invoke-static {}, Landroid/security/NativeForge/NativeForgeHook;->isDisableSecureWindowEnabled()Z

move-result v0

if-eqz v0, :cond_nativeforge_skip

const/4 v0, 0x0

return v0

:cond_nativeforge_skip
```

**Method:** `setSecureLocked`

Insert at the beginning of the method: increase `.registers` by 1

```smali
invoke-static {}, Landroid/security/NativeForge/NativeForgeHook;->isDisableSecureWindowEnabled()Z

move-result v0

if-eqz v0, :cond_nativeforge_skip

return-void

:cond_nativeforge_skip
```

For all four methods, ensure the referenced local registers exist, and use a unique label within each method.

## 5. Add NativeForge Runtime Files

Copy the matching files from the same NativeForge release into the ROM:

| File | Destination | Permissions | Owner:Group |
|---|---|---:|---|
| `libnativeforge.so` | `system/lib64` | `0644` | `0:0` |
| `nativeforgehelper` | `system_ext/xbin` | `0755` | `0:0` |
| `init.nativeforge.ext.rc` | `system_ext/etc/init` | `0644` | `0:0` |

Use the exact file names shown above. These are the names used by the current patch script.

## 6. SELinux and File Metadata

The automatic patcher performs the helper's SELinux integration in two parts: it updates the compiled policy when the corresponding input is available, and it updates the system_ext policy and file-metadata files.

### 6.1 Update the Compiled SELinux Policy

When `SEPOLICY_FILE_DIR` is set, the script loads that policy with `MAGISKPOLICY` and checks the printed rules for an `init` rule targeting `system_perf_init_exec` that includes both `execute` and `execute_no_trans`.

If such a rule is not found, the script injects:

```text
allow init system_perf_init_exec file { ioctl read getattr lock map execute open watch watch_reads execute_no_trans }
```

The resulting policy is saved to:

```text
$PRECOMPILED_SEPOLICY_OUT/precompiled_sepolicy
```

The script then reloads the output policy and verifies that the matching rule contains both execution permissions. If `SEPOLICY_FILE_DIR` is not set, this compiled-policy step is skipped.

### 6.2 Update the system_ext Policy and Metadata

When the input file referenced by `SYSTEM_EXT_SEPOLICY` exists, the script copies the three input files to their corresponding output directories:

- `SYSTEM_EXT_SEPOLICY` — system_ext SELinux policy source.
- `SYSTEM_EXT_CONFIG_FILE_CONTEXTS` — system_ext file contexts.
- `SYSTEM_EXT_FS_CONFIG` — system_ext filesystem metadata.

It then checks for this exact policy rule:

```text
(allow init system_perf_init_exec (file (ioctl read getattr lock map execute open watch watch_reads execute_no_trans)))
```

If the exact rule is not present, the script replaces the matching existing `allow init system_perf_init_exec (file (...))` line with the rule above. It then adds the helper's file context and filesystem metadata entries:

```text
/system_ext/xbin/nativeforgehelper u:object_r:system_perf_init_exec:s0
system_ext/xbin/nativeforgehelper 0 0 0755
```

The helper filename in these entries is taken from the actual `NATIVE_HELPER` input file.

**Important checks:**

- The source policy must already contain a matching `allow init system_perf_init_exec (file (...))` line for the script's `sed` replacement to work. If it does not, the replacement will not insert a new rule and the subsequent verification will fail.
- If the exact policy rule is already present, the script skips the entire update branch, including the file-context and fs-config additions. Check that both metadata entries already exist in the output files in this case.
- Confirm that the output file-context and fs-config files contain one correct entry for the helper. Avoid duplicate entries when applying the changes manually or rerunning a modified workflow.
- If the `SYSTEM_EXT_SEPOLICY` input does not exist, this system_ext policy and metadata step is skipped.

After applying the changes, verify the compiled policy, system_ext policy source, file context, and fs-config output that will actually be included in the ROM. The helper must be installed at `system_ext/xbin/nativeforgehelper` with mode `0755` and owner/group `0:0`.

## 7. Settings Integration

The Settings integration adds a preference that opens NativeForge's `SpoofSettingsFragment`.

### 7.1 Target Resource

The script extracts this resource from the original Settings APK:

```text
res/xml/other_personal_settings.xml
```

It expects exactly one `PreferenceCategory` whose key is:

```text
special_feature_category
```

The preference key used for the NativeForge entry is:

```text
device_spoof_pif_settings
```

The script stops if the target category is missing or appears more than once, or if the preference key already exists.

### 7.2 Add the NativeForge Preference

Inside the target `PreferenceCategory`, the script inserts this preference:

```xml
<com.android.settingslib.miuisettings.preference.Preference
    android:key="device_spoof_pif_settings"
    android:title="NativeForge Settings"
    android:summary="Manage PIF, Play Integrity, Bootloader spoof, App spoofing, and HMA"
    android:fragment="com.android.settings.NativeForge.SpoofSettingsFragment"
    settings:showRightArrow="true"/>
```

The preference points to:

```text
com.android.settings.NativeForge.SpoofSettingsFragment
```

The Settings build being patched must therefore include the matching NativeForge Settings implementation. The script validates that the inserted preference occurs exactly once and that the expected attributes and closing `PreferenceScreen` tag are present.

### 7.3 Rebuild the Settings APK

After validating the edited XML, the script reinjects it into the Settings APK at `res/xml`, producing:

```text
$SETTINGS_APP_OUT/Settings.apk
```

It then injects the NativeForge Settings XML resource file referenced by `NATIVE_SETTINGS_FILE` into the output APK's `res/xml` directory.

The resulting APK must contain both the updated `other_personal_settings.xml` and the injected NativeForge Settings XML resource. Use the generated `Settings.apk` when replacing the ROM's Settings application.

If you do not patch `Settings.apk`, use the included `Native-Manager.apk` to configure NativeForge instead. Native Manager requires root access.

## 8. Finalize the ROM

1. Rebuild `framework.jar` and `services.jar` after all Smali and DEX changes.
2. Replace the corresponding files in the unpacked ROM.
3. Copy the NativeForge runtime files to their destinations listed above.
4. Apply the matching SELinux policy and file metadata changes.
5. If you modified `Settings.apk`, place it in `system_ext/priv-app/Settings` and remove the old `system_ext/priv-app/Settings/oat` directory if it exists.
6. Remove the relevant ART/ODEX cache and metadata files after replacing the framework JARs. Follow the **ART/ODEX Cleanup** list in the [Automatic Patcher Guide](Automatic%20Patcher%20Guide.md).
7. Rebuild and flash the ROM using your normal ROM-building process.

> **Warning:** These hooks are version- and ROM-dependent. Method bodies, register allocation, and class layouts can differ between Android builds. Verify every target method against the exact framework and services files you are patching, rebuild successfully, and keep a recoverable backup. Do not flash an unverified build.
