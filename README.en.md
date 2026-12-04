<p align="center">
  <img src="docs/assets/logotipo-oscuro.png" width="560" alt="PHANES Medical Image Viewer">
</p>

<p align="center"><a href="README.md">Español</a> · <b>English</b></p>

<p align="center"><b>Native DICOM medical image viewer for macOS</b><br>Built around the real needs of clinical practice. Free for personal, educational and research use.</p>

<p align="center">
  <a href="https://github.com/hernanbolio2/phanes/releases/download/v1.0-beta1/Phanes_1.0_Beta1.dmg"><img alt="Download Phanes 1.0 Beta 1" src="https://img.shields.io/badge/Download-1.0%20Beta%201-1F64D1?style=for-the-badge&logo=apple&logoColor=white"></a>
  <img alt="macOS 26 or later" src="https://img.shields.io/badge/macOS-26%2B-10305F?style=for-the-badge">
  <img alt="Apple Silicon" src="https://img.shields.io/badge/Apple%20Silicon-arm64-10305F?style=for-the-badge">
</p>

<p align="center">
  <a href="https://hernanbolio2.github.io/phanes/en/">Website</a> ·
  <a href="https://github.com/hernanbolio2/phanes/releases">Releases</a> ·
  <a href="https://github.com/hernanbolio2/phanes/issues/new/choose">Report a problem</a> ·
  <a href="https://ko-fi.com/phanesproject">Support on Ko-fi</a>
</p>

> [!WARNING]
> **Not validated for diagnosis.** Phanes is a DICOM image viewer for education, research and non-diagnostic review. It is not a medical device, has no regulatory clearance (COFEPRIS, FDA, CE) and is not validated for diagnosis or clinical decisions. Measurements, 3D/MPR reconstructions and statistics are approximate and must be verified with a validated system.

<p align="center">
  <img src="docs/assets/shots/torax-1x2-2000.webp" width="900" alt="Phanes">
  <br><sub>Screenshot with public, de-identified studies from The Cancer Imaging Archive (TCIA): no real patient data.</sub>
</p>

## What it is

**PHANES Medical Image Viewer** is a native app for Apple Silicon Macs to open, organize, view, measure, reconstruct and export DICOM studies (CT, MRI, X-ray…).

Horos has shut down: its official website is gone, the app is no longer distributed, and its last release has problems on recent versions of macOS. Phanes was born as its **improvement and reimagining**, native and compatible: it feels familiar if you come from Horos, opens your Horos libraries without modifying them and migrates their images, with its own dark, modern interface. Everything is processed on your Mac and the app is self-contained: nothing else to install.

*Phanes*, in Greek mythology, is the primordial god of light: “the one who brings to light”.

## Features

| | |
|---|---|
| **Portable library** | A folder on your Mac or on an external drive. Studies are filed automatically by patient and study, and the library still opens after you move it to another drive. |
| **Import** | Files, folders or ZIP archives; drag them from Finder, or plug in a drive or USB stick with DICOM. |
| **Horos compatible** | Opens Horos libraries read-only, without modifying them, and migrates their images to a Phanes library. |
| **2D viewer** | 1×1, 1×2, 1×3 and 2×2; synchronized slices, reference lines, orientation markers, HU value under the cursor, cine at 2–30 fps and smooth scrolling through series of hundreds of slices. |
| **Window / level** | Presets on keys 1–9 (brain, subdural, stroke, lung, mediastinum, abdomen, liver, bone, temporal bone), 0 for the original window, and your own presets. Rotate, flip and invert grays. |
| **Measurements** | Distance, polyline, angle, rectangle, ellipse, freehand, polygon and point; ROI statistics with histogram; density profile, Cobb angle, ABC/2, midline shift, Evans index, cardiothoracic ratio, threshold region and contour volumes. |
| **3D** | MPR with oblique planes and Thick Slab (MIP, MinIP, mean); GPU Volume Rendering with 19 presets, cropping and 3D scissors; MIP. |
| **Export** | Current slice as PNG, series as video or images “exactly as shown”; series or study as DICOM. Drag patients to Finder to copy them. |
| **Languages** | English and Spanish, following your macOS language. |
| **Appearance** | Light or dark theme, following your macOS setting or chosen in Viewer › Appearance. |

**Formats:** JPEG baseline, extended and lossless, JPEG-LS, RLE and JPEG 2000 in grayscale (MONOCHROME1/2, 8 or 16 bits), and uncompressed 8-bit RGB. Compressed color, YBR, DICOM palettes and deflated files are not supported yet.

## Installation

**Requirements:** macOS 26 (Tahoe) or later and an Apple Silicon Mac (M1 or later). Not compatible with Intel Macs.

1. Download `Phanes_1.0_Beta1.dmg` from [Releases](https://github.com/hernanbolio2/phanes/releases/tag/v1.0-beta1).
2. Open it and drag **Phanes** to **Applications**.
3. **Allow it once in System Settings:** Phanes is not signed by Apple yet, so macOS blocks it the first time you open it. Close the alert without moving the app to the Trash, go to **System Settings › Privacy & Security**, scroll to “Security” and click **“Open Anyway”** next to the Phanes message; confirm with your password or Touch ID. You only need to do this once.

To check the download, compare its SHA-256 with the one published on the release page:

```sh
shasum -a 256 ~/Downloads/Phanes_1.0_Beta1.dmg
```

## Privacy

Images are processed locally on your Mac. Phanes does not send patient data to the Internet. Whoever uses the app is responsible for protecting health information under the applicable regulations (in Mexico, the LFPDPPP and NOM-024-SSA3-2012).

## Report a problem

Use [Issues](https://github.com/hernanbolio2/phanes/issues/new/choose) (English or Spanish). If the app froze, attach `~/Library/Logs/Phanes/respuesta.log`: it contains no patient data.

> [!CAUTION]
> **Never upload studies, screenshots or names of real patients.** Describe the problem in words or use anonymized images.

## Support the project

Phanes is a free, independent project, built with clinical practice in mind. If it helps you study, teach or do research, you can support it on **[Ko-fi](https://ko-fi.com/phanesproject)**. Donations help cover development time and, later on, Apple’s signing so the app opens without warnings.

## Contact

Contact (questions, feedback, testing, and clinical, commercial or institutional use permissions): **[phanesmedical@gmail.com](mailto:phanesmedical@gmail.com)**. For bugs and suggestions, use [Issues](https://github.com/hernanbolio2/phanes/issues/new/choose). Do not send patient data by email.

## License

Phanes is proprietary software, free to use for **personal, educational and research** purposes under the [Phanes License](LICENSE) (the Spanish text prevails; [English reference translation](LICENSE.en.txt)). You may share the official installer unmodified, free of charge and with the license included. Clinical, commercial or institutional use requires written permission. The source code is not public.

Phanes includes third-party components under their own open-source licenses (DCMTK, OpenJPEG, GDCM, CharLS, libjpeg-turbo and others); the full text of each is inside the app, under “About Phanes”.

<sub>DICOM® is the registered trademark of the National Electrical Manufacturers Association (NEMA) for its standards publications relating to digital communications of medical information. Horos™ and OsiriX® are trademarks of their respective owners; Phanes is an independent project, is not derived from their code, and is not affiliated with, sponsored or endorsed by them. Apple, Mac and macOS are trademarks of Apple Inc.</sub>

<p align="center"><sub>© 2026 Hernán Bolio · Phanes Medical Image Viewer</sub></p>
