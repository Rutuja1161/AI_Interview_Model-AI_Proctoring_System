# AI Proctoring System - Strict Terminal

An automated, real-time online examination proctoring application built with client-side Computer Vision, Facial Mesh tracking, Web Audio frequency analysis, and automated PDF audit reporting.

---

## 📌 Overview

This project is a standalone, client-side AI proctoring terminal designed to monitor candidates in real-time during online examinations without requiring external servers or heavy cloud infrastructure. It automatically checks candidate focus, detects unauthorized personnel or prohibited objects, monitors background noise, enforces fullscreen/tab focus, and generates a timestamped forensic PDF violation report upon exam termination.

---

## 🚀 Key Features

### 1. 👁️ Face & Iris Gaze Tracking (MediaPipe Face Mesh)
- **Presence Verification:** Ensures exactly one face is visible in the webcam stream. Flags both absence (**"Face Not Detected"**) and unauthorized third parties (**"Multiple Persons"**).
- **Gaze Deviation Detection:** Monitors iris positions relative to the eye boundary. Flags **"Gaze Violation"** if the candidate looks away from the screen for more than 2 seconds.

### 2. 📱 Prohibited Object Detection (TensorFlow.js COCO-SSD)
- Scans video frames every second to detect prohibited items in view:
  - **Cell Phone / Mobile Devices**
  - **Secondary Laptops / Displays**
  - **Books & Physical Notes**

### 3. 🎙️ Audio & Background Noise Monitoring (Web Audio API)
- Utilizes an `AudioContext` frequency analyzer to measure environmental Root Mean Square (RMS) audio energy.
- Real-time visual noise indicator bar (turns green for silence, red when threshold is exceeded).
- Triggers an **"Excessive Background Noise"** strike if talking or noise persists for over ~1.5 seconds.

### 4. 🖥️ Browser Integrity & Tab Lockdown
- Disables right-click context menus (`oncontextmenu="return false;"`).
- Utilizes the Page Visibility API (`document.visibilitychange`) to trigger an immediate **"Tab Switch Detected"** strike if the user minimizes the browser or switches tabs.

### 5. ⚠️ 3-Strike System & Automated PDF Audit Report (jsPDF)
- **Visual Strike Counters:** Displays 3 visual strike badges with real-time flashing warning banners and a 5-second cooldown buffer.
- **Evidence Snapshots:** Takes a 640x480 webcam snapshot for every flagged violation.
- **Auto-Termination:** Reaching 3 strikes terminates the exam session and automatically compiles and downloads an official **`Strict_Proctor_Report.pdf`** complete with timestamps, violation reasons, and embedded photo evidence.

---

## 🛠️ Technology Stack & CDN Libraries

| Library / API | Source / CDN | Functional Role |
|---|---|---|
| **TensorFlow.js** | `@tensorflow/tfjs` | Deep learning runtime engine in the browser (WebGL accelerated) |
| **COCO-SSD** | `@tensorflow-models/coco-ssd` | Pre-trained object detection model for 80 classes (phones, laptops, books) |
| **MediaPipe Face Mesh** | `@mediapipe/face_mesh` | 468 3D facial landmarks & iris tracking for gaze estimation |
| **jsPDF** | `jspdf.umd.min.js` | Client-side forensic PDF generation with embedded image snapshots |
| **Web Audio API** | Native Browser API (`AudioContext`, `AnalyserNode`) | Real-time audio RMS & microphone signal processing |
| **MediaDevices API** | Native Browser API (`getUserMedia`) | Webcam video stream & audio input capture |

---

