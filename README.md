# BK2L — Bring Knightro to Life (2026)

UCF Senior Design Project — An interactive animatronic version of Knightro,
UCF's official mascot, deployed permanently in the Engineering Atrium.

---

## Team Members

- **Izac** — Software Systems Lead, Computer Vision & Integration
- **Angel** — Computer Vision & Integration
- **Rebecca** — Interaction Pipeline (STT, Intent Detection, LLM Routing)
- **Pete** — Hardware & Mechanical
- **Abdel** — Hardware & Mechanical
- **Mikel** — Hardware & Mechanical

---

## Project Overview

Knightro is an interactive animatronic robot that:
- Detects and recognizes faces using a USB camera
- Wakes up when someone says "Hey Knightro!"
- Greets known faculty/staff by name using dlib face recognition
- Answers questions about UCF using Groq cloud AI (LLaMA 3.1)
- Gives accurate directions to any of 306 buildings on UCF's main campus
- Transcribes speech using Groq Whisper API (under 1 second)
- Speaks responses using Piper TTS (ryan-medium voice)
- Moves servo motors to match what it's saying
- Shows animated GIF eyes on an RGB LED matrix display
- Plays pre-recorded audio clips for special moments (startup, chant)

---

## Hardware

- **Computer:** Raspberry Pi 4 (8GB RAM) running Ubuntu 24.04 LTS
- **Camera:** USB UVC Camera (Microdia Webcam Vitade AF)
- **Motors:** Weigl servo controllers (UDP over Ethernet)
  - Weigl 1 IP: `169.254.43.97` (channels 1-16)
  - Weigl 2 IP: `169.254.43.98` (channels 17+)
- **Eyes:** 60x120 RGB LED matrix (rpi-rgb-led-matrix)
- **Speaker:** USB audio speaker (UACDemoV1.0)
- **Microphone:** USB microphone array

---

## Project Structure

```
BK2L-SD-project/
│
├── README.md                           ← You are here
├── animate.py                          ← Sends servo commands to Weigl motor controllers
├── gif_player.py                       ← Plays GIF animations on RGB LED eye matrix
│
├── animations/                         ← CSV files for servo animations (one row = one frame)
│   ├── home_profile.csv                ← Safe neutral starting position
│   ├── hello_animation.csv
│   ├── goodbye_animation.csv
│   ├── thinking_animation.csv
│   ├── talking_animation.csv
│   ├── wave_animation.csv
│   ├── chant_animation.csv
│   ├── dance_animation.csv
│   ├── goknights_animation.csv
│   ├── error_animation.csv
│   ├── ucf_animation.csv
│   ├── selfie_animation.csv            ← Selfie pose animation
│   ├── next game_animation.csv
│   └── weather_animation.csv
│
├── audio/                              ← Pre-recorded audio clips (MP3/WAV)
│   ├── ucf_spell.wav                   ← Plays on startup
│   ├── CHANT_T1.mp3                    ← Chant intent (no robot voice)
│   ├── HELMET_T1_new.mp3
│   ├── Go_knights_Charge_On.mp3
│   ├── Touch_Down_UCF_.mp3
│   ├── Happy_to_Help.mp3
│   ├── Nice_to_meet_you.mp3
│   ├── Peace_Out.mp3
│   ├── Charge_on.mp3
│   └── Until_the_next_time.mp3
│
├── gifs/                               ← GIF files for RGB LED eye matrix
│   ├── default.gif                     ← Idle / waiting
│   ├── hello.gif                       ← Wake word / greeting
│   ├── thinking.gif                    ← Processing / LLM call
│   ├── chant.gif
│   ├── dance.gif
│   ├── goknights.gif
│   ├── goodbye.gif
│   ├── wave.gif                        ← Directions / trivia
│   ├── weather.gif
│   ├── next game.gif
│   ├── error.gif
│   ├── Heart_Eyes.gif                  ← Recognized known person ❤️
│   ├── Fire_Eyes.gif                   ← Football / selfie / excitement 🔥
│   ├── Swirly_Eyes.gif                 ← Can't hear / error 😵
│   ├── cheerful_eyes.gif
│   └── black.png                       ← Blank screen
│
├── Computer Vision/                    ← Face detection and recognition subsystem
│   ├── README.md
│   ├── Privacy_policy.md
│   ├── PERFORMANCE_TEST_PLAN.md
│   ├── requirements.txt
│   │
│   ├── src/
│   │   ├── face_detection.py           ← MediaPipe BlazeFace detector
│   │   ├── face_tracker.py             ← IoU-based multi-face tracker
│   │   ├── face_embedder.py            ← dlib 128-dim face embeddings
│   │   ├── face_database.py            ← Fernet-encrypted embedding storage
│   │   ├── face_recognizer.py          ← Euclidean distance 1:N recognition
│   │   └── enroll.py                   ← Faculty enrollment tool
│   │
│   ├── data/
│   │   ├── dlib_face_embeddings.enc    ← Active face database (encrypted)
│   │   ├── .dlib_encryption_key        ← Encryption key (keep private!)
│   │   └── face_embeddings.enc         ← Legacy ONNX database (backup)
│   │
│   └── tests/
│       ├── test_face_detection.py
│       ├── test_face_tracking.py
│       ├── test_face_recognition.py
│       └── test_recognition_accuracy.py
│
└── Interaction Pipeline/               ← Speech, AI, and conversation subsystem
    ├── README.md
    ├── INTERACTIONREVIEW.md
    ├── MIGRATION_SUMMARY.md
    ├── requirements.txt
    │
    ├── integrated_demo.py              ← MAIN FILE — runs everything together
    ├── tts.py                          ← Piper TTS + bell sound
    ├── speech_to_text.py               ← Groq Whisper API + local fallback
    ├── intent_detection.py             ← Keyword-based intent classifier
    ├── interaction_router.py           ← Routes intents to response handlers
    ├── offline_interactions.py         ← Pre-written responses (no internet)
    ├── online_llm.py                   ← Groq LLaMA 3.1 cloud AI responses
    ├── ucf_buildings.py                ← 306 UCF buildings with directions
    ├── audio_clips.py                  ← Pre-recorded audio clip player
    ├── safety_filters.py               ← Content safety checks
    ├── system_state.py                 ← Internet connectivity check
    ├── offline_demo.py
    ├── main.py
    ├── test_tts.py
    │
    ├── en_US-ryan-medium.onnx          ← Active Piper TTS voice model
    ├── en_US-ryan-medium.onnx.json
    ├── en_US-bryce-medium.onnx         ← Alternative voice model
    └── en_US-bryce-medium.onnx.json
```

---

## How to Run

### Requirements

Activate the conda environment:

```bash
conda activate cv_env
```

### API Key Setup

Create a `.env` file in the project root (never commit this!):

```
GROQ_API_KEY=your_groq_api_key_here
```

Get a free API key at: https://console.groq.com

### Running the Demo

```bash
cd BK2L-SD-project
python3 "Interaction Pipeline/integrated_demo.py"
```

### Controls

```
q = quit
w = simulate wake word (typed mode)
```

---

## How It Works — Full Flow

```
1. Startup
   ├── Motors home to neutral position
   ├── LED eyes show default.gif
   ├── Plays ucf_spell.wav startup sound
   └── Voice model pre-loaded into memory

2. Idle Mode
   ├── Camera runs continuously (face detection active)
   └── Microphone listens for "Hey Knightro!" via Groq Whisper

3. Wake Word Detected
   ├── Hello animation + hello.gif eyes
   ├── Speaks welcome phrase
   └── Starts scanning for faces

4. Face Recognition
   ├── Thinking animation + thinking.gif eyes
   ├── dlib compares face to enrolled database
   └── Up to 3 attempts for best result

5. Known Person → Heart Eyes ❤️
   ├── Asks "Are you [name]?"
   ├── Personalized greeting on confirmation
   └── Special VIP message for team members

6. Unknown Visitor
   └── Random welcome greeting

7. Conversation Loop
   ├── Groq Whisper transcribes speech (< 1 second)
   ├── Intent detection classifies the request
   ├── Directions → Groq LLaMA + UCF building map
   ├── Unknown questions → Groq LLaMA general response
   ├── Known intents → offline pre-written responses
   ├── Right animation + GIF + voice plays together
   └── Bell sound signals user can respond

8. Special Intents
   ├── Chant → chant.gif + CHANT_T1.mp3 (no robot voice)
   ├── Selfie → selfie animation + Fire_Eyes.gif + "Say cheese!"
   ├── Dance → dance animation + dance.gif
   └── Dr. Gerber easter egg → special greeting

9. Farewell
   ├── Goodbye animation + goodbye.gif
   ├── Robot voice farewell
   └── Returns to idle mode
```

---

## Intent System

| Intent | Triggered by | Response |
|--------|-------------|----------|
| `greeting` | hello, hi, hey | Random greeting (offline) |
| `identity` | who are you, your name | Who is Knightro (offline) |
| `chant` | chant, sing, cheer | ONLY plays CHANT_T1.mp3 |
| `goknights` | go knights, charge on | Robot voice |
| `dance` | dance, show me a dance | Dance animation + robot voice |
| `selfie` | selfie, take a photo, pose | Selfie animation + Fire Eyes + "Say cheese!" |
| `farewell` | goodbye, bye, later | Robot voice farewell |
| `ucf_trivia` | trivia, ucf facts | Random UCF fact (offline) |
| `directions` | where is, how do I get to | Groq AI + UCF building map |
| `knightro_info` | what can you do | About Knightro (offline) |
| `dr_gerber` | doctor gerber | Special easter egg greeting |
| `unknown` | anything else | Groq LLaMA AI response |

---

## Animation + GIF Coordination

Every interaction triggers all three systems simultaneously:

| Moment | Body Animation | Eye GIF | Sound |
|--------|---------------|---------|-------|
| Startup | home_profile | default | ucf_spell.wav |
| Wake word | hello | hello | Robot voice |
| Scanning face | thinking | thinking | Silent |
| Known person | hello | Heart_Eyes ❤️ | Robot voice |
| Unknown visitor | hello | hello | Robot voice |
| Chant | chant | chant | CHANT_T1.mp3 only |
| Go Knights | goknights | goknights | Robot voice |
| Dance | dance | dance | Robot voice |
| Selfie | selfie | Fire_Eyes 🔥 | "Say cheese!" |
| Farewell | goodbye | goodbye | Robot voice |
| Football question | ucf | Fire_Eyes 🔥 | Robot voice |
| Directions/Trivia | wave | wave | Robot voice |
| Weather | wave | weather | Robot voice |
| Next game | wave | next game | Robot voice |
| Thinking/LLM | thinking | thinking | Silent |
| Can't hear | error | Swirly_Eyes 😵 | Robot voice |

---

## Face Enrollment

```bash
cd "Computer Vision"
python3 src/enroll.py --enroll --name "Dr. Smith"
python3 src/enroll.py --list
python3 src/enroll.py --test
```

---

## UCF Building Directions

`ucf_buildings.py` contains directions to all 306 active UCF main campus
buildings, calculated from the Engineering I Atrium using familiar campus
landmarks as reference points (Student Union, Library, Reflecting Pond, etc.)

Example: *"The John C. Hitt Library is about a 5-7 minute walk west of
Engineering I, near the Reflecting Pond."*

---

## Key Technical Decisions

| Decision | Choice | Reason |
|----------|--------|--------|
| Face recognition | dlib (128-dim Euclidean) | ArcFace had only 0.003 margin — unusable |
| Speech to text | Groq Whisper API | Pi CPU too slow (15s local vs <1s cloud) |
| LLM | Groq LLaMA 3.1 | Free, fast, UCF-tuned system prompt |
| TTS | Piper TTS (ryan-medium) | Offline, natural sounding, Pi-compatible |
| Audio playback | aplay (Linux) / afplay (Mac) | sounddevice failed silently on Pi |
| Motor control | UDP to Weigl controllers | Same protocol as BK2L3 (proven hardware) |
| OS | Ubuntu 24.04 LTS | Better performance than Raspberry Pi OS |

---

## Troubleshooting

**Camera window doesn't appear:**
```bash
export DISPLAY=:0
python3 "Interaction Pipeline/integrated_demo.py"
```

**No sound from USB speaker:**
```bash
pactl list sinks short
pactl set-default-sink alsa_output.usb-Jieli_Technology_UACDemoV1.0_...analog-stereo
```

**Motors not responding:**
- Check Ethernet cable between Pi and Weigl controllers
- Weigl 1 IP: `169.254.43.97`, Weigl 2 IP: `169.254.43.98`
- Run `ping 169.254.43.97` to verify connection

**Groq API not working:**
- Check `.env` file has correct key in project root
- Verify internet: `ping -c 3 google.com`
- System falls back to offline responses automatically

**Face not recognized:**
- Re-enroll on the Pi camera (different camera = different lighting)
- Lower match ratio threshold in `face_recognizer.py` (60% → 40%)
- Check enrollment quality with `python3 src/enroll.py --test`

**LED eyes crash (segfault):**
- Must run with sudo for GPIO access: `sudo python3 integrated_demo.py`
- Or disable in `gif_player.py` by setting `_MATRIX_AVAILABLE = False`