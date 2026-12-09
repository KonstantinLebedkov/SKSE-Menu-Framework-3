# HUD callback lifecycle fix for SKSE Menu Framework 3.24

Version **1.0.6** ports the HUD callback lifecycle fix to SKSE Menu Framework **3.24**. The modified DLL reports version **3.14.0.5** and preserves the 3.24 export names and ordinals, including `OpenMainMenu` and `CloseMainMenu`. The installer requires the original 3.24 package for its resources.

The port uses the HUD implementation shipped in 1.0.5. It publishes complete callbacks, synchronizes registration and removal with rendering, and rejects null callbacks. External removal waits for an active callback to finish. A callback can unregister itself without waiting on its own execution.

The plugin declares Address Library support and leaves the minimum SKSE version unset. Use the SKSE build and address data for the installed Skyrim runtime. Native regression tests and the four hook locations on Skyrim 1.7.104 were checked offline.

The [source release](https://github.com/KonstantinLebedkov/SKSE-Menu-Framework-3/releases/tag/hud-lifecycle-fix-v1.0.6) includes the corresponding source archive, build instructions, and test harness. The Framework base is [upstream commit `a63fb6c`](https://github.com/QTR-Modding/SKSE-Menu-Framework-3/tree/a63fb6c8e40cd12e9f835c731db8703f84a5c564). See the [credits](HUD-LIFECYCLE-CREDITS.md) and [GPLv3 license](LICENSE).
