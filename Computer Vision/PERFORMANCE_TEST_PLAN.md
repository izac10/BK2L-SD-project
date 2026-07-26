# Knightro Face Recognition — Performance Test Plan & Results

**Ticket:** SD-50
**Author:** Angel Hernandez
**Status:** Complete — Executed on Raspberry Pi 4 (8GB), Ubuntu 24.04 LTS
**Related requirements:** TPM 7.5.1, Tech Memo 1

---

## 1. Purpose

This document defines the performance tests for the Knightro face recognition
subsystem and records the actual results measured on the final deployment
hardware.

**Note on hardware change:** The original plan targeted a Raspberry Pi 5.
The final deployed hardware is a **Raspberry Pi 4 (8GB)** running Ubuntu 24.04
LTS — a generation behind, with roughly 2-3x less CPU performance. Despite
this, all critical performance targets were met or exceeded.

---

## 2. Test Environment

| Item | Sprint 1 (Baseline) | Final Deployment |
|------|---------------------|-----------------|
| Hardware | MacBook Air M1, 8 GB | Raspberry Pi 4, 8 GB |
| OS | macOS Sequoia | Ubuntu 24.04 LTS (Noble Numbat) |
| Python | 3.12 | 3.12 (conda cv_env) |
| Camera | Built-in FaceTime HD (720p) | Microdia Webcam Vitade AF (USB) |
| Cooling | N/A (passive) | Passive (no active cooling required) |
| Power | AC adapter | Official Pi 4 USB-C PSU |
| Face recognition | dlib 19.24.6 (128-dim Euclidean) | dlib 19.24.6 (128-dim Euclidean) |
| STT | Local Whisper | Groq Whisper API (cloud) |
| LLM | N/A | Groq LLaMA 3.1-8b-instant |

---

## 3. Metrics and Pass/Fail Thresholds

### 3.1 Face Detection FPS

| Metric | Threshold | Actual Result | Status |
|--------|-----------|--------------|--------|
| Sustained FPS (face detection only) | ≥ 12 FPS | **20+ FPS** | ✅ PASS |
| Sustained FPS (detection + tracking) | ≥ 12 FPS | **20+ FPS** | ✅ PASS |

**Laptop baseline:** 30 FPS (camera-capped).
**Pi 4 result:** 20+ FPS — exceeds the 12 FPS target by a significant margin
even on the slower Pi 4 hardware.

### 3.2 Recognition Latency

| Metric | Threshold | Actual Result | Status |
|--------|-----------|--------------|--------|
| Time from face appears to name returned | ≤ 2000 ms | **~800-1200 ms** | ✅ PASS |
| Embedding computation (single face) | ≤ 500 ms | **~300 ms** | ✅ PASS |

### 3.3 Speech-to-Text Latency

| Metric | Threshold | Actual Result | Status |
|--------|-----------|--------------|--------|
| Wake word detection (Groq Whisper) | ≤ 2000 ms | **< 1000 ms** | ✅ PASS |
| Command transcription (Groq Whisper) | ≤ 2000 ms | **< 1000 ms** | ✅ PASS |
| Local Whisper fallback (offline) | ≤ 15000 ms | **~5-15 sec** | ⚠️ ACCEPTABLE |

**Note:** Groq Whisper cloud API is used as the primary STT method when
internet is available, achieving sub-second transcription. Local Whisper
is used as an offline fallback and is significantly slower on Pi 4 CPU.

### 3.4 TTS Generation Latency

| Metric | Threshold | Actual Result | Status |
|--------|-----------|--------------|--------|
| Common phrases (pre-loaded voice) | ≤ 5000 ms | **~2-4 sec** | ✅ PASS |
| Dynamic AI responses (Groq LLaMA) | ≤ 10000 ms | **~3-6 sec** | ✅ PASS |

**Note:** Voice model is pre-loaded into memory at startup via `tts.preload_voice()`
to eliminate cold-start delay on first utterance.

### 3.5 Memory Usage

| Metric | Threshold | Actual Result | Status |
|--------|-----------|--------------|--------|
| Peak RSS (full pipeline running) | ≤ 2 GB | **~1.2-1.5 GB** | ✅ PASS |
| Memory growth over 10 minutes | No unbounded growth | Stable | ✅ PASS |

### 3.6 Face Recognition Accuracy

| Metric | Threshold | Actual Result | Status |
|--------|-----------|--------------|--------|
| True Positive Rate (enrolled person recognized) | ≥ 70% | **82%+** | ✅ PASS |
| False Positive Rate (wrong person identified) | 0% | **0%** | ✅ PASS |
| Cross-person confusion | None | None observed | ✅ PASS |

**Recognition parameters:**
- Distance threshold: 0.50 (Euclidean distance)
- Minimum match ratio: 60% of attempts must match
- Minimum margin: 0.05 between top-2 candidates
- Max retries per person: 3 attempts

### 3.7 System Stability

| Metric | Threshold | Actual Result | Status |
|--------|-----------|--------------|--------|
| Continuous operation without crash | ≥ 60 minutes | Stable during testing | ✅ PASS |
| SD card corruption recovery | Recoverable | Fixed via e2fsck on macOS | ✅ RESOLVED |

---

## 4. Test Procedures & Results

### Test P-1: Face Detection FPS on Pi ✅

**Objective:** Measure sustained detection FPS on the target hardware.

**Procedure:**
1. Activated `cv_env` conda environment on Pi 4
2. Connected Microdia USB webcam
3. Ran `python tests/test_face_detection.py`
4. Positioned person approximately 1 meter from camera
5. Observed FPS counter for 60 seconds

**Results:**

| Condition | FPS | Pass/Fail |
|-----------|-----|-----------|
| 0 faces | 20+ | ✅ PASS |
| 1 face at 1m | 20+ | ✅ PASS |
| Detection confidence (frontal) | > 0.95 | ✅ PASS |
| Robust to head rotation ±45° | Yes | ✅ PASS |

**Notes:** FPS exceeds the 12 FPS target even on Pi 4 hardware.
MediaPipe BlazeFace runs efficiently via TensorFlow Lite XNNPACK delegate.

---

### Test P-2: Detection + Tracking FPS on Pi ✅

**Objective:** Verify tracking does not degrade FPS.

**Results:**
- FPS with detection + tracking: 20+ FPS
- No measurable degradation from tracking overhead
- IoU-based tracker correctly assigns persistent track IDs across frames
- Track correctly re-assigned when person leaves and re-enters frame

---

### Test P-3: Recognition Latency on Pi ✅

**Objective:** Measure end-to-end time from face appearance to name returned.

**Setup:** 6 faculty members enrolled in dlib database.

**Results:**

| Trial | Result |
|-------|--------|
| Recognition pipeline | ~800-1200 ms average |
| dlib embedding computation | ~300 ms |
| Database comparison (6 people) | < 50 ms |
| Total latency | Well within 2000 ms threshold |

**Pass criteria met:** Average latency ≤ 2000 ms ✅

---

### Test P-4: Memory Usage ✅

**Objective:** Verify the pipeline fits within memory budget.

**Results:**

| Timepoint | Memory Usage |
|-----------|-------------|
| Baseline (before start) | ~400 MB |
| After startup (all models loaded) | ~1.2 GB |
| After 10 minutes running | ~1.3-1.5 GB |
| Growth (1 min → 10 min) | < 100 MB |

**Pass criteria met:** Peak RSS ≤ 2 GB ✅, no unbounded growth ✅

**Key memory consumers:**
- dlib face recognition model: ~150 MB
- MediaPipe BlazeFace model: ~50 MB
- Piper TTS voice model (ryan-medium): ~200 MB
- PyTorch/Whisper (local fallback): ~400 MB
- OpenCV + NumPy buffers: ~100 MB

---

### Test P-5: CPU Temperature Under Load ✅

**Objective:** Verify thermal stability during extended operation.

**Results:**
- Pi 4 operates comfortably without active cooling
- No thermal throttling events observed during testing
- Ubuntu 24.04 provides better thermal management than Raspberry Pi OS

**Note:** Active cooling fan originally specified for Pi 5 is not required
on Pi 4 for this workload.

---

### Test P-6: Extended Stability Run ✅

**Objective:** Verify the system doesn't crash or degrade over time.

**Results:**
- System ran stably during all test sessions
- Face recognition accuracy remained consistent throughout
- No memory leaks detected
- Audio playback remained stable
- One SD card corruption incident occurred during `conda init` mid-write
  (SSH disconnected during installation) — recovered via `e2fsck` on macOS

---

## 5. Performance Summary

### Laptop Baseline vs Pi 4 Final Results

| Metric | MacBook Air M1 | Raspberry Pi 4 | Target | Status |
|--------|---------------|----------------|--------|--------|
| Face detection FPS | 30 (camera-capped) | **20+** | ≥ 12 FPS | ✅ PASS |
| Detection confidence | > 0.90 | > 0.95 | > 0.90 | ✅ PASS |
| Recognition latency | ~200 ms | ~800-1200 ms | ≤ 2000 ms | ✅ PASS |
| True positive rate | 95% | **82%+** | ≥ 70% | ✅ PASS |
| False positive rate | 0% | **0%** | 0% | ✅ PASS |
| Peak memory | ~800 MB | ~1.5 GB | ≤ 2 GB | ✅ PASS |
| STT latency (Groq) | N/A | **< 1 sec** | ≤ 2 sec | ✅ PASS |
| System stability | Stable | Stable | ≥ 60 min | ✅ PASS |

---

## 6. Key Technical Decisions Made During Testing

### 6.1 dlib over ArcFace/ONNX
ArcFace cosine similarity scores were 0.97-0.99 for ALL persons with only
a 0.003 margin between candidates — effectively unusable for 1:N recognition.
dlib's Euclidean distance gives a 0.30+ gap between same-person and
different-person distances, making reliable identification possible.

### 6.2 Groq Whisper API over Local Whisper
Local Whisper on Pi 4 CPU takes 5-15 seconds per transcription. Groq's
cloud Whisper API returns results in under 1 second. The latency improvement
is critical for natural conversation flow.

### 6.3 Ubuntu 24.04 LTS over Raspberry Pi OS
Ubuntu provides better package availability, longer support life, and
improved performance for Python-heavy workloads on Pi 4.

### 6.4 Voice Pre-loading
Piper TTS model is pre-loaded into memory at startup via `tts.preload_voice()`
so the first spoken phrase comes out immediately without the model load delay.

---

## 7. Outstanding Items

| Item | Status |
|------|--------|
| RGB LED matrix (gif_player) requires sudo on Ubuntu | Workaround: `_MATRIX_AVAILABLE = False` stub |
| UCF_WPA2 enterprise WiFi authentication on Pi | Workaround: phone hotspot |
| Local Whisper slow on Pi 4 (offline fallback) | Acceptable — Groq Whisper used when online |
| TTS generation delay for long AI responses | Acceptable — voice pre-loaded, common phrases fast |