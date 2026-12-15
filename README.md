<h1 align="center">Maxon Redshift 2025 - GPU Renderer on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-44cc11?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Maxon Redshift 2025 - path tracing, GPU denoising, AOV output, multi-GPU rendering</i></p>

<p align="center"><img src="./assets/cover.png" alt="Maxon Redshift 2025 on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Get It for Windows 10/11</h2>
​
<p align="center">
  <a href="https://prasetyo-white.github.io/maxon-redshift-2025/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added Redshift RenderView progressive previews that refresh while the bucket render is still in flight, with a resolution scale slider in the viewport toolbar.
* Improved OptiX denoiser throughput on RTX 40 series cards, cutting denoise time by roughly 20 percent on 4K frames.
* Fixed AOV output writing empty EXR passes when Cryptomatte IDs were enabled alongside a multi-layer exr.
* Removed the legacy 32-bit point cache reader from the Geometry node cache menu; existing scenes fall back to the 64-bit reader automatically.
* Updated the bundled OCIO config to ACES 1.3, with automatic remapping of existing linear and sRGB color management settings.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2025.4.2 | 2025-11-18 | RenderView progressive preview, OptiX denoiser speedup, AOV fix |
| 2025.4.1 | 2025-10-07 | Multi-GPU load balancing, EXR layer naming, viewport crash fix |
| 2025.4.0 | 2025-08-26 | OCIO 1.3 update, new hair BSDF, 32-bit cache removed |
| 2025.3.3 | 2025-07-15 | Material override fix, faster scene sync, Redshift proxies |
| 2025.3.2 | 2025-05-29 | Volumetric performance, denoiser memory reduction, R21 fixes |

## Core features

* GPU path tracing on NVIDIA and AMD cards, with CPU fallback for look development.
* Multi-GPU rendering with per-device memory budgeting and tile scheduling.
* Production denoising through OptiX and OpenImageDenoise, selectable per render view.
* AOV output to EXR, including Cryptomatte, depth, motion vectors and material passes.
* Procedural shading network with OSL support and node-based material overrides.
* Integration with Cinema 4D, Maya, Blender, Houdini and 3ds Max on Windows.
* Render queue and command line renderer for batch and farm jobs.
* Redshift proxy export for scattering heavy geometry across frames.

## Migration from previous versions

Scenes saved in 2024.x open in 2025 with materials and lights intact. The legacy 32-bit point cache reader is gone, so caches produced before 2023 must be re-exported. The OCIO configuration moves from `C:\ProgramData\Redshift\ocio` to `C:\ProgramData\Redshift\color`, and custom transforms in the old folder need to be copied across. Renamed render settings keys mean saved presets authored in 2024.x should be recreated rather than imported.

Back up your preferences folder at `C:\Users\<user>\AppData\Roaming\Redshift` before upgrading, then install 2025 over the existing version and delete the old `ocio` directory. After launch, open the Color Management preferences page and confirm the ACES 1.3 config is active, then re-export any point caches older than 2023 and re-save render presets.
​
## FAQ

### How do multi-GPU settings carry over after the upgrade?

Per-device enable flags and memory limits are stored in the user preferences file, so they persist across the install. Opens the Redshift System preferences page after upgrading to confirm each GPU is still checked and that the memory limit has not been reset to default.

### Can I keep rendering with 2024.x while 2025 is installed?

Yes. 2025 installs into a separate folder and registers its own renderer entry, so 2024.x remains launchable from the Windows Start menu. Plugins for both versions can coexist, but only one renderer should be active in a host application at a time.
​
### Why do my old point caches disappear from the Geometry cache menu?

The 32-bit cache reader was removed in 2025.4.0. Re-export those caches from the source scene using the current 64-bit writer, or load them into a host application that can still convert the format before importing into 2025.

### Where are render logs written now?

Logs stay in `C:\Users\<user>\AppData\Local\Redshift\log`, with the file name prefixed by the host application. The RenderView also keeps a session log accessible from the viewport's Help menu for the current render only.

## Notes

Maxon and Redshift are trademarks of Maxon Computer GmbH. Windows is a trademark of Microsoft Corporation. Version numbers, dates and release highlights listed here describe the 2025 release line of Maxon Redshift and are subject to change by the vendor.

<!-- m:78db319267 -->
