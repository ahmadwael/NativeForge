# Manual Patcher Guide

**Tested on HyperOS 4 / Android 17, HyperOS 3 / Android 16, and HyperOS 2 / Android 15**

This guide describes the manual framework-patching steps represented by the current NativeForge patch script. It is intended for users who want to apply the framework and services hooks themselves instead of running the automatic patcher.

> **Recommendation:** It is recommended to use the **[Automatic Patcher Guide](Automatic%20Patcher%20Guide.md)** and the automatic patcher whenever possible. The automatic method is easier and handles the patching steps for you. Use this manual guide if you prefer to apply the changes yourself or need to customize the process.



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

Register names and assignments can differ between ROM or Android versions. Whenever a search pattern or insertion block contains placeholders such as `REGVP`, `REGVP#2`, or `REGVP#3`, resolve them using the registers in the matching instruction from your own target method. Never copy the example register names blindly.

### Placeholder mapping

The placeholders refer to the register positions in the original instruction shown in the search pattern:

- `REGVP` = the first register in the instruction's register list.
- `REGVP#2` = the second register.
- `REGVP#3` = the third register.
- `REGVP#4` = the fourth register.
- Continue the same numbering for any additional registers.

For example, if the search instruction in your ROM is:

```smali
invoke-virtual {p0, v3, v2}, Lcom/android/server/pm/ComputerEngine;->isCallerSameApp(Ljava/lang/String;I)Z
```

then the mapping is:

| Placeholder | Register in your method |
|---|---|
| `REGVP` | `p0` |
| `REGVP#2` | `v3` |
| `REGVP#3` | `v2` |

Replace every occurrence of each placeholder in the corresponding insertion block with its mapped register. For example, every `REGVP#2` becomes `v3`, and every `REGVP#3` becomes `v2`. Do not leave placeholder names in the final Smali code.

The mapping is based on the register-list order of the exact instruction matched in your method; it is not a universal mapping. Recalculate it for every target method and every ROM. Keep ordinary registers and parameter references such as `v5`, `p1`, or `p5` unchanged unless the patch instructions specifically require a change. Register names are case-sensitive (`v3`, not `V3`).

Some hooks do not use placeholders. For those hooks, follow the local instructions and ensure that any temporary register is valid and safe to overwrite. When a hook replaces an existing result, use the same register that holds that original result.


## 3. Patch framework.jar

Apply the following changes to the indicated classes and methods.

### 3.1 Import the NativeForge DEX

Before making any framework Smali changes, import the NativeForge DEX file named `classesNative.dex` into `framework.jar`.

Importing the DEX first ensures that the NativeForge hook class is included in the framework JAR while you apply the Smali calls that reference it.

### 3.2 Initialize NativeForge

- **Class:** `Landroid/app/ActivityThread;`

- **Method:**
`handleBindApplication(Landroid/app/ActivityThread$AppBindData;)V`

Find the instruction that assigns the bound application data to `mBoundApplication`, for example:

```smali
iput-object REGVP, v1, Landroid/app/ActivityThread;->mBoundApplication:Landroid/app/ActivityThread$AppBindData;
```

Insert the initialization call immediately after it:

```smali
invoke-static {REGVP}, Landroid/security/NativeForge/NativeForgeHook;->init(Ljava/lang/Object;)V
```

#### How to select the registers

Use the source register from the matched `iput-object` instruction for `REGVP`. Replace `REGVP` in the inserted `invoke-static` with that exact register. See [Register Selection](#2-register-selection) for the placeholder-mapping rules.

### 3.3 Intercept System Feature Checks

- **Class:** `Landroid/app/ApplicationPackageManager;`

- **Method:**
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

- **Class:** `Landroid/os/SystemProperties;`

Insert each block at the beginning of its corresponding method, after the method's register declaration and any parameter or method annotations.

- **Method:** `get(Ljava/lang/String;)Ljava/lang/String;`

```smali
invoke-static {p0}, Landroid/security/NativeForge/NativeForgeHook;->onGetProperty(Ljava/lang/String;)Ljava/lang/String;

move-result-object v0

if-eqz v0, :cond_nativeforge_skip

return-object v0

:cond_nativeforge_skip
```

- **Method:** `get(Ljava/lang/String;Ljava/lang/String;)Ljava/lang/String;`

```smali
invoke-static {p0, p1}, Landroid/security/NativeForge/NativeForgeHook;->onGetProperty(Ljava/lang/String;Ljava/lang/String;)Ljava/lang/String;

move-result-object v0

if-eqz v0, :cond_nativeforge_skip

return-object v0

:cond_nativeforge_skip
```

- **Method:** `getBoolean(Ljava/lang/String;Z)Z`

```smali
invoke-static {p0, p1}, Landroid/security/NativeForge/NativeForgeHook;->onGetBooleanProperty(Ljava/lang/String;Z)Ljava/lang/Boolean;

move-result-object v0

if-eqz v0, :cond_nativeforge_skip

invoke-virtual {v0}, Ljava/lang/Boolean;->booleanValue()Z

move-result v0

return v0

:cond_nativeforge_skip
```

- **Method:** `getInt(Ljava/lang/String;I)I`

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

- **Class:** `Landroid/security/keystore2/AndroidKeyStoreKeyPairGeneratorSpi;`

- **Method:**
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

- **Class:** `Landroid/security/keystore2/AndroidKeyStoreSpi;`

- **Method:**
`engineGetCertificateChain(Ljava/lang/String;)[Ljava/security/cert/Certificate;`

Find the method's final certificate-array assignment and return sequence. In the current layout it resembles:

```smali
const/4 v4, 0x0

aput-object v2, REGVP, v4

return-object REGVP
```

Insert the hook between `aput-object` and `return-object`:

```smali
invoke-static {p0, p1, REGVP}, Landroid/security/NativeForge/NativeForgeHook;->buildCertificateChainWhenRequired(Ljava/lang/Object;Ljava/lang/String;[Ljava/security/cert/Certificate;)[Ljava/security/cert/Certificate;

move-result-object REGVP
```

#### How to select the registers

In the matched `aput-object` and `return-object` sequence, identify the register holding the certificate array. Use that same register for `REGVP` in both the inserted `invoke-static` and `move-result-object`. Keep the existing return instruction unchanged. See [Register Selection](#2-register-selection) for the placeholder-mapping rules.

- **Method:**
`engineGetCertificate(Ljava/lang/String;)Ljava/security/cert/Certificate;`

Insert the following block at the beginning of the method, after its register declaration:

```smali
invoke-virtual/range {p0 .. p1}, Landroid/security/keystore2/AndroidKeyStoreSpi;->engineGetCertificateChain(Ljava/lang/String;)[Ljava/security/cert/Certificate;

move-result-object v0

if-eqz v0, :cond_nativeforge_skip

array-length v1, v0

if-eqz v1, :cond_nativeforge_skip

const/4 v1, 0x0

aget-object v0, v0, v1

return-object v0

:cond_nativeforge_skip
```

### 3.7 Make Build Fields Mutable (Android 17+)

The current patch script performs these field changes only when the selected Android version is **17+**.

- **Class:** `Landroid/os/Build;`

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

- **Class:** `Landroid/os/Build$VERSION;`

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

- **Class:** `Lcom/android/server/pm/ComputerEngine;`

- **Method:**
`shouldFilterApplication(Lcom/android/server/pm/pkg/PackageStateInternal;ILandroid/content/ComponentName;IIZZ)Z`

Find the existing caller check. It has this general structure:

```smali
invoke-virtual {REGVP, REGVP#2, REGVP#3}, Lcom/android/server/pm/ComputerEngine;->isCallerSameApp(Ljava/lang/String;I)Z

move-result REGVP#2

if-eqz REGVP#2, :cond_xxx

return REGVP#4

:cond_xxx
```

The condition label may have a different name in your build. Insert the following block immediately after the target label:

```smali
invoke-interface/range {p1 .. p1}, Lcom/android/server/pm/pkg/PackageStateInternal;->getPackageName()Ljava/lang/String;

move-result-object REGVP#2

if-eqz REGVP#2, :cond_nativeforge_skip

invoke-static {REGVP#3, REGVP#2}, Landroid/security/NativeForge/NativeForgeHook;->shouldHideApp(ILjava/lang/String;)Z

move-result REGVP#2

if-eqz REGVP#2, :cond_nativeforge_skip

const/4 REGVP#2, 0x1

return REGVP#2

:cond_nativeforge_skip
```

#### How to select the registers

Read the register list in the matched `isCallerSameApp` instruction and map each placeholder by its position. Apply that mapping consistently to every occurrence in the inserted block. For example, if the matched instruction uses `{p0, v3, v2}`, then `REGVP` = `p0`, `REGVP#2` = `v3`, and `REGVP#3` = `v2`. The mapping rules and a full example are documented in [Register Selection](#2-register-selection).

### 4.2 Optional: Disable Secure Flag Hooks

Apply this subsection only if you want the **Disable Secure Flag (Remove screenshots restriction)** feature.

- **Class:** `Lcom/android/server/devicepolicy/DevicePolicyCacheImpl;`

- **Method:** `isScreenCaptureAllowed(I)Z`

Insert at the beginning of the method: increase `.registers` by 1

```smali
invoke-static {}, Landroid/security/NativeForge/NativeForgeHook;->isDisableSecureWindowEnabled()Z

move-result v0

if-eqz v0, :cond_nativeforge_skip

const/4 v0, 0x1

return v0

:cond_nativeforge_skip
```

- **Class:** `Lcom/android/server/wm/WindowManagerService;`

- **Method:** the `captureDisplay` method containing the call to:

```smali
invoke-interface {REGVP, REGVP#2, REGVP#3}, Lcom/android/server/wm/WindowManagerServiceStub;->notAllowCaptureDisplay(Lcom/android/server/wm/RootWindowContainer;I)Z

  move-result REGVP
```

Immediately after that `move-result` instruction, insert the following logic. Replace the register placeholders with the correct registers for your method:

```smali
invoke-static {}, Landroid/security/NativeForge/NativeForgeHook;->isDisableSecureWindowEnabled()Z

move-result REGVP#2

if-eqz REGVP#2, :cond_nativeforge_skip

const/4 REGVP, 0x0

:cond_nativeforge_skip
```

#### How to select the registers

First, map `REGVP`, `REGVP#2`, and `REGVP#3` from the matched `notAllowCaptureDisplay` invoke instruction using the positional rules in [Register Selection](#2-register-selection). Then check the following result instruction: the register used by the original `move-result` must also be used by `const/4 ... 0x0` because the hook overrides that boolean result. The register used by the inserted `move-result` for the feature-enabled check must be a suitable temporary register that can safely be overwritten at this point in the method.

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

- **Class:** `Lcom/android/server/wm/WindowState;`

- **Method:** `isSecureLocked()Z`

Insert at the beginning of the method: increase `.registers` by 1

```smali
invoke-static {}, Landroid/security/NativeForge/NativeForgeHook;->isDisableSecureWindowEnabled()Z

move-result v0

if-eqz v0, :cond_nativeforge_skip

const/4 v0, 0x0

return v0

:cond_nativeforge_skip
```

- **Method:** `setSecureLocked`

Insert at the beginning of the method: increase `.registers` by 1

```smali
invoke-static {}, Landroid/security/NativeForge/NativeForgeHook;->isDisableSecureWindowEnabled()Z

move-result v0

if-eqz v0, :cond_nativeforge_skip

return-void

:cond_nativeforge_skip
```

For all four methods, ensure the referenced local registers exist, and use a unique label within each method.

## 5. Patch Settings.apk

The Settings integration requires modifying the existing Settings resources and importing the NativeForge Settings DEX.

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

### 5.1 Modify `other_personal_settings.xml`

Open:

```text
res/xml/other_personal_settings.xml
```

Find the following `PreferenceCategory`:

```xml
<PreferenceCategory
    android:title="@string/miui_special_feature"
    android:key="special_feature_category">
```

Insert the NativeForge preference immediately after the opening `PreferenceCategory` tag:

```xml
<com.android.settingslib.miuisettings.preference.Preference
    android:key="device_spoof_pif_settings"
    android:title="NativeForge Settings"
    android:summary="Manage PIF, Play Integrity, Bootloader spoof, App spoofing, and HMA"
    android:fragment="com.android.settings.NativeForge.SpoofSettingsFragment"
    settings:showRightArrow="true"/>
```

### 5.2 Add `device_spoof_pif_settings.xml`

Add the file `device_spoof_pif_settings.xml` to the Settings APK resource directory:

```text
res/xml/device_spoof_pif_settings.xml
```

### 5.3 Update `resources.arsc`

Register the new XML resource in `resources.arsc`.

In the `xml` section, add the resource path:

```xml
<path name="device_spoof_pif_settings">res/xml/device_spoof_pif_settings.xml</path>
```

In `type-info`, add an entry for the same resource name and assign the next available resource ID according to the existing ID sequence:

```xml
<entry id="0x7xxxxxxxx" name="device_spoof_pif_settings" />
```

The ID above is a placeholder. Determine the correct ID from the target APK's existing resource entries and maintain the resource ID sequence; do not copy the placeholder literally.

### 5.4 Import `classesSettings.dex`

Import `classesSettings.dex` into the Settings APK.

This is the only DEX file that needs to be imported for the Settings integration. Do not import `classesNative.dex` here; that DEX belongs to the `framework.jar` integration described in Section 3.

After completing these steps, rebuild the Settings APK and use it in the ROM.
 
## 6. Add NativeForge Runtime Files

Copy the matching files from the same NativeForge release into the ROM:

| File | Destination | Permissions | Owner:Group |
|---|---|---:|---|
| `libnativeforge.so` | `system/lib64` | `0644` | `0:0` |
| `nativeforgehelper` | `system_ext/xbin` | `0755` | `0:0` |
| `init.nativeforge.ext.rc` | `system_ext/etc/init` | `0644` | `0:0` |

Use the exact file names shown above. These are the names used by the current patch script.

## 7. SELinux and File Metadata

Three changes are required to integrate `nativeforgehelper` into the ROM's SELinux policy and filesystem metadata.

### 6.1 Update `precompiled_sepolicy`

Use `MAGISKPOLICY` to add or modify the policy rule in the compiled `precompiled_sepolicy` so that it contains the following rule:

```text
(allow init system_perf_init_exec (file (ioctl read getattr lock map execute open watch watch_reads execute_no_trans)))
```

Verify the resulting policy with `MAGISKPOLICY --print-rules` and make sure the rule includes the permissions shown above.

### 6.2 Modify `system_ext_sepolicy.cil`

In the ROM's extracted `system_ext_sepolicy.cil`, find the existing rule beginning with:

```text
(allow init system_perf_init_exec (file
```

Modify that existing rule so that it becomes exactly:

```text
(allow init system_perf_init_exec (file (ioctl read getattr lock map execute open watch watch_reads execute_no_trans)))
```

This is a modification of the existing rule, not an additional rule. Do not leave the old rule alongside the modified one.

### 6.3 Update ROM File Contexts and Filesystem Metadata

In the extracted ROM's `system_ext_file_contexts`, add:

```text
/system_ext/xbin/nativeforgehelper u:object_r:system_perf_init_exec:s0
```

In the extracted ROM's `system_ext_fs_config`, add:

```text
/system_ext/xbin/nativeforgehelper 0 0 0755
```

These entries ensure that the helper receives the required SELinux file context, ownership, and permissions when the ROM is repacked.

No other SELinux policy or file-metadata changes are required for this integration.

## 7. Settings Integration

The Settings integration requires modifying the existing Settings resources and importing the NativeForge Settings DEX.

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

### 7.1 Modify `other_personal_settings.xml`

Open:

```text
res/xml/other_personal_settings.xml
```

Find the following `PreferenceCategory`:

```xml
<PreferenceCategory
    android:title="@string/miui_special_feature"
    android:key="special_feature_category">
```

Insert the NativeForge preference immediately after the opening `PreferenceCategory` tag:

```xml
<com.android.settingslib.miuisettings.preference.Preference
    android:key="device_spoof_pif_settings"
    android:title="NativeForge Settings"
    android:summary="Manage PIF, Play Integrity, Bootloader spoof, App spoofing, and HMA"
    android:fragment="com.android.settings.NativeForge.SpoofSettingsFragment"
    settings:showRightArrow="true"/>
```

### 7.2 Add `device_spoof_pif_settings.xml`

Add the file `device_spoof_pif_settings.xml` to the Settings APK resource directory:

```text
res/xml/device_spoof_pif_settings.xml
```

### 7.3 Update `resources.arsc`

Register the new XML resource in `resources.arsc`.

In the `xml` section, add the resource path:

```xml
<path name="device_spoof_pif_settings">res/xml/device_spoof_pif_settings.xml</path>
```

In `type-info`, add an entry for the same resource name and assign the next available resource ID according to the existing ID sequence:

```xml
<entry id="0x7xxxxxxxx" name="device_spoof_pif_settings" />
```

The ID above is a placeholder. Determine the correct ID from the target APK's existing resource entries and maintain the resource ID sequence; do not copy the placeholder literally.

### 7.4 Import `classesSettings.dex`

Import `classesSettings.dex` into the Settings APK.

This is the only DEX file that needs to be imported for the Settings integration. Do not import `classesNative.dex` here; that DEX belongs to the `framework.jar` integration described in Section 3.

After completing these steps, rebuild the Settings APK and use it in the ROM.
 
## 8. Finalize the ROM

1. Rebuild `framework.jar` and `services.jar` after all Smali and DEX changes.
2. Replace the corresponding files in the unpacked ROM.
3. Copy the NativeForge runtime files to their destinations listed above.
4. Apply the matching SELinux policy and file metadata changes.
5. If you modified `Settings.apk`, place it in `system_ext/priv-app/Settings` and remove the old `system_ext/priv-app/Settings/oat` directory if it exists.
6. Remove the relevant ART/ODEX cache and metadata files after replacing the framework JARs. Follow the **ART/ODEX Cleanup** list in the [Automatic Patcher Guide](Automatic%20Patcher%20Guide.md).
7. Rebuild and flash the ROM using your normal ROM-building process.

> **Warning:** These hooks are version- and ROM-dependent. Method bodies, register allocation, and class layouts can differ between Android builds. Verify every target method against the exact framework and services files you are patching, rebuild successfully, and keep a recoverable backup. Do not flash an unverified build.
