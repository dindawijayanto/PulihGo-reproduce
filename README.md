<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:06d6a0,50:118ab2,100:073b4c&height=160&section=header&text=PulihGo&fontSize=50&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Your%20phone%20as%20a%20rehab%20buddy%20%F0%9F%92%AA&descAlignY=60&descSize=16" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" />
  <img src="https://img.shields.io/badge/Android-minSdk%2026-3DDC84?style=for-the-badge&logo=android&logoColor=white" />
  <img src="https://img.shields.io/badge/Supabase-RLS-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/Therapist%20web-React-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
</p>

## 💪 What is PulihGo?

Doing rehab exercises at home is hard: nobody counts your reps, checks your range of motion, or tells your therapist how it went.

**PulihGo** turns the patient's own phone into a motion sensor. Strap it on, do the exercise, and the app counts repetitions, measures range of motion, checks movement quality, and syncs the session to the therapist.

This repo is a **native Android (Kotlin) reproduction** of the original PulihGo app, rebuilt by our team together with a therapist web portal and a Supabase backend.

## ✨ Features

**📱 Patient app (Android)**
- 🧭 **Sensor check & calibration:** reads the phone's rotation vector at 50 Hz, falls back gracefully, and zeroes the angle at your starting pose
- 🔁 **Repetition counter:** an IDLE ↔ ARMED state machine with enter/exit angle thresholds
- 📐 **Quality checks:** range-of-motion safety, movement smoothness, and a pain check that can stop the session safely
- 📶 **Offline first:** sessions are saved on the phone, then synced to the cloud

**🩺 Therapist portal (web)**
- View assigned patients and their session history
- Create therapy plans that appear in the patient's app

## 🧠 How the motion tracking works

```mermaid
flowchart LR
    S[📱 Rotation vector<br/>50 Hz] --> O[Quaternion →<br/>pitch / roll / yaw]
    O --> C[Calibrate:<br/>start pose = 0°]
    C --> R[🔁 Rep detector<br/>IDLE ↔ ARMED]
    R --> Q[📐 ROM safety +<br/>smoothness]
    Q --> L[💾 Local session store]
    L --> U[☁️ Supabase]
    U --> T[🩺 Therapist web]
```

Design notes for each step are in [`docs/`](docs/), for example [sensor calibration](docs/sensor_calibration.md) and the [repetition state machine](docs/repetition_state_machine.md).

## 🔐 Security

- Row Level Security is **on** in Supabase: a therapist can only write plans for patients assigned to them.
- No `service_role` key is used in any client.
- Supabase URL and keys stay in local files (`local.properties`, `therapist-web/.env`) and are never committed. See [`docs/cloud_backend.md`](docs/cloud_backend.md).

## 📁 Structure

```
app/            # Android app (Kotlin, Jetpack Compose)
  └─ src/main/java/com/pulihgo/app/
     ├─ sensor/      # angle sensor, calibration, orientation math
     ├─ detection/   # repetition detector
     ├─ quality/     # ROM safety, smoothness, pain-check gate
     ├─ data/        # sessions, therapy plans, cloud sync
     └─ ui/          # patient, therapist, onboarding screens
therapist-web/  # Therapist portal (React + TypeScript + Vite)
supabase/       # schema, seed, and migrations
docs/           # design notes per feature
```

## 🚀 Run it

**Android:** open the project in Android Studio, add your Supabase URL and publishable key to `local.properties` (see `docs/cloud_backend.md`), then run the `app` module.

**Therapist web:**

```bash
cd therapist-web
npm install
cp .env.example .env    # fill in your Supabase values
npm run dev
```

## 👥 Team

Built together by [dindawijayanto](https://github.com/dindawijayanto), [erzahanif11](https://github.com/erzahanif11), [farlliant](https://github.com/farlliant), and [orieabynmlna](https://github.com/orieabynmlna). 💚
