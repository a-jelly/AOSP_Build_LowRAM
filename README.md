
# AOSP Build low RAM (Soong & Blueprint Low-RAM Optimizations)

Optimized versions of the **Soong** and **Blueprint** build systems for the Android Open Source Project (AOSP), tailored for developer workstations with limited RAM (16–32 GB).

---

## The Problem

Starting with Android 15 (and continuing in Android 16/17 trunk staging), the initial `soong_build` execution phase consumes **16–22+ GB of peak RAM**, particularly on vendor BSP trees (MediaTek, Qualcomm, etc.) containing tens of thousands of modules.

On machines with 32 GB RAM (where memory is also shared with IDEs, browsers, and the OS) or 16 GB RAM, this frequently causes:
* Severe desktop and system freezes due to disk thrashing (heavy Swap usage);
* Dramatically increased build times;
* Build failures triggered by the Linux kernel OOM Killer (`signal: killed` / `out of memory`).

---

## What These Optimizations Do

This patchset reduces the peak heap allocation of `soong_build` by **3.3–5+ GB**, eliminates tens of thousands of useless Ninja build steps, and allows clean builds without touching swap on 32 GB workstations.

### 1. `SOONG_DISABLE_LICENSE_METADATA=true` (~2.5–3 GB Heap Saved)
AOSP includes a legal compliance and SBOM processing subsystem that traverses depset trees for every module, produces `.meta_lic` files, imports them into a SQLite database (`compliance-metadata.db`), and runs external Python XML generators.
* **Bypass compliance overhead**: Adding `SOONG_DISABLE_LICENSE_METADATA=true` skips the generation of license metadata rules, depset graphs, and the SQLite compliance database. This eliminates gigabytes of live heap structures and cuts the final `build.ninja` size by **~25,000 redundant build steps**.
* **Pre-populated Apache 2.0 Notices**: To ensure the built Android system image does not break the legal information UI in Android Settings (*Settings -> About phone -> Legal information*), `NOTICE.xml.gz` and `NOTICE.html.gz` are directly populated with the standard **Apache License 2.0** text, completely bypassing the heavy multi-gigabyte metadata generator.

### 2. Path String Deduplication via `unique.Make` (Hundreds of MB Saved)
* In `android/paths.go`, path construction (`fastJoin`) uses the Go 1.23+ standard library `package unique` (`unique.Make(s).Value()`). This canonical weak-pointer string interning ensures that millions of identical directory and file paths share the exact same underlying byte arrays without memory leaks.
* In `OutputPath.withRel` and `InstallPath.withRel`, redundant string allocations are eliminated: the relative path suffix is safely sliced directly from `p.fullPath` (`p.fullPath[len(p.outDir)+1:]`), achieving **0 bytes of heap allocation**.

### 3. Blueprint: Rule Tag Caching and `actionDefs` Freeing
* **`formatTags` (`ninja_defs.go`)**: Formatting rule tags for Ninja is now interned and cached using a concurrent-safe `sync.Map`, eliminating slice and map allocations across 200,000+ rules.
* **`writeAllModuleActions` (`context.go`)**: Module and singleton build action definitions (`actionDefs`) are released (`localBuildActions{}`) immediately after they are written to the Ninja manifest.

### 4. Makevars Buffer Optimization and C++ Flag Pruning
* In `android/makevars.go`, `.PHONY` rule serialization is refactored to stream directly via `buf.WriteString`, avoiding temporary slice construction and large `strings.Join` allocations. Buffer references are cleared immediately after writing to disk.
* In `cc/cc.go`, intermediate compiler flags (`c.flags`) are reset after generating module build actions when running outside unit tests.

---

## Benchmark Results (Android 17, MTK BSP / Cuttlefish)

| Metric | Before Optimization | After Optimization | Delta |
| :--- | :---: | :---: | :---: |
| **Soong Peak Live Heap** | **16,880 MB** | **13,594 MB** | **-3.3 GB Live RAM** |
| **Heap After Ninja Generation** | 12,400 MB | **9,086 MB** | **-3.3 GB RAM** |
| **Total Ninja Build Steps** | 229,494 | **205,050** | **-24,444 steps** |
| **Swap Usage on 32GB RAM** | 6–8 GB (severe thrashing) | **0 MB** | **Build runs 100% in RAM** |

---

## Requirements

* **Go 1.23+** (the default toolchain bundled in `prebuilts/go/linux-x86` for Android 15/16/17).
* Compatible with Android 15, Android 16, and the upstream AOSP `main` branch.

---

## How to Apply to an Existing AOSP Tree

You can apply these optimizations using either **Option A (recommended: Git patches)** or **Option B (drop-in replacement)**:

### Option A. Apply Universal Git Patches (Recommended)

This is the safest method across different Android versions (Android 15, 16, 17 trunk) because it modifies only the target source files and preserves your tree's version-specific binaries and release configs:

```bash
# Navigate to your AOSP source root:
cd /path/to/your/aosp_tree

# Apply Blueprint patches:
cd build/blueprint
git apply /path/to/AOSP_Build_LowRAM/patches/blueprint_aosp16.patch

# Apply Soong patches:
cd ../soong
git apply /path/to/AOSP_Build_LowRAM/patches/soong_aosp16.patch

# Return to root
cd ../..
```

### Option B. Drop-in Replacement

If you are building an upstream AOSP branch corresponding to Android 15/16:

```bash
# Navigate to your AOSP source root:
cd /path/to/your/aosp_tree

# (Optional) Backup original directories outside the source tree:
# IMPORTANT: do not keep backups inside the tree with an Android.bp, or Soong will report duplicate modules.
mv build/blueprint /path/outside/blueprint.orig
mv build/soong /path/outside/soong.orig

# Copy the optimized versions:
cp -r /path/to/AOSP_Build_LowRAM/blueprint build/blueprint
cp -r /path/to/AOSP_Build_LowRAM/soong build/soong
```

---

## Build Workflow

Export `SOONG_DISABLE_LICENSE_METADATA=true` before running your build commands:

```bash
# 1. Initialize AOSP build environment
source build/envsetup.sh

# 2. Select your target product (e.g. Cuttlefish virtual device or device BSP)
lunch aosp_cf_x86_64_phone-trunk_staging-userdebug

# 3. Enable low-RAM mode for Soong
export SOONG_DISABLE_LICENSE_METADATA=true

# 4. Fast verification of the Soong build graph without compiling C++ (takes 1–3 mins):
m nothing

# 5. Or perform a full image build:
m -j$(nproc)
```

*(Tip: You can also add `export SOONG_DISABLE_LICENSE_METADATA=true` directly into your `build_test.sh` or CI script).*

