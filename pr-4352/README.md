# #4352: give back the GPU memory Dawn keeps once Skia is idle

[wcandillon/react-native-skia#4352](https://github.com/wcandillon/react-native-skia/pull/4352)

Release builds of the example app, arm64-v8a, and on iOS a Release build for the iPad, from a clone set up as [`packages/skia/CONTRIBUTING.md`](https://github.com/wcandillon/react-native-skia/blob/main/packages/skia/CONTRIBUTING.md): `main` at `caa24586b` and this PR at `61d425770`, each with `dawn-memory.patch`; this PR's builds also with `pass-probe.patch`.

| File | What it is |
| --- | --- |
| `ReleaseBench.tsx` | the screen: per arm, 96 cycles of 120 `<Canvas>` of 40 pt mounted for 500 ms and unmounted for 100 ms, then idle. 8 s after the last unmount it logs `BENCH memory-unmounted arm=<arm>-after`, where EGL is read; 40 s later it logs Dawn's account as held, then asks Dawn and logs the account again. The arms are plain views, canvases, blurred canvases and plain views again, or with `BENCH_ARMS="none canvas-webgpu"` canvases beside a WebGPU triangle drawing on `Skia.getNativeDevice()` |
| `release-bench.js` | the entry file that registers the screen |
| `dawn-memory.patch` | `Skia.gpu.__memory(reduce)`: Dawn's allocated and used bytes and the Graphite context's cache; with `reduce` true, after calling `ReduceMemoryUsage` again while it returns true, 25 ms apart, ticking the device in between |
| `pass-probe.patch` | a `RELEASE_ROUND` log line per pass `RNSkGpuPurge` runs: `outcome` `again` where Dawn says more remains and `done` where it does not, `lockedUs` the pass's time, and `request` 1 for a purge asked now, 0 for a release once idle |
| `background-probe-ios.patch` | iOS, this PR alone, in place of both patches: `dawn-memory.patch`'s `__memory` and `pass-probe.patch`'s lines with `foreground` per pass, `Skia.gpu.__rounds()` handing the bench the passes and when the app left for the background and came back, and a background task keeping the process 15 s in the background; with `BENCH_BACKGROUND_ARM` set, the bench's last arm asks to be sent to the background while a canvas still draws |

`../captures/pr-4352-release-bench-*-61d425770-*.txt` hold each run's readings: `dumpsys meminfo`'s EGL mtrack at every marker with the time the reading began, and the bench's and the probe's log lines, on the logcat clock. The iPad's, `ipad` in their names, hold the bench's lines alone, on the app's clock.
