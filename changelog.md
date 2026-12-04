# Fortnite 120Hz Boost & CPU Optimizer - Changelog

## [v1.1.1] - 2026-12-04

- **Auto-Unlock & UID Mismatch Guard on Uninstall/Reinstall**: Added `guard_stale_immutable()` in `fortnite_watcher.sh` and pre-deploy UID checks in `apply_fortnite_opt.sh`. Automatically runs `chattr -i` if `com.epicgames.fortnite` is uninstalled (preventing locked leftover files that break future reinstalls with `Permission denied`), and repairs `chown` ownership + re-applies config if a reinstall assigns a new app UID.

## [v1.1.0] - 2026-11-29

- **Real SM8750 WALT Scheduler Tuning (Fixes broken `scx` paths)**: Replaced non-existent `policy*/scx/target_loads` writes with verified kernel `6.6.118` WALT tunables (`policy0/walt/hispeed_freq=2400000`, `policy6/walt/hispeed_freq=3283200`, `hispeed_load=75`, `sched_downmigrate=55`, `sched_lib_name=libUnreal.so`, `sched_lib_mask_force=255`).
- **Unlock `policy0` 3.53GHz & Expand Cooling Reset**: Removed `3.07GHz` cap on Oryon-L (`policy0`) to cut `RHIThreadTime` frame drops (identified as 70.8% of >10ms drops in 20-min BR telemetry), and cleared cooling devices `8, 9, 31, 32, 33, 34, 36`.
- **`core_ctl` / `bus_dcvs` / Adreno 830 / Swap Optimizations**: Keeps all 8 cores unpaused (`core_ctl/min_cpus` `6`/`2`), raises `DDR`/`LLCC` `boost_freq` (`3686000`/`1066000`), sets Adreno 830 `min_pwrlevel=8` (`525MHz`) + `idle_timer=10000`, and lowers `vm.swappiness=10` while gaming (curbing 429–468MB zRAM swap thrash) with full idle restore on exit.

## [v1.0.1] - 2026-11-28

- **Fix Post-Reboot PID Reuse**: Clears stale `fortnite_120hz_boost.pid` in `service.sh` and verifies `/proc/$OLD_PID/cmdline` in `fortnite_watcher.sh` so an unrelated post-reboot PID never blocks watcher startup.
- **SukiSU / KernelSU Verified**: Tested and verified under SukiSU (`ksud`) alongside `OnePlus-Pad-90W-Smart-Charge` `v3.4.2`.

## [v1.0.0] - 2026-11-25

- Initial release for OnePlus Pad 3 (`OPD2415` / Snapdragon 8 Elite `SM8750`).
- **144Hz -> 120Hz Half-Rate Lock Fix**: Bind-mounts `refresh_rate_config.xml` (`rateId="3-3-3-3"`, `disableViewOverride="true"`, `adfr="false"`) and `thermallevel_to_fps.xml` (144 -> 120), preventing UE5 VSYNC 72 FPS halving.
- **CPU / Scheduler / GPU Tuning**: State-driven `fortnite_watcher.sh` unlocks `policy6` Prime cluster (4.32GHz) with thermal-balanced `policy0` (3.07GHz), `scx/target_loads=72`, full `0-7` cpuset, `uclamp` latency sensitivity, full Adreno 830 dynamic range, and 540Hz esports raw touch.
- **CE-Safe Config Overrides**: Waits for `sys.user.0.ce_available=true`, patches `GameUserSettings.ini` in-place preserving user HUD/account data and locks with `chattr +i`, plus `DeviceProfiles.ini`, `Engine.ini`, `Scalability.ini`, and `UECommandLine.txt`.
- **90W Smart Charge Synergy**: Designed to run seamlessly alongside [OnePlus-Pad-90W-Smart-Charge](https://github.com/NinjaDraco/OnePlus-Pad-90W-Smart-Charge) (`v3.4.0+`) without bind-mount or CPU scaling conflicts, and cleans up legacy `fortnite_root_optimizer` on install.
