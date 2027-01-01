<div align="center"><img src="./.github/m3/hero-v4.svg" width="580" align="top" alt="LineageOS 24.0" /><br /><img src="./.github/m3/sec-sources-v4.svg" width="580" align="top" alt="Source Repositories" /><br /><a href="https://github.com/Featihinho/android_kernel_samsung_exynos7870/tree/lineage-24.0"><img src="./.github/m3/row-kernel-v4.svg" width="580" align="top" alt="Kernel Source (GPLv2)" /></a><br /><a href="https://github.com/Featihinho/android_device_samsung_a6ltedx/tree/lineage-24.0"><img src="./.github/m3/row-device-v4.svg" width="580" align="top" alt="Device Tree" /></a><br /><a href="https://github.com/Featihinho/android_device_samsung_universal7870-common/tree/lineage-24.0"><img src="./.github/m3/row-common-v4.svg" width="580" align="top" alt="Common Device Tree" /></a><br /><a href="https://github.com/Featihinho/android_vendor_samsung_a6ltedx/tree/lineage-24.0"><img src="./.github/m3/row-vendor-v4.svg" width="580" align="top" alt="Vendor Blobs" /></a><br /><a href="https://github.com/Featihinho/android_vendor_samsung_universal7870-common/tree/lineage-24.0"><img src="./.github/m3/row-common-vendor-v4.svg" width="580" align="top" alt="Common Vendor Blobs" /></a><br /><a href="./local_manifests/a6ltedx.xml"><img src="./.github/m3/row-manifest-v4.svg" width="580" align="top" alt="Local Manifest" /></a><br /><a href="./patches/"><img src="./.github/m3/row-patches-v4.svg" width="580" align="top" alt="Patches &amp; apply_patches.sh" /></a><br /><a href="./tools/a6ltedx-mindthegapps17-erofs-fix/"><img src="./.github/m3/row-gapps-fix-v4.svg" width="580" align="top" alt="GApps EROFS Fix" /></a></div>

<div align="center"><img src="./.github/m3/sec-build-v4.svg" width="580" align="top" alt="Build Instructions" /></div>
#### 1. Initialize LineageOS Source
```bash
mkdir -p ~/lineage && cd ~/lineage
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
```

#### 2. Configure Local Manifest & Sync Repositories
```bash
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/Featihinho/lineage-24.0-a6ltedx/main/local_manifests/a6ltedx.xml \
  -o .repo/local_manifests/a6ltedx.xml
repo sync -c -j$(nproc --all) --no-clone-bundle --no-tags
```

#### 3. Apply Required Source Patches
```bash
git clone https://github.com/Featihinho/lineage-24.0-a6ltedx.git /tmp/lineage-24.0-a6ltedx
bash /tmp/lineage-24.0-a6ltedx/patches/apply_patches.sh "$PWD"
```

#### 4. Start the Build
```bash
source build/envsetup.sh
breakfast a6lte
mka bacon
```

---

<div align="center"><img src="./.github/m3/sec-gapps-v4.svg" width="580" align="top" alt="MindTheGapps 17.0 (EROFS-APEX Fix)" /></div>

> [!IMPORTANT]
> MindTheGapps 17.0 ships Google Play Services inside an EROFS APEX that Linux `3.18.140` cannot mount natively. Flash the signed `a6ltedx-mindthegapps17-erofs-fix.zip` from [Releases](https://github.com/Featihinho/lineage-24.0-a6ltedx/releases) right after MindTheGapps 17.0 to extract GMS cleanly into `/system/product/` and preserve it across future updates via `addon.d`.
