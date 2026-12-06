# TweaksSetEdit — Android Performance & System Tweaks

> **Language / Ngôn ngữ:** [English](#english) · [Tiếng Việt](#tiếng-việt)  
> **Quick Reference:** See [`tweaks.md`](./tweaks.md) for a compact key-value cheatsheet.

---

<a id="english"></a>

## English

A curated collection of Android **SetEdit (Settings Database Editor)** and `adb shell` tweaks focused on **gaming performance, GPU acceleration, UI responsiveness, battery life, and network tuning**.

### Requirements & Important Notes

- **No Root Required** for standard `System Table` entries in SetEdit or via `adb shell settings put system <key> <value>`.
- **Target Table:** Most tweaks belong to the **System table** (`system`) in SetEdit.
- **Persistence:** Uninstalling the SetEdit app may revert tweaks on some devices. Applying them via `adb shell` keeps changes persistent across app removal.
- **Reboot Required:** Restart your device after adding or modifying keys so changes take effect.
- **Compatibility Disclaimer:** Effectiveness depends on your Android version, SoC, and OEM ROM. Legacy `ro.*`, `dalvik.vm.*`, and `net.*` properties may be ignored on newer unrooted Android builds (originally intended for `build.prop` / rooted devices). Always record original values before editing.

### How to Apply

1. Install **SetEdit (Settings Database Editor)** from Google Play or your trusted source, **or** connect your phone to a PC with **ADB**.
2. Open SetEdit → select **System table** → **Add new setting** → enter the **Key** and **Value**.
   - Or run via ADB:
     ```bash
     adb shell settings put system <key> <value>
     ```
3. Reboot your device.

### Tweaks by Category

<details>
<summary><b>1. Boot Speed & Startup Optimization</b></summary>

| Key | Value | Description |
| :--- | :--- | :--- |
| `ro.config.hw_quickpoweron` | `true` | Enable fast boot on supported devices |
| `boot.fps` | `25` | Boot animation frame rate (`15`–`25`) |
| `debug.sf.nobootanimation` | `1` | Disable boot animation for faster startup |

</details>

<details>
<summary><b>2. Gaming Performance & FPS</b></summary>

| Key | Value | Description |
| :--- | :--- | :--- |
| `debug.enabletr` | `true` | Enable trilinear filtering |
| `debug.qctwa.preservebuf` | `1` | Preserve buffer for smoother rendering |
| `dev.pm.dyn_samplingrate` | `1` | Dynamic sampling rate |
| `video.accelerate.hw` | `1` | Hardware video acceleration |
| `debug.overlayui.enable` | `1` | Enable UI overlay |
| `debug.egl.hw` | `1` | Hardware-accelerated EGL rendering |
| `debug.egl.profiler` | `1` | EGL profiling flag (legacy `Debug.egl.prifiler`) |
| `debug.sf.hw` | `1` | Hardware SurfaceFlinger rendering |
| `debug.composition.type` | `gpu` | Composition type (`gpu` or `c2d`) |
| `debug.performance.tuning` | `1` | Enable performance tuning |
| `Logcat.live` | `disable` | Disable background logcat logging |
| `debug.gr.swapinterval` | `0` | Remove FPS swap interval cap *(may cause instability on some devices)* |
| `persist.sys.NV_FPSLIMIT` | `60` | NVIDIA Tegra FPS limit (`60`) |
| `persist.sys.NV_POWERMODE` | `1` | NVIDIA power mode |
| `persist.sys.NV_PROFVER` | `15` | NVIDIA profile version |
| `persist.sys.NV_STEREOCTRL` | `0` | Disable stereo control |
| `persist.sys.NV_STEREOSEPCHG` | `0` | Disable stereo separation change |
| `persist.sys.NV_STEREOSEP` | `20` | Stereo separation value |
| `persist.sys.purgeable_assets` | `1` | Allow purging cached assets from RAM |
| `ro.vold.umsdirtyratio` | `20` | Storage write dirty ratio |
| `ro.fb.mode` | `1` | Framebuffer mode |
| `persist.sys.ui.hw` | `1` | Hardware UI rendering |
| `ro.sf.compbypass.enable` | `1` | Enable SurfaceFlinger composition bypass |
| `persist.sys.composition.type` | `c2d` | System composition type |
| `ro.media.dec.jpeg.memcap` | `8000000` | JPEG decoder memory cap |
| `ro.media.enc.hprof.vid.bps` | `8000000` | Video high-profile encoder bitrate |
| `ro.media.dec.aud.wma.enabled` | `1` | Enable WMA audio decoding |
| `ro.media.dec.vid.wmv.enabled` | `1` | Enable WMV video decoding |
| `ro.media.cam.preview.fps` | `0` | Camera preview FPS cap |
| `ro.media.codec_priority_for_thumb` | `so` | Thumbnail codec priority |

</details>

<details>
<summary><b>3. GPU Acceleration & Rendering</b></summary>

| Key | Value | Description |
| :--- | :--- | :--- |
| `debug.qc.hardware` | `true` | Qualcomm hardware acceleration |
| `debug.qctwa.statusbar` | `1` | Qualcomm status bar hardware tuning |
| `debug.qctwa.preservebuf` | `1` | Preserve GPU buffer |
| `debug.composition.type` | `gpu` | Use GPU for SurfaceFlinger composition |
| `hw3d.force` | `1` | Force 3D hardware rendering |
| `hwui.render_dirty_regions` | `false` | Reduce dirty-region redraw overhead |
| `hwui.disable_vsync` | `true` | Disable HWUI VSync |

</details>

<details>
<summary><b>4. Display, DPI & Touch Sensitivity</b></summary>

| Key | Value | Description |
| :--- | :--- | :--- |
| `windowsmgr.max_events_per_sec` | `100` | Increase touch / scroll event rate |
| `fod_animation_type` | `4` | Disable / minimize in-display fingerprint animation |
| `display_density_forced` | `209` | Force display density (adjust carefully) |
| `ro.sf.lcd_density` | `240` / `420` | LCD DPI (`240` for smaller UI, `420` standard) |
| `persist.sys.use_dithering` | `1` | Improve color gradients *(may slightly reduce FPS)* |
| `haptic_feedback_enabled` | `0` / `1` | `0` to disable haptic vibration, `1` to enable |
| `haptic_feedback_intensity` | `1` | Haptic vibration intensity |

</details>

<details>
<summary><b>5. Battery Saving & Background Power</b></summary>

| Key | Value | Description |
| :--- | :--- | :--- |
| `wifi.supplicant_scan_interval` | `120` | Increase interval between background Wi-Fi scans (saves battery & CPU) |
| `pm.sleep_mode` | `1` | Enable deep sleep power mode |
| `power_supply.wakeup` | `enable` | Power supply wakeup flag |
| `ro.mot.eri.losalert.delay` | `1000` | Alert delay tuning |
| `ro.ril.power_collapse` | `1` | Enable RIL power collapse |
| `ro.ril.disable.power.collapse` | `0` | Allow RIL deep sleep |
| `ro.HOME_APP_ADJ` | `1` | Keep launcher in memory |

</details>

<details>
<summary><b>6. Wi-Fi, Network Buffers, DNS & Mobile Signal</b></summary>

| Key | Value | Description |
| :--- | :--- | :--- |
| `net.tcp.buffersize.default` | `4096,87380,256960,4096,16384,256960` | Default TCP buffer sizes |
| `net.tcp.buffersize.wifi` | `4096,87380,256960,4096,16384,256960` | Wi-Fi TCP buffer sizes |
| `net.tcp.buffersize.umts` | `4096,87380,256960,4096,16384,256960` | UMTS TCP buffer sizes |
| `net.tcp.buffersize.gprs` | `4096,87380,256960,4096,16384,256960` | GPRS TCP buffer sizes |
| `net.tcp.buffersize.edge` | `4096,87380,256960,4096,16384,256960` | EDGE TCP buffer sizes |
| `net.tcp.buffersize.hspa` | `6144,87380,524288,6144,16384,262144` | HSPA TCP buffer sizes |
| `net.tcp.buffersize.lte` | `524288,1048576,2097152,524288,1048576,2097152` | LTE TCP buffer sizes |
| `net.tcp.buffersize.hsdpa` | `6144,87380,1048576,6144,87380,1048576` | HSDPA TCP buffer sizes |
| `net.tcp.buffersize.evdo_b` | `6144,87380,1048576,6144,87380,1048576` | EVDO-B TCP buffer sizes |
| `net.dns1` / `net.dns2` | `8.8.8.8` / `8.8.4.4` | Google Public DNS |
| `net.rmnet0.dns1` / `net.rmnet0.dns2` | `8.8.8.8` / `8.8.4.4` | Mobile interface DNS |
| `net.ppp0.dns1` / `net.ppp0.dns2` | `8.8.8.8` / `8.8.4.4` | PPP interface DNS |
| `net.wlan0.dns1` / `net.wlan0.dns2` | `8.8.8.8` / `8.8.4.4` | Wi-Fi interface DNS |
| `net.eth0.dns1` / `net.eth0.dns2` | `8.8.8.8` / `8.8.4.4` | Ethernet interface DNS |
| `net.gprs.dns1` / `net.gprs.dns2` | `8.8.8.8` / `8.8.4.4` | GPRS interface DNS |
| `net.ipv4.ip_no_pmtu_disc` | `0` | Path MTU discovery |
| `net.ipv4.route.flush` | `1` | Flush routing cache |
| `net.ipv4.tcp_ecn` | `0` | Disable ECN |
| `net.ipv4.tcp_fack` | `1` | Enable FACK |
| `net.ipv4.tcp_mem` | `187000 187000 187000` | TCP memory allocation |
| `net.ipv4.tcp_moderate_rcvbuf` | `1` | Auto-tune receive buffer |
| `net.ipv4.tcp_no_metrics_save` | `1` | Do not cache TCP metrics |
| `net.ipv4.tcp_rfc1337` | `1` | RFC 1337 TIME-WAIT protection |
| `net.ipv4.tcp_rmem` | `4096 39000 187000` | TCP read buffer |
| `net.ipv4.tcp_sack` | `1` | Enable Selective ACK |
| `net.ipv4.tcp_timestamps` | `1` | Enable TCP timestamps |
| `net.ipv4.tcp_window_scaling` | `1` | Enable window scaling |
| `net.ipv4.tcp_wmem` | `4096 39000 18700` | TCP write buffer |
| `ro.ril.hep` | `0` | 3G RIL tuning |
| `ro.ril.hsxpa` | `2` | Enable HSDPA & HSUPA |
| `ro.ril.gprsclass` | `12` | GPRS class 12 |
| `ro.ril.enable.dtm` | `1` | Dual Transfer Mode |
| `ro.ril.hsdpa.category` | `8` | HSDPA category |
| `ro.ril.enable.a53` | `1` | A5/3 ciphering |
| `ro.ril.enable.3g.prefix` | `1` | 3G network prefix |
| `ro.ril.htcmaskw1.bitmask` | `4294967295` | 3G bitmask |
| `ro.ril.htcmaskw1` | `14449` | 3G mask |
| `ro.ril.hsupa.category` | `6` | HSUPA category |

</details>

<details>
<summary><b>7. Audio Quality & Streaming</b></summary>

| Key | Value | Description |
| :--- | :--- | :--- |
| `af.resampler.quality` | `255` | Higher audio resampling quality |
| `mpq.audio.decode` | `true` | Enable MPQ audio decoding |
| `media.stagefright.enable-player` | `true` | Enable Stagefright media player |
| `media.stagefright.enable-meta` | `true` | Enable Stagefright metadata |
| `media.stagefright.enable-scan` | `true` | Enable Stagefright media scan |
| `media.stagefright.enable-http` | `true` | Enable Stagefright HTTP streaming |
| `media.stagefright.enable-aac` | `true` | Enable AAC support |
| `media.stagefright.enable-qcp` | `true` | Enable QCP support |
| `media.stagefright.enable-record` | `true` | Enable Stagefright recording |

</details>

<details>
<summary><b>8. Dalvik VM Tuning</b></summary>

| Key | Value | Description |
| :--- | :--- | :--- |
| `dalvik.vm.checkjni` | `false` | Disable Dalvik JNI checks |
| `dalvik.vm.dexopt-data-only` | `1` | Optimize dex data only |
| `dalvik.vm.heapstartsize` | `5m` | Initial VM heap size |
| `dalvik.vm.heapgrowthlimit` | `48m` | VM heap growth limit |
| `dalvik.vm.heapsize` | `64m` | Maximum VM heap size |
| `dalvik.vm.verify-bytecode` | `false` | Skip bytecode verification |
| `dalvik.vm.execution-mode` | `int:jit` | Enable JIT execution mode |
| `dalvik.vm.lockprof.threshold` | `250` | Lock profiling threshold |
| `dalvik.vm.dexopt-flags` | `m=v,o=y` | Dex optimization flags |
| `dalvik.vm.stack-trace-file` | `/data/anr/traces.txt` | ANR stack trace path |
| `dalvik.vm.jmiopts` | `forcecopy` | JNI optimization option |

</details>

<details>
<summary><b>9. System, Privacy, Auto-Rotate & Misc</b></summary>

| Key | Value | Description |
| :--- | :--- | :--- |
| `ring.delay` | `0` | Remove incoming call ring delay |
| `ro.lge.proximity.delay` | `25` | Reduce black-screen delay after calls |
| `mot.proximity.delay` | `25` | Reduce black-screen delay after calls (Motorola) |
| `profiler.force_disable_err_rpt` | `1` | Disable automatic crash error reports |
| `profiler.force_disable_ulog` | `1` | Disable usage logging |
| `ro.kernel.checkjni` | `0` | Disable kernel JNI check |
| `ro.kernel.android.checkjni` | `0` | Disable Android kernel JNI check |
| `persist.android.strictmode` | `0` | Disable StrictMode |
| `ro.com.google.locationfeatures` | `0` | Disable Google location features |
| `ro.com.google.networklocation` | `0` | Disable network location |
| `ro.config.nocheckin` | `1` | Disable usage data check-in |
| `persist.adb.notify` | `0` | Hide ADB USB debugging notification |
| `lockscreen.rot_override` | `true` | Force lockscreen auto-rotate (`false` to disable) |
| `log.tag.launcher_force_rotate` | `VERBOSE` | Force launcher auto-rotate (delete key to disable) |
| `ro.mot.buttonlight.timeout` | `0` | Keep hardware key backlight on (`1` to disable) |
| `ro.gsm.2nd_data_retry_config` | `max_retries=4,8000,8000,8000,8000` | Retry SMS/MMS 4 times every 8s |

</details>

---

<a id="tiếng-việt"></a>

## Tiếng Việt

Tổng hợp các mã tinh chỉnh **SetEdit (Settings Database Editor)** và `adb shell` cho Android giúp **tối ưu hiệu năng chơi game, tăng tốc GPU, tăng độ mượt cảm ứng, tiết kiệm pin và tối ưu mạng**.

### Lưu Ý Quan Trọng Trước Khi Áp Dụng

- **Không bắt buộc Root:** Đa số các lệnh trong **System table** có thể áp dụng trực tiếp qua app SetEdit hoặc `adb shell`.
- **Chọn đúng bảng:** Trong SetEdit, chọn **System table** (`system`) → nhấn **Add new setting** → nhập **Key** rồi nhập **Value**.
- **Tránh mất code khi xóa SetEdit:** Nếu gỡ ứng dụng SetEdit, một số máy có thể bị mất các tweak đã thêm. Nếu nhập qua `adb shell settings put system <key> <value>` thì sẽ giữ nguyên khi gỡ app.
- **Khởi động lại máy:** Sau khi nhập xong các tweak, hãy **khởi động lại (reboot)** để hệ thống áp dụng.
- **Tương thích thiết bị:** Các thuộc tính dạng `ro.*`, `dalvik.vm.*`, `net.*` vốn xuất phát từ `build.prop` (hiệu quả tùy dòng máy / phiên bản Android / quyền root). Nên ghi chú lại giá trị cũ trước khi chỉnh.

### Danh Sách Tweaks Theo Nhóm

<details>
<summary><b>1. Tối Ưu Tốc Độ Khởi Động</b></summary>

| Key | Value | Ghi chú |
| :--- | :--- | :--- |
| `ro.config.hw_quickpoweron` | `true` | Bật khởi động nhanh trên máy hỗ trợ |
| `boot.fps` | `25` | Tốc độ khung hình khi khởi động (`15`–`25`) |
| `debug.sf.nobootanimation` | `1` | Tắt animation khởi động để vào máy nhanh hơn |

</details>

<details>
<summary><b>2. Tối Ưu Chơi Game & Tăng FPS</b></summary>

| Key | Value | Ghi chú |
| :--- | :--- | :--- |
| `debug.enabletr` | `true` | Bật lọc ảnh mượt hơn |
| `debug.qctwa.preservebuf` | `1` | Giữ bộ đệm render ổn định |
| `dev.pm.dyn_samplingrate` | `1` | Điều chỉnh tốc độ lấy mẫu động |
| `video.accelerate.hw` | `1` | Tăng tốc phần cứng video |
| `debug.overlayui.enable` | `1` | Bật lớp phủ UI phần cứng |
| `debug.egl.hw` | `1` | Render EGL bằng phần cứng |
| `debug.egl.profiler` | `1` | Bật bộ đo EGL |
| `debug.sf.hw` | `1` | Render SurfaceFlinger bằng phần cứng |
| `debug.composition.type` | `gpu` | Ưu tiên GPU xử lý khung hình (`gpu` hoặc `c2d`) |
| `debug.performance.tuning` | `1` | Bật tinh chỉnh hiệu suất |
| `Logcat.live` | `disable` | Tắt ghi log nền giảm tải CPU |
| `debug.gr.swapinterval` | `0` | Bỏ giới hạn FPS *(có thể không ổn định trên một số máy)* |
| `persist.sys.NV_FPSLIMIT` | `60` | Giới hạn FPS (dòng chip Tegra / tương thích) |
| `persist.sys.NV_POWERMODE` | `1` | Chế độ hiệu năng nguồn |
| `persist.sys.NV_PROFVER` | `15` | Phiên bản profile |
| `persist.sys.NV_STEREOCTRL` | `0` | Tắt điều khiển stereo |
| `persist.sys.NV_STEREOSEPCHG` | `0` | Tắt đổi tách stereo |
| `persist.sys.NV_STEREOSEP` | `20` | Giá trị tách stereo |
| `persist.sys.purgeable_assets` | `1` | Cho phép giải phóng tài nguyên RAM khi cần |
| `ro.vold.umsdirtyratio` | `20` | Tối ưu bộ đệm ghi dữ liệu |
| `ro.fb.mode` | `1` | Chế độ framebuffer |
| `persist.sys.ui.hw` | `1` | Render giao diện bằng phần cứng |
| `ro.sf.compbypass.enable` | `1` | Tối ưu bỏ qua lớp dựng trung gian |
| `persist.sys.composition.type` | `c2d` | Kiểu dựng hình hệ thống |
| `ro.media.dec.jpeg.memcap` | `8000000` | Giới hạn RAM giải mã JPEG |
| `ro.media.enc.hprof.vid.bps` | `8000000` | Bitrate mã hóa video |
| `ro.media.dec.aud.wma.enabled` | `1` | Bật giải mã âm thanh WMA |
| `ro.media.dec.vid.wmv.enabled` | `1` | Bật giải mã video WMV |
| `ro.media.cam.preview.fps` | `0` | FPS preview camera |
| `ro.media.codec_priority_for_thumb` | `so` | Ưu tiên codec tạo thumbnail |

</details>

<details>
<summary><b>3. Tăng Tốc GPU</b></summary>

| Key | Value | Ghi chú |
| :--- | :--- | :--- |
| `debug.qc.hardware` | `true` | Tăng tốc phần cứng Qualcomm |
| `debug.qctwa.statusbar` | `1` | Tối ưu thanh trạng thái |
| `debug.qctwa.preservebuf` | `1` | Giữ bộ đệm GPU |
| `debug.composition.type` | `gpu` | Dùng GPU dựng giao diện |
| `hw3d.force` | `1` | Ép render 3D bằng phần cứng |
| `hwui.render_dirty_regions` | `false` | Giảm vẽ lại vùng thừa |
| `hwui.disable_vsync` | `true` | Tắt VSync của HWUI |

</details>

<details>
<summary><b>4. Màn Hình, DPI & Độ Nhạy Cảm Ứng</b></summary>

| Key | Value | Ghi chú |
| :--- | :--- | :--- |
| `windowsmgr.max_events_per_sec` | `100` | Tăng độ nhạy cuộn & cảm ứng |
| `fod_animation_type` | `4` | Tắt / giảm hoạt ảnh vân tay dưới màn hình |
| `display_density_forced` | `209` | Ép mật độ hiển thị |
| `ro.sf.lcd_density` | `240` / `420` | Chỉnh DPI màn hình (`240` thu nhỏ, `420` mặc định phổ biến) |
| `persist.sys.use_dithering` | `1` | Hiển thị màu mượt hơn *(có thể giảm nhẹ FPS)* |
| `haptic_feedback_enabled` | `0` / `1` | `0` để tắt rung phản hồi, `1` để bật |
| `haptic_feedback_intensity` | `1` | Cường độ rung phản hồi |

</details>

<details>
<summary><b>5. Tiết Kiệm Pin & RAM</b></summary>

| Key | Value | Ghi chú |
| :--- | :--- | :--- |
| `wifi.supplicant_scan_interval` | `120` | Giãn thời gian quét Wi-Fi nền (giảm hao pin & % CPU) |
| `pm.sleep_mode` | `1` | Bật chế độ ngủ sâu tiết kiệm pin |
| `power_supply.wakeup` | `enable` | Quản lý đánh thức nguồn |
| `ro.mot.eri.losalert.delay` | `1000` | Độ trễ cảnh báo mạng |
| `ro.ril.power_collapse` | `1` | Tiết kiệm pin sóng RIL |
| `ro.ril.disable.power.collapse` | `0` | Cho phép RIL vào chế độ nghỉ |
| `ro.HOME_APP_ADJ` | `1` | Giữ launcher ổn định trong RAM |

</details>

<details>
<summary><b>6. Tối Ưu Wi-Fi, Tốc Độ Tải, DNS & Sóng 3G</b></summary>

| Key | Value | Ghi chú |
| :--- | :--- | :--- |
| `net.tcp.buffersize.default` | `4096,87380,256960,4096,16384,256960` | Bộ đệm TCP mặc định |
| `net.tcp.buffersize.wifi` | `4096,87380,256960,4096,16384,256960` | Bộ đệm TCP Wi-Fi |
| `net.tcp.buffersize.umts` | `4096,87380,256960,4096,16384,256960` | Bộ đệm TCP UMTS |
| `net.tcp.buffersize.gprs` | `4096,87380,256960,4096,16384,256960` | Bộ đệm TCP GPRS |
| `net.tcp.buffersize.edge` | `4096,87380,256960,4096,16384,256960` | Bộ đệm TCP EDGE |
| `net.tcp.buffersize.hspa` | `6144,87380,524288,6144,16384,262144` | Bộ đệm TCP HSPA |
| `net.tcp.buffersize.lte` | `524288,1048576,2097152,524288,1048576,2097152` | Bộ đệm TCP LTE |
| `net.tcp.buffersize.hsdpa` | `6144,87380,1048576,6144,87380,1048576` | Bộ đệm TCP HSDPA |
| `net.tcp.buffersize.evdo_b` | `6144,87380,1048576,6144,87380,1048576` | Bộ đệm TCP EVDO-B |
| `net.dns1` / `net.dns2` | `8.8.8.8` / `8.8.4.4` | DNS Google |
| `net.rmnet0.dns1` / `net.rmnet0.dns2` | `8.8.8.8` / `8.8.4.4` | DNS mạng di động |
| `net.ppp0.dns1` / `net.ppp0.dns2` | `8.8.8.8` / `8.8.4.4` | DNS PPP |
| `net.wlan0.dns1` / `net.wlan0.dns2` | `8.8.8.8` / `8.8.4.4` | DNS Wi-Fi |
| `net.eth0.dns1` / `net.eth0.dns2` | `8.8.8.8` / `8.8.4.4` | DNS Ethernet |
| `net.gprs.dns1` / `net.gprs.dns2` | `8.8.8.8` / `8.8.4.4` | DNS GPRS |
| `net.ipv4.ip_no_pmtu_disc` | `0` | Tinh chỉnh PMTU Wi-Fi |
| `net.ipv4.route.flush` | `1` | Làm mới bảng định tuyến |
| `net.ipv4.tcp_ecn` | `0` | Tắt ECN |
| `net.ipv4.tcp_fack` | `1` | Bật FACK |
| `net.ipv4.tcp_mem` | `187000 187000 187000` | Bộ nhớ TCP |
| `net.ipv4.tcp_moderate_rcvbuf` | `1` | Tự cân chỉnh bộ đệm nhận |
| `net.ipv4.tcp_no_metrics_save` | `1` | Không lưu metrics TCP cũ |
| `net.ipv4.tcp_rfc1337` | `1` | Bảo vệ TIME-WAIT |
| `net.ipv4.tcp_rmem` | `4096 39000 187000` | Bộ đệm đọc TCP |
| `net.ipv4.tcp_sack` | `1` | Bật Selective ACK |
| `net.ipv4.tcp_timestamps` | `1` | Bật TCP timestamps |
| `net.ipv4.tcp_window_scaling` | `1` | Bật mở rộng cửa sổ TCP |
| `net.ipv4.tcp_wmem` | `4096 39000 18700` | Bộ đệm ghi TCP |
| `ro.ril.hep` .. `ro.ril.hsupa.category` | *(xem bảng EN)* | Tối ưu sóng 3G |

</details>

<details>
<summary><b>7. Âm Thanh & Streaming</b></summary>

| Key | Value | Ghi chú |
| :--- | :--- | :--- |
| `af.resampler.quality` | `255` | Tăng chất lượng đầu ra âm thanh |
| `mpq.audio.decode` | `true` | Giải mã âm thanh MPQ |
| `media.stagefright.enable-player` | `true` | Tối ưu trình phát Stagefright |
| `media.stagefright.enable-meta` | `true` | Tối ưu metadata |
| `media.stagefright.enable-scan` | `true` | Tối ưu quét media |
| `media.stagefright.enable-http` | `true` | Tối ưu stream HTTP |
| `media.stagefright.enable-aac` | `true` | Hỗ trợ AAC |
| `media.stagefright.enable-qcp` | `true` | Hỗ trợ QCP |
| `media.stagefright.enable-record` | `true` | Tối ưu ghi hình / chia sẻ màn hình |

</details>

<details>
<summary><b>8. Dalvik Virtual Machine</b></summary>

| Key | Value | Ghi chú |
| :--- | :--- | :--- |
| `dalvik.vm.checkjni` | `false` | Tắt kiểm tra JNI |
| `dalvik.vm.dexopt-data-only` | `1` | Tối ưu dex |
| `dalvik.vm.heapstartsize` | `5m` | Heap khởi đầu |
| `dalvik.vm.heapgrowthlimit` | `48m` | Giới hạn tăng heap |
| `dalvik.vm.heapsize` | `64m` | Heap tối đa |
| `dalvik.vm.verify-bytecode` | `false` | Bỏ qua xác minh bytecode |
| `dalvik.vm.execution-mode` | `int:jit` | Chế độ JIT |
| `dalvik.vm.lockprof.threshold` | `250` | Ngưỡng lock profiler |
| `dalvik.vm.dexopt-flags` | `m=v,o=y` | Cờ tối ưu dex |
| `dalvik.vm.stack-trace-file` | `/data/anr/traces.txt` | Đường dẫn trace ANR |
| `dalvik.vm.jmiopts` | `forcecopy` | Tùy chọn JNI |

</details>

<details>
<summary><b>9. Hệ Thống, Riêng Tư, Tự Xoay & Khác</b></summary>

| Key | Value | Ghi chú |
| :--- | :--- | :--- |
| `ring.delay` | `0` | Bỏ độ trễ chuông cuộc gọi đến |
| `ro.lge.proximity.delay` | `25` | Giảm lỗi đen màn hình sau cuộc gọi |
| `mot.proximity.delay` | `25` | Giảm lỗi đen màn hình sau cuộc gọi |
| `profiler.force_disable_err_rpt` | `1` | Tắt tự gửi báo cáo lỗi |
| `profiler.force_disable_ulog` | `1` | Tắt ghi nhận nhật ký sử dụng |
| `ro.kernel.checkjni` | `0` | Tắt tự kiểm tra lỗi JNI kernel |
| `ro.kernel.android.checkjni` | `0` | Tắt tự kiểm tra lỗi JNI Android |
| `persist.android.strictmode` | `0` | Tắt chế độ StrictMode |
| `ro.com.google.locationfeatures` | `0` | Tắt tính năng định vị |
| `ro.com.google.networklocation` | `0` | Tắt định vị qua mạng |
| `ro.config.nocheckin` | `1` | Tắt gửi dữ liệu sử dụng |
| `persist.adb.notify` | `0` | Tắt thông báo khi kết nối ADB |
| `lockscreen.rot_override` | `true` | Bật tự xoay màn hình khóa (`false` để tắt) |
| `log.tag.launcher_force_rotate` | `VERBOSE` | Bật tự xoay màn hình chính (xóa key để tắt) |
| `ro.mot.buttonlight.timeout` | `0` | Giữ đèn phím sáng khi bật màn hình (`1` để tắt) |
| `ro.gsm.2nd_data_retry_config` | `max_retries=4,8000,8000,8000,8000` | Thử lại gửi SMS/MMS 4 lần mỗi 8 giây |

</details>

---

### Channel / Credits

- Compiled & maintained by **Osteup** ([YouTube Channel](https://www.youtube.com/channel/UCqnb_ntxhhG_js7OdiSGs1A))
- Thank you for visiting!
