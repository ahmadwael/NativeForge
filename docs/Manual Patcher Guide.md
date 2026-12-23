# Manual Patcher Guide

**Tested on HyperOS 4 / Android 17 and HyperOS 3 / Android 16**

This guide describes the manual framework-patching steps represented by the current NativeForge patch script. It is intended for users who want to apply the framework and services hooks themselves instead of running the automatic patcher.

> **Important:** The hook class names, method signatures, and file names below follow the current patch script. Do not mix them with older instructions that use `NativeSpoofHook`, `libnativespoof.so`, or `nativespoof_helper`.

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

## 2. Understanding WSMALI Register Placeholders

The automatic patcher uses register placeholders in its WSMALI `-al` (anchor/match) and `-il` (insertion) patterns. These placeholders let the patcher reuse the actual register names found in the target Smali method instead of hardcoding register names such as `v5` or `v6`.

### Placeholder mapping

- `REGVP` refers to the first distinct register captured by the `-al` match.
- `REGVP#2` refers to the second distinct register captured by the match.
- `REGVP#3` refers to the third distinct register captured by the match.
- Continue with `REGVP#4`, `REGVP#5`, and so on when additional distinct registers are captured.
- **Both local registers (`v0`, `v1`, etc.) and parameter registers (`p0`, `p1`, etc.) are counted.** A `p` register is not excluded from the sequence.
- A register is counted only on its first appearance. If the same register appears again later in the matched instructions, it keeps its original placeholder; it does not get a new number.

The numbering follows the order of first appearance of distinct register names in the matched `-al` instruction sequence. The placeholder refers to that same captured register when used in the `-il` insertion pattern. Therefore, the actual register represented by a placeholder can change between framework versions, while the placeholder mapping remains based on the matched sequence.

### Example 1: App-Hiding Hook register mapping

Suppose the matched Smali sequence in `ComputerEngine.smali` contains:

```smali
invoke-virtual {p0, v3, v2}, Lcom/android/server/pm/ComputerEngine;->isCallerSameApp(Ljava/lang/String;I)Z
move-result v3
if-eqz v3, :cond_xxx
return v1
:cond_xxx
```

The distinct registers are captured in this order:

| First appearance | Placeholder | Register |
|---:|---|---|
| 1 | `REGVP` | `p0` |
| 2 | `REGVP#2` | `v3` |
| 3 | `REGVP#3` | `v2` |


The later occurrences of `v3` are still `REGVP#2`; they do not create another placeholder. In this match, the caller UID register is `v2`, so it is represented by `REGVP#3`.

In the App-Hiding insertion, the hook's first argument must use the captured caller UID register. The insertion block first prepares the other two arguments: it copies `p5` into `v5`, then obtains the package name into `v3`. The hook call therefore uses `REGVP#3` for its first argument and the registers prepared by the inserted instructions for the remaining arguments:

```smali
move v5, p5

invoke-interface {p1}, Lcom/android/server/pm/pkg/PackageStateInternal;->getPackageName()Ljava/lang/String;

move-result-object v3

invoke-static {REGVP#3, v3, v5}, Landroid/security/NativeForge/NativeForgeHook;->shouldHideApp(ILjava/lang/String;I)Z
```

With the shown match, `REGVP#3` resolves to `v2`, producing the hook call:

```smali
invoke-static {v2, v3, v5}, Landroid/security/NativeForge/NativeForgeHook;->shouldHideApp(ILjava/lang/String;I)Z
```

If another framework version uses a different register for the caller UID in the matched sequence, `REGVP#3` resolves to that version's captured register. The insertion pattern therefore follows the target method instead of hardcoding `v2`.

**Note:** The table above describes the register order for the shown instruction sequence. When writing a real WSMALI pattern, make sure the `-al` pattern captures the registers you intend to reuse, and use the corresponding placeholders in `-il`. Do not infer a placeholder from a register's role or numeric suffix alone.

### Example 2: WindowManagerService captureDisplay

Suppose the matched Smali sequence is:

```smali
invoke-interface {v5, v6, p1}, Lcom/android/server/wm/WindowManagerServiceStub;->notAllowCaptureDisplay(Lcom/android/server/wm/RootWindowContainer;I)Z
move-result v5
```

The first appearances are `v5`, `v6`, and `p1`, so the mapping is:

| Placeholder | Resolved register |
|---|---|
| `REGVP` | `v5` |
| `REGVP#2` | `v6` |
| `REGVP#3` | `p1` |

The repeated `v5` in `move-result v5` remains `REGVP`. The insertion pattern can use `REGVP#2` for the hook result and `REGVP` to override the original result:

```smali
invoke-static {}, Landroid/security/NativeForge/NativeForgeHook;->isDisableSecureWindowEnabled()Z
move-result REGVP#2
if-eqz REGVP#2, :cond_skipHook
const/4 REGVP, 0x0
:cond_skipHook
```

For the example above, this resolves to:

```smali
invoke-static {}, Landroid/security/NativeForge/NativeForgeHook;->isDisableSecureWindowEnabled()Z
move-result v6
if-eqz v6, :cond_skipHook
const/4 v5, 0x0
:cond_skipHook
```

If another framework version instead contains:

```smali
invoke-interface {v3, v2, p1}, Lcom/android/server/wm/WindowManagerServiceStub;->notAllowCaptureDisplay(Lcom/android/server/wm/RootWindowContainer;I)Z
move-result v3
```

then the mapping changes to `REGVP = v3`, `REGVP#2 = v2`, and `REGVP#3 = p1`. The same insertion pattern now resolves to:

```smali
invoke-static {}, Landroid/security/NativeForge/NativeForgeHook;->isDisableSecureWindowEnabled()Z
move-result v2
if-eqz v2, :cond_skipHook
const/4 v3, 0x0
:cond_skipHook
```

This is why the insertion pattern should use placeholders: it follows the registers captured from the current target method instead of assuming fixed register names.

**Important:** Always derive the mapping from the exact `-al` match used by the patch command. The examples explain the placeholder numbering; they do not replace checking the target method's actual matched instructions and register allocation.

## 3. Patch framework.jar

Apply the following changes to the indicated classes and methods.

### 3.1 Import the NativeForge DEX

Before making any framework Smali changes, import the NativeForge DEX file named `classesNative.dex` into `framework.jar`.

1. Open the original `framework.jar` with your DEX/JAR editing tool.
2. Add `classesNative.dex` as a DEX entry inside the JAR. Do not replace the existing `classes.dex`.
3. Save the JAR and verify that `classesNative.dex` is present in it.
4. Continue with the framework Smali modifications below, using the hook descriptor and method signatures provided in this guide.

Importing the DEX first ensures that the NativeForge hook class is included in the framework JAR while you apply the Smali calls that reference it. Keep the DEX from the same NativeForge release as the other runtime files.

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
move v5, p5

invoke-interface {p1}, Lcom/android/server/pm/pkg/PackageStateInternal;->getPackageName()Ljava/lang/String;

move-result-object v3

invoke-static {v2, v3, v5}, Landroid/security/NativeForge/NativeForgeHook;->shouldHideApp(ILjava/lang/String;I)Z

move-result v4

if-eqz v4, :cond_nativeforge_skip

const/4 v4, 0x1

return v4

:cond_nativeforge_skip
```

This follows the register mapping used by the current patch script: `v2` is the caller UID value from the matched caller-check sequence, `v3` holds the package name, and `p5` is copied into a local register before the hook call.

Check the target method's register layout before inserting the block. If the required local registers are not available, increase the local-register count and ensure that no live values are overwritten. Keep the existing method flow after the skip label.

### 4.2 Optional: Disable Secure Flag Hooks

Apply this subsection only if you want the **Disable Secure Flag (Remove screenshots restriction)** feature.

**Class:** `Lcom/android/server/devicepolicy/DevicePolicyCacheImpl;`

**Method:** `isScreenCaptureAllowed(I)Z`

Insert at the beginning of the method:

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

Here, `vX` must be a free local register for the hook's boolean result, and `vY` must be the same register used by the original `move-result` for `notAllowCaptureDisplay`. When the feature is enabled, the original restriction result is overridden with `false`.

**Class:** `Lcom/android/server/wm/WindowState;`

**Method:** `isSecureLocked()Z`

Insert at the beginning of the method:

```smali
invoke-static {}, Landroid/security/NativeForge/NativeForgeHook;->isDisableSecureWindowEnabled()Z

move-result v0

if-eqz v0, :cond_nativeforge_skip

const/4 v0, 0x0

return v0

:cond_nativeforge_skip
```

**Method:** `setSecureLocked`

Insert at the beginning of the method:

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

The automatic patch script delegates the helper's SELinux integration to `spoof_BL.sh`. The main script provided for this guide does not contain the policy rules or file-context/fs-config edits performed by that helper.

Therefore, the exact SELinux changes cannot be safely reconstructed from the main script alone. Do not guess or omit the required policy integration.

For a complete manual ROM build, make sure the corresponding changes for `nativeforgehelper` are applied to the ROM's SELinux policy and file metadata, including the relevant:

- `system_ext_sepolicy.cil`
- `precompiled_sepolicy`
- `system_ext_file_contexts`
- `system_ext_fs_config`

Use the matching changes produced by the project's `spoof_BL.sh` workflow for your target ROM. The exact rules and entries must match the helper binary's SELinux domain, file type, and execution context.

## 7. Settings Integration

The main patch script delegates the Settings preference integration to `warsc_add_pif_preference.sh` and then injects the Settings spoof DEX. Those resource and Settings-specific changes are not defined in the main script shown here, so this guide does not invent manual Settings.apk patch instructions.

If you do not patch `Settings.apk`, use the included `Native-Manager.apk` to configure NativeForge. Native Manager requires root access.

## 8. Finalize the ROM

1. Rebuild `framework.jar` and `services.jar` after all Smali and DEX changes.
2. Replace the corresponding files in the unpacked ROM.
3. Copy the NativeForge runtime files to their destinations listed above.
4. Apply the matching SELinux policy and file metadata changes.
5. If you modified `Settings.apk`, place it in `system_ext/priv-app/Settings` and remove the old `system_ext/priv-app/Settings/oat` directory if it exists.
6. Remove the relevant ART/ODEX cache and metadata files after replacing the framework JARs. Follow the **ART/ODEX Cleanup** list in the [Automatic Patcher Guide](Automatic%20Patcher%20Guide.md).
7. Rebuild and flash the ROM using your normal ROM-building process.

> **Warning:** These hooks are version- and ROM-dependent. Method bodies, register allocation, and class layouts can differ between Android builds. Verify every target method against the exact framework and services files you are patching, rebuild successfully, and keep a recoverable backup. Do not flash an unverified build.
