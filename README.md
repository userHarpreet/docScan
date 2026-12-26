# docScan

**docScan** (`me.harpreet.docScan.app`) is a senior-friendly, modern Android document scanner redesigned for ease of use, readability, and accessibility, featuring a high-contrast **`#7A1A1A` Maroon** theme.

## Key Features & Redesign Highlights

- **Senior-Friendly UI**: Large, easy-to-tap buttons and clear labels designed for users with reduced vision or shaky hands.
- **High-Contrast Maroon Theme (`#7A1A1A`)**: Consistent maroon accent color across all screens, action buttons, toggles, and dialogs.
- **Clean Home Screen**: Simplified layout with uncluttered navigation and clear document rows.
- **Accessible Camera Screen**: Oversized, non-rotating top and bottom controls, clear `BATCH` / `SINGLE` and `AUTO` toggle buttons, and an easy-to-grab zoom slider.
- **Streamlined Capture-to-Save Flow**: Larger crop/edit controls and an integrated document rename step when saving.
- **Offline & Privacy-First**: All document detection, cropping, and PDF generation run locally on-device using OpenCV and NativeScript.

## Download

Pre-built Android APKs are available on the [GitHub Releases](https://github.com/userHarpreet/docScan/releases) page.

## Building from Source

### Prerequisites

- Node.js & npm
- NativeScript CLI (`npm install -g nativescript`)
- Android SDK & Platform Tools (`adb`)
- Java JDK 17+

### Build & Run

```bash
npm install
ns build android
```

To run directly on a connected Android device:

```bash
ns run android --device <DEVICE_ID>
```

## Credits & Attribution

This project is a UI/UX redesign based on **[OSS Document Scanner](https://github.com/ossappscollective/OSS-DocumentScanner)** by **ossappscollective** (Akylas).  
All core scanning, image processing, OCR, and PDF capabilities come from the upstream open-source project. Please consider supporting the original maintainers!
