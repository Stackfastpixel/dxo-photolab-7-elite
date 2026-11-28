<h1 align="center">Dxo Photolab 7 Elite - RAW Photo Editing and Optics Correction on Windows 10/11</h1>

<p align="center"><i>Desktop RAW workflow application with DeepPRIME noise reduction, DxO optical modules and local adjustment masks. This page documents paths, settings, format behavior, shortcuts and CLI flags for photographers, retouchers and print/prepress operators running it on Windows 10 and 11.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-dc2626?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Dxo Photolab 7 Elite on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://stackfastpixel.github.io/dxo-photolab-7-elite/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#format-comparison">Format Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

DxO PhotoLab 7 Elite is a non-destructive RAW converter and image editor for Windows. The Elite edition unlocks the full DxO Optics Module set, DeepPRIME XD denoising, and the complete DxO FilmPack and ViewPoint feature sets when those licenses are active on the same machine.

### What It Does

Reads camera RAW files, applies lens and body corrections from downloaded optical modules, then routes the image through denoising, local adjustments and color grading before export. Adjustments are stored as sidecar data or inside the catalog rather than baked into the source file.

### Who It Is For

Photographers working high-ISO or wide-aperture captures, retouchers who need mask-based local corrections, and prepress staff exporting to TIFF or DNG for offset and inkjet output. It assumes a calibrated display and a machine with a discrete GPU for DeepPRIME passes.

### What Ships in the Build

The installer deploys the main editor, the DxO Optics Module downloader, the FilmPack and ViewPoint plug-in bridges, and a headless export helper used for batch rendering. Optical modules are downloaded per camera/lens pair after first launch, not bundled.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 version 21H2 (64-bit) | Windows 11 23H2 or later |
| CPU | Intel Core i5 6th gen or AMD Ryzen 5 1600 | Intel Core i7 10th gen or AMD Ryzen 7 5800X |
| RAM | 8 GB | 16 GB or more for 45 MP+ RAW |
| GPU / display | DirectX 12 GPU, 2 GB VRAM, 1920x1080 | DirectX 12 GPU, 4 GB+ VRAM, 2560x1440 calibrated wide-gamut |
| Storage | 10 GB free for install plus module cache | NVMe SSD, 40 GB+ free for catalog and exports |
| Camera support | Any body covered by a current DxO Optics Module | Body plus lens pair with module downloaded before editing |

## Key Features

* **DeepPRIME and DeepPRIME XD**, removes luminance and chrominance noise from high-ISO RAW at the demosaic stage rather than post-conversion.
* **DxO Optics Module correction**, applies per-lens distortion, vignetting, chromatic aberration and sharpening profiles measured in the lab.
* **Local adjustments with U Point**, places control points and graduated masks that sample color and luminance without painted selections.
* **Smart Lighting and ClearView Plus**, rebalances dynamic range and removes atmospheric haze with adjustable intensity.
* **DxO FilmPack integration**, applies film stock color renderings and grain as a non-destructive layer.
* **DxO ViewPoint geometry tools**, corrects keystone, volume deformation and horizon using the lens module data.
* **Batch export to JPEG, TIFF, DNG and linear DNG**, renders selections, projects or the full folder with per-format presets.
* **Color and DCP profile management**, loads camera profiles and DCP files, applies soft proofing against an ICC output profile.

## Configuration

| Path | Purpose |
|------|---------|
| `%LOCALAPPDATA%\DxO\DxO PhotoLab 7\` | Working cache, preview thumbnails, GPU shader cache |
| `%APPDATA%\DxO\DxO PhotoLab 7\` | Per-user preferences, workspace layout, recent paths |
| `%PROGRAMDATA%\DxO\OpticsModules\` | Downloaded camera and lens optical modules shared by all users |
| `%LOCALAPPDATA%\DxO\DxO PhotoLab 7\Database\` | Local catalog database when using folder-based projects |
| `%PROGRAMDATA%\DxO\Licenses\` | Machine-scoped license and activation records |
| `%APPDATA%\DxO\DxO PhotoLab 7\Logs\` | Diagnostic logs for export and module download failures |

| Setting | Default | Notes |
|---------|---------|-------|
| Denoising model | DeepPRIME | Switch to DeepPRIME XD for very high ISO; slower per image |
| Optical module auto-download | Enabled | Disable to keep workstation offline and pre-stage modules via `%PROGRAMDATA%` |
| GPU acceleration | Auto | Force to a specific adapter in Preferences if the default is the integrated GPU |
| Catalog vs sidecar storage | Catalog | Sidecar `.dop` files writable per folder for portability between machines |
| Update channel | Stable | Switch to Early Access to receive module and denoiser previews |
| Log verbosity | Info | Set to Debug only when filing export failure reports |
| Telemetry | Enabled | Toggle off in Preferences under General to block usage reporting |

## Format Comparison

| Output format | Bit depth | Compression | Relative export size | Best for |
|---------------|-----------|-------------|----------------------|----------|
| JPEG | 8-bit | Lossy, quality slider | ~2 to 8 MB per 24 MP image | Web, client proofs, fast turnaround |
| TIFF | 8 or 16-bit | LZW or uncompressed | ~40 to 140 MB per 24 MP image | Print, prepress, further retouching in Photoshop |
| DNG (linear) | 16-bit | Lossless | ~25 to 60 MB per 24 MP image | Archival, handing off to Lightroom or Capture One |
| Original RAW + sidecar | Native | None | Unchanged source size | Non-destructive round trip, re-editing later |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Open folder in PhotoLibrary | `Ctrl+O` |
| Compare selected image against original | `Ctrl+Shift+O` |
| Add control point at cursor | `Ctrl+Shift+P` |
| Toggle local adjustment mask overlay | `M` |
| Crop tool | `C` |
| Straighten / horizon tool | `Shift+S` |
| Export selected images with active preset | `Ctrl+E` |
| Reset all corrections on current image | `Ctrl+Shift+R` |
| Zoom to 100 percent | `Ctrl+1` |
| Toggle full-screen review | `F11` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--export` | preset name | Renders the active selection using a named export preset |
| `--input` | folder or file path | Sets the source folder or single RAW file for headless processing |
| `--output` | folder path | Destination directory for rendered files |
| `--format` | `jpeg`, `tiff`, `dng` | Overrides the output format for this run |
| `--preset` | preset name | Loads a saved correction preset before rendering |
| `--no-gpu` | none | Forces CPU-only denoising, useful on RDP sessions |
| `--log-level` | `info`, `debug` | Sets verbosity for the headless run |
| `--quiet` | none | Suppresses the progress window during batch export |

```bash
"DxoPhotoLab7.exe" --export "Print TIFF" --input "D:\Shoots\2024-11" --output "D:\Exports\Print" --format tiff --quiet
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Export completed for all selected files |
| 1 | One or more files failed to render, see log for the file list |
| 2 | Preset or format argument invalid |
| 3 | Source folder empty or unreadable |
| 4 | License or activation check failed |

## Troubleshooting

### DeepPRIME export stalls or crawls

GPU rendering pauses or takes several minutes per image when the driver or VRAM budget is exhausted.

1. Confirm the discrete GPU is selected in Preferences, GPU tab, and not the integrated adapter.
2. Update the vendor driver to a Studio or Creator branch build, then relaunch.
3. Lower the denoising model to DeepPRIME if DeepPRIME XD was enabled on a 4 GB card.
4. Close other GPU-accelerated apps such as browsers with hardware acceleration before batching.
5. Test the same file with `--no-gpu` from the CLI to confirm whether the GPU path is the bottleneck.

### Optical modules fail to download

Module download reports a network or checksum error and corrections stay greyed out.

1. Confirm `%PROGRAMDATA%\DxO\OpticsModules\` is writable by the running user.
2. Check proxy and firewall rules; the downloader uses HTTPS to DxO module hosts on port 443.
3. Run the module downloader from the Help menu as an administrator once, then retry.
4. Delete the partial module folder for the affected lens and re-download.
5. For offline workstations, copy a staged module folder from a networked machine with matching version.

### Colors look wrong versus the camera or another editor

Exported TIFF or JPEG colors shift on a calibrated display or in a print proof.

1. Verify the working color space and output ICC profile in the export preset.
2. Set the monitor profile in Windows Color Management to the calibrated profile, not the default sRGB.
3. Disable the camera DCP profile if a custom one is loaded and re-evaluate.
4. Enable soft proofing with the target printer or press ICC profile before final export.
5. Compare against the original RAW with `Ctrl+Shift+O` to confirm the shift is not in the host viewer.

### Catalog opens but previews are blank

Thumbnails appear grey or missing after moving the library to another drive.

1. Check that the folder paths in `%LOCALAPPDATA%\DxO\DxO PhotoLab 7\Database\` still point to the current drive letter.
2. Rebuild the thumbnail cache from File, Database, Rebuild Previews.
3. Confirm the original RAW files were not moved with a symlink that PhotoLab does not follow.
4. If the drive letter changed, re-point the folder in PhotoLibrary rather than reimporting.
5. Reopen the catalog and let the preview build complete before editing.

## FAQ

### Can I move edits between machines without the catalog?

Yes. Enable sidecar `.dop` storage in Preferences so each edit is written next to the RAW file, then copy the folder including those sidecars. The receiving machine needs the same optical modules installed and the same PhotoLab build version to render identically.

### Does DeepPRIME XD change the RAW file?

No. Denoising is applied as a non-destructive render step. The original RAW is untouched and the correction is stored as a recipe, so you can switch back to DeepPRIME or disable it and re-export at any time without quality loss beyond the re-render.

### How do I export a linear DNG for another converter?

Set the export format to DNG and enable the linear option in the preset. This writes a demosaiced 16-bit linear DNG with optical corrections applied, which Lightroom, Capture One and Affinity Photo read without re-doing demosaic. Expect significantly larger files than the original RAW.

## Notes

DxO PhotoLab, DeepPRIME, FilmPack and ViewPoint are trademarks of DxO Labs. This page documents the Windows 10/11 build for reference and support purposes; camera support, module availability and feature licensing follow the current DxO release notes and vendor policy.