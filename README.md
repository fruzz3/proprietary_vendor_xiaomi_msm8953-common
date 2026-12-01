# Proprietary vendor blobs for Xiaomi MSM8953 (`17-4.19`)

Proprietary `/vendor` blobs for **Xiaomi Mi A2 Lite (`daisy` / MSM8953)** adapted for a genuine **Linux 4.19** kernel (`daisy-4.19`) targeting **Android 17**.

## Base & Branch Mapping
- **Upstream base:** [`ximi-daisy/proprietary_vendor_xiaomi_msm8953-common`](https://github.com/ximi-daisy/proprietary_vendor_xiaomi_msm8953-common) (`16.2` @ `f53bcc096`)
- **Vendor branch:** `17-4.19`
- **Device tree:** [`fruzz3/android_device_xiaomi_msm8953-common`](https://github.com/fruzz3/android_device_xiaomi_msm8953-common) (`17-4.19`)
- **Kernel:** [`fruzz3/android_kernel_xiaomi_msm8953`](https://github.com/fruzz3/android_kernel_xiaomi_msm8953) (`daisy-4.19`)

## Linux 4.19 Blob Delta
| Component | Files Updated / Added | Source / Purpose |
| :--- | :--- | :--- |
| **Graphics (Adreno 506)** | 30 libs (32+64-bit: `egl/*`, `vulkan.msm8953.so`, `libgsl.so`, `libC2D2.so`, `libCB.so`, `libOpenCL.so`, `libadreno_utils.so`, `libc2d30_bltlib.so`, `libllvm-glnext.so`, `libllvm-qcom.so`) | Xiaomi `onc-Q` (`09/28/20`, `OpenGL ES 3.2 V@415.0`) for 4.19 KGSL |
| **Bluetooth (Pronto SMD)** | `libbtnv.so`, `libsoc_helper.so`, `android.hardware.bluetooth@1.0-impl-qti.so` | 4.19 `/dev/smd3` compatibility; dropped unused QTI BT Audio HIDL 2.0 |
| **Crypto / RPMB** | `lib64/librpmb.so` | `Mika-Room` 4.19 RPMB library |
| **Media (OMX / Venus)** | `lib/libhypv_intercept.so` | Required by 4.19 OMX media stack |
