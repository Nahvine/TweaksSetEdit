# SetEdit Tweaks Quick Cheatsheet

Compact key-value list from [`README.md`](./README.md) for quick copy-paste into **SetEdit (System Table)** or `adb shell settings put system <key> <value>`.

## Boot / Startup
```ini
ro.config.hw_quickpoweron=true
boot.fps=25
debug.sf.nobootanimation=1
```

## Gaming & GPU Acceleration
```ini
debug.enabletr=true
debug.qctwa.preservebuf=1
dev.pm.dyn_samplingrate=1
video.accelerate.hw=1
debug.overlayui.enable=1
debug.egl.hw=1
debug.egl.profiler=1
debug.sf.hw=1
debug.composition.type=gpu
debug.performance.tuning=1
Logcat.live=disable
debug.qc.hardware=true
debug.qctwa.statusbar=1
hw3d.force=1
hwui.render_dirty_regions=false
hwui.disable_vsync=true
debug.gr.swapinterval=0
persist.sys.NV_FPSLIMIT=60
persist.sys.NV_POWERMODE=1
persist.sys.NV_PROFVER=15
persist.sys.NV_STEREOCTRL=0
persist.sys.NV_STEREOSEPCHG=0
persist.sys.NV_STEREOSEP=20
persist.sys.purgeable_assets=1
ro.vold.umsdirtyratio=20
ro.fb.mode=1
persist.sys.ui.hw=1
ro.sf.compbypass.enable=1
persist.sys.composition.type=c2d
```

## Display & Touch
```ini
windowsmgr.max_events_per_sec=100
fod_animation_type=4
display_density_forced=209
ro.sf.lcd_density=420
persist.sys.use_dithering=1
haptic_feedback_enabled=0
haptic_feedback_intensity=1
```

## Battery & Memory
```ini
wifi.supplicant_scan_interval=120
pm.sleep_mode=1
power_supply.wakeup=enable
ro.mot.eri.losalert.delay=1000
ro.ril.power_collapse=1
ro.ril.disable.power.collapse=0
ro.HOME_APP_ADJ=1
```

## Network, Wi-Fi & DNS
```ini
net.tcp.buffersize.default=4096,87380,256960,4096,16384,256960
net.tcp.buffersize.wifi=4096,87380,256960,4096,16384,256960
net.tcp.buffersize.umts=4096,87380,256960,4096,16384,256960
net.tcp.buffersize.gprs=4096,87380,256960,4096,16384,256960
net.tcp.buffersize.edge=4096,87380,256960,4096,16384,256960
net.tcp.buffersize.hspa=6144,87380,524288,6144,16384,262144
net.tcp.buffersize.lte=524288,1048576,2097152,524288,1048576,2097152
net.tcp.buffersize.hsdpa=6144,87380,1048576,6144,87380,1048576
net.tcp.buffersize.evdo_b=6144,87380,1048576,6144,87380,1048576
net.dns1=8.8.8.8
net.dns2=8.8.4.4
net.rmnet0.dns1=8.8.8.8
net.rmnet0.dns2=8.8.4.4
net.ppp0.dns1=8.8.8.8
net.ppp0.dns2=8.8.4.4
net.wlan0.dns1=8.8.8.8
net.wlan0.dns2=8.8.4.4
net.eth0.dns1=8.8.8.8
net.eth0.dns2=8.8.4.4
net.gprs.dns1=8.8.8.8
net.gprs.dns2=8.8.4.4
net.ipv4.ip_no_pmtu_disc=0
net.ipv4.route.flush=1
net.ipv4.tcp_ecn=0
net.ipv4.tcp_fack=1
net.ipv4.tcp_mem=187000 187000 187000
net.ipv4.tcp_moderate_rcvbuf=1
net.ipv4.tcp_no_metrics_save=1
net.ipv4.tcp_rfc1337=1
net.ipv4.tcp_rmem=4096 39000 187000
net.ipv4.tcp_sack=1
net.ipv4.tcp_timestamps=1
net.ipv4.tcp_window_scaling=1
net.ipv4.tcp_wmem=4096 39000 18700
ro.ril.hep=0
ro.ril.hsxpa=2
ro.ril.gprsclass=12
ro.ril.enable.dtm=1
ro.ril.hsdpa.category=8
ro.ril.enable.a53=1
ro.ril.enable.3g.prefix=1
ro.ril.htcmaskw1.bitmask=4294967295
ro.ril.htcmaskw1=14449
ro.ril.hsupa.category=6
```

## Audio & Media
```ini
af.resampler.quality=255
mpq.audio.decode=true
media.stagefright.enable-player=true
media.stagefright.enable-meta=true
media.stagefright.enable-scan=true
media.stagefright.enable-http=true
media.stagefright.enable-aac=true
media.stagefright.enable-qcp=true
media.stagefright.enable-record=true
ro.media.dec.jpeg.memcap=8000000
ro.media.enc.hprof.vid.bps=8000000
ro.media.dec.aud.wma.enabled=1
ro.media.dec.vid.wmv.enabled=1
ro.media.cam.preview.fps=0
ro.media.codec_priority_for_thumb=so
```

## Dalvik VM & Misc
```ini
dalvik.vm.checkjni=false
dalvik.vm.dexopt-data-only=1
dalvik.vm.heapstartsize=5m
dalvik.vm.heapgrowthlimit=48m
dalvik.vm.heapsize=64m
dalvik.vm.verify-bytecode=false
dalvik.vm.execution-mode=int:jit
dalvik.vm.lockprof.threshold=250
dalvik.vm.dexopt-flags=m=v,o=y
dalvik.vm.stack-trace-file=/data/anr/traces.txt
dalvik.vm.jmiopts=forcecopy
ring.delay=0
ro.lge.proximity.delay=25
mot.proximity.delay=25
profiler.force_disable_err_rpt=1
profiler.force_disable_ulog=1
ro.kernel.checkjni=0
ro.kernel.android.checkjni=0
persist.android.strictmode=0
ro.com.google.locationfeatures=0
ro.com.google.networklocation=0
ro.config.nocheckin=1
persist.adb.notify=0
lockscreen.rot_override=true
log.tag.launcher_force_rotate=VERBOSE
ro.mot.buttonlight.timeout=0
ro.gsm.2nd_data_retry_config=max_retries=4,8000,8000,8000,8000
```
