# Live Layer 

**Transform your favorite videos into minimal live wallpapers.**

Live Layer is an Android application that lets you select any video from your device, edit it with powerful controls, and set it as a live wallpaper — all wrapped in a sleek, minimal dark-themed UI built with Jetpack Compose.

---

## ✨ Features

- **Video Selection** — Pick any video from your device's gallery
- **Real-time Preview** — Live preview with ExoPlayer showing exactly how your wallpaper will look
- **Trim & Clip** — Set precise start and end points with a range slider
- **Scaling Modes** — Choose between **Fill**, **Fit**, or **Stretch** to control how the video fits your screen
- **Rotation** — Rotate video in 90° increments with a single tap
- **Pan & Position** — Drag to reposition the video in Fill mode for the perfect framing
- **Mute Audio** — Toggle audio on/off for the wallpaper
- **Video Processing** — Hardware-accelerated encoding via Media3 Transformer with real-time progress tracking
- **Live Wallpaper Service** — OpenGL ES 2.0 rendered wallpaper with smooth playback, gesture support, and battery-efficient screen-on/off handling

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **UI** | Jetpack Compose + Material 3 |
| **Video Playback** | AndroidX Media3 ExoPlayer |
| **Video Processing** | Media3 Transformer (H.264 encoding) |
| **Wallpaper Rendering** | OpenGL ES 2.0 + EGL + `SurfaceTexture` |
| **State Management** | ViewModel + StateFlow |
| **Local Storage** | Room Database |
| **Build System** | Gradle (Kotlin DSL) + KSP |
| **Language** | Kotlin |

---

## 📁 Project Structure

```
app/src/main/java/com/almuss/liveLayer/
├── ui/
│   ├── MainActivity.kt            # Entry point — welcome screen & video picker
│   ├── VideoEditorScreen.kt       # Full editor UI — preview, trim, scale, rotate, pan
│   └── VideoEditorViewModel.kt    # UI state management & processing orchestration
├── service/
│   └── VideoWallpaperService.kt   # WallpaperService with OpenGL ES rendering engine
├── util/
│   └── VideoProcessor.kt          # Media3 Transformer wrapper for video encoding
├── data/
│   └── PlaylistDatabase.kt        # Room database for video playlist persistence
└── PlayerManager.kt               # ExoPlayer lifecycle wrapper
```

---

## 🚀 Getting Started

### Prerequisites

- **Android Studio** Ladybug (2024.2) or newer
- **JDK 8** or higher
- **Android SDK 34** (compileSdk)
- Minimum device running **Android 8.0 (API 26)**

### Build & Run

1. Clone the repository:
   ```bash
   git clone https://github.com/almus-06/project-LiveWP.git
   cd project-LiveWP
   ```

2. Open the project in Android Studio.

3. Sync Gradle and build:
   ```bash
   ./gradlew assembleDebug
   ```

4. Run on a device or emulator (physical device recommended for wallpaper testing).

---

## 📱 How It Works

### 1. Select a Video
Launch the app and tap **Select Video** to pick a video from your device.

### 2. Edit & Preview
Use the editor screen to:
- **Trim** the video using the range slider
- **Rotate** by tapping the rotate button (90° increments)
- **Choose scaling** — Fill (crop to cover), Fit (letterbox), or Stretch
- **Pan** the video in Fill mode by dragging the preview
- **Mute** the audio with the toggle switch

### 3. Generate
Tap **Generate** to process the video. The app uses Media3 Transformer to encode the video with your selected settings (trim, rotation, resolution, bitrate) and shows real-time progress.

### 4. Set as Wallpaper
Once processed, tap **Set as Wallpaper** to activate it. The app saves your pan/scale preferences and launches the system wallpaper picker.

### Wallpaper Service
The `VideoWallpaperService` renders the video directly using OpenGL ES 2.0 for maximum performance. It supports:
- **Gesture interaction** — pinch to zoom, drag to pan, double-tap to reset
- **Fling momentum** with smooth deceleration
- **Auto-pause** when the screen turns off to save battery
- **Dynamic reload** when video preferences change

---

## 📦 Dependencies

- **AndroidX Compose BOM** `2023.10.01`
- **AndroidX Media3** `1.2.1` — ExoPlayer, Transformer, Effects, UI
- **AndroidX Room** `2.6.1` — local database
- **AndroidX Lifecycle** `2.7.0` — ViewModel & runtime Compose
- **Material 3** — design system

---

## 📄 License

This project is for educational and personal use.
