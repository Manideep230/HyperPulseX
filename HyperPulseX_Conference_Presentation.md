# 🏋️ HyperPulseX — Complete Pin-to-Pin Technical Presentation
### Summit / Conference Edition

---

## 1. Project Identity

| Field | Value |
|---|---|
| **Project Name** | HyperPulseX |
| **Tagline** | *AI-Powered Intelligent Fitness Coaching System* |
| **Type** | Full-Stack Mobile Application |
| **Platform** | Android / iOS (Flutter Cross-Platform) |
| **Version** | 1.0.0 |

**Elevator Pitch (30 seconds):**
> HyperPulseX is an AI fitness coach that lives entirely on your phone. Using the camera, it watches you exercise in real time — like a personal trainer — counting your reps, correcting your form, and syncing your progress to the cloud. No gym subscription. No internet required. No guesswork.

---

## 2. The Problem Being Solved

| Problem | HyperPulseX Solution |
|---|---|
| Personal trainers are expensive | AI coach runs free, on-device |
| Fitness apps count reps manually (self-reported) | Camera + ML counts reps automatically |
| Apps need internet to function | Offline-First architecture — works anywhere |
| Generic workout plans | Personalized recommendation engine based on 35-question fitness profile |
| No real form feedback | Real-time voice audio cues ("Lower your hips!", "Good Job!") |

---

## 3. High-Level Architecture

```
┌──────────────────────────────────────────────────────┐
│                   USER'S PHONE                      │
│                                                      │
│  ┌─────────────┐     ┌──────────────────────────┐  │
│  │   CAMERA    │────▶│  Google ML Kit           │  │
│  │  (Live Feed)│     │  Pose Detection Engine   │  │
│  └─────────────┘     │  (33 Body Landmarks)     │  │
│                       └──────────┬───────────────┘  │
│                                  │ Landmark Stream   │
│                       ┌──────────▼───────────────┐  │
│                       │  Exercise Evaluator      │  │
│                       │  (State Machine Logic)   │  │
│                       └──────────┬───────────────┘  │
│                                  │ Rep Count + Form  │
│             ┌────────────────────▼─────────────────┐ │
│             │   Flutter UI (Screens/Widgets)       │ │
│             └────────────────────┬─────────────────┘ │
│                                  │                   │
│             ┌────────────────────▼─────────────────┐ │
│             │   SQLite Local DB (sqflite)          │ │
│             │   Users + Workout History            │ │
│             └────────────────────┬─────────────────┘ │
└──────────────────────────────────┼──────────────────┘
                                   │ via HTTP REST (when online)
                    ┌──────────────▼──────────────────┐
                    │       CLOUD BACKEND             │
                    │   Node.js + Express.js          │
                    │   MongoDB Atlas (NoSQL)         │
                    │   Hosted on Render.com          │
                    └─────────────────────────────────┘
```

**Key Design Decision:** The AI (pose detection + rep counting) runs **100% on-device.** The backend is only used for user sync, leaderboard scores, and exercise recommendations. This means the core experience never needs internet.

---

## 4. Full Technology Stack — Explained

### 4.1 Frontend (Mobile App)

| Technology | Version | Why Chosen |
|---|---|---|
| **Flutter** | SDK >= 3.2.0 | Single codebase for Android & iOS; rich UI widgets |
| **Dart** | (Included with Flutter) | Strongly typed, compiled to native ARM code for performance |
| **Google ML Kit** | `google_mlkit_pose_detection ^0.11.0` | On-device pose detection; no internet; GPU-accelerated |
| **sqflite** | `^2.3.0` | SQLite on mobile; local persistent storage |
| **provider** | `^6.1.1` | Lightweight state management |
| **http** | `^1.2.1` | REST API calls to the backend |
| **fl_chart** | `^0.66.0` | Beautiful progress charts in the dashboard |
| **table_calendar** | `^3.0.9` | Workout history calendar view |
| **shared_preferences** | `^2.2.2` | Lightweight key-value flags (e.g., is user logged in?) |
| **camera** | `^0.10.5+9` | Access to device camera for live pose detection |

### 4.2 Backend (Cloud API)

| Technology | Version | Why Chosen |
|---|---|---|
| **Node.js** | (LTS) | Fast, non-blocking I/O — perfect for API servers |
| **Express.js** | `^5.2.1` | Minimal, fast web framework for REST APIs |
| **Mongoose** | `^9.1.4` | ODM (Object Document Mapper) for MongoDB |
| **MongoDB Atlas** | (Cloud) | Scalable NoSQL — flexible JSON documents; global cloud |
| **CORS** | `^2.8.5` | Allows Flutter app to call the API from any origin |
| **dotenv** | `^17.2.3` | Loads secrets (DB URI) from `.env` file |
| **Render.com** | (Hosting) | Free-tier cloud hosting for the backend server |

---

## 5. Project File Structure — Every File Explained

### 5.1 Root Directory

| File / Folder | Explanation |
|---|---|
| `backend/` | The entire Node.js cloud server |
| `frontend/` | The entire Flutter mobile app |
| `EXERCISE_LOGIC_GUIDE.md` | Developer reference — all 28 exercise AI thresholds documented |
| `run_project.bat` | Windows batch script to start both frontend and backend with one click |
| `old_env.txt` | Backup of old environment variable configuration |

---

### 5.2 Backend Files (`backend/`)

#### `server.js` — The Backend Brain

This is the **single entry point** of the backend. It does everything:

```
server.js
  ├── Loads .env (MongoDB URI, PORT)
  ├── Starts Express.js app
  ├── Connects to MongoDB Atlas
  ├── Defines 6 API Endpoints
  └── Starts HTTP Listener on PORT 5000
```

**Code walkthrough (pin-by-pin):**

```javascript
// Lines 1-6: Dependencies loaded
const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');
const dotenv = require('dotenv');
dotenv.config(); // Reads .env file into process.env

// Lines 8-9: App initialized, PORT from env or default 5000
const app = express();
const PORT = process.env.PORT || 5000;

// Lines 12-13: Middleware
app.use(cors());           // Allow cross-origin requests from the Flutter app
app.use(express.json());   // Parse incoming JSON bodies automatically

// Lines 16-19: Request Logger
// Every incoming HTTP request is logged with timestamp + method + URL

// Lines 22-33: MongoDB Connection
// Uses async connect(). If it fails, sets isDbConnected = false
// Does NOT crash the server on DB failure — Graceful Degradation

// Lines 36-41: FALLBACK_EXERCISES
// Hardcoded list of 4 safe exercises
// Used when MongoDB is unreachable — guarantees the API always responds
```

**The 6 API Endpoints:**

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/recommendations` | Returns personalized exercise list based on user's fitness profile |
| `GET` | `/api/exercises` | Returns the full exercise library |
| `GET` | `/api/user/profile/:username` | Fetches a user's cloud profile |
| `POST` | `/api/user/sync` | Registers or updates a user in the cloud (upsert) |
| `POST` | `/api/workout/sync` | Saves a completed workout + updates user XP score |
| `GET` | `/api/workout/history/:username` | Returns all workout records for a user |
| `GET` | `/api/test` | Health check endpoint |

**The Recommendation Engine Logic:**
```javascript
// POST /api/recommendations
// Input: user's fitness profile (35 questionnaire answers)
// Logic:
//   1. Get all exercises from DB (or fallback list)
//   2. Filter by:
//      - Does exercise match user's goal? (e.g., "Weight Loss")
//      - If user has injuries → only show injury-safe exercises
//      - Does user own the required equipment?
//   3. Return top 5 matches
```

**Workout Scoring Formula:**
```javascript
// Points = (Reps × 10) × (Accuracy + 0.5)
const points = Math.floor((workoutData.reps * 10) * (workoutData.accuracy + 0.5));
// Upsert workout record (prevents duplicates if user re-syncs)
// Then increment the user's totalScore by the earned points
```

---

#### `models/User.js` — User Database Schema

```javascript
const UserSchema = new mongoose.Schema({
    username:       String,   // Display name
    email:          String,   // Unique — used as upsert identifier (prevents duplicates)
    password:       String,   // Optional in prototype; should be hashed in production
    age:            Number,
    gender:         String,
    heightCm:       Number,
    weightKg:       Number,
    fitnessProfile: Object,   // Stores all 35 questionnaire answers as a JSON blob
    totalScore:     Number,   // XP points accumulated (default: 0)
    createdAt:      Date,     // Auto-set on creation
});
```

> **Why `email` as identifier?** Originally `username` was the unique key, causing `E11000 Duplicate Key` errors on profile updates. Switching to `email` for upsert matching fixed this.

---

#### `models/Exercise.js` — Exercise Database Schema

```javascript
const ExerciseSchema = new mongoose.Schema({
    title:           String,    // e.g., "Push-ups"
    subtitle:        String,    // e.g., "Upper Body Strength"
    goals:           [String],  // e.g., ["Muscle Building", "Weight Loss"]
    equipmentNeeded: [String],  // e.g., ["None"] or ["Dumbbells"]
    location:        String,    // enum: "Home", "Gym", "Outdoor", "Any"
    intensity:       String,    // enum: "Low", "Medium", "High"
    isInjurySafe:    Boolean,   // Safety flag for injury-sensitive users
    difficulty:      String,    // enum: "Beginner", "Intermediate", "Advanced"
    steps:           [String],  // Array of step-by-step instructions
    description:     String,
});
```

---

#### `models/Workout.js` — Workout Record Schema

```javascript
const WorkoutSchema = new mongoose.Schema({
    username:       String,   // Ties the record to a specific user
    exerciseName:   String,   // e.g., "Push-ups"
    reps:           Number,   // AI-counted repetitions
    durationSec:    Number,   // How long the set lasted
    accuracy:       Number,   // Form accuracy (0.0 to 1.0)
    caloriesBurned: Number,   // Estimated calories
    timestamp:      String,   // ISO 8601 — used for de-duplication during sync
});
```

---

#### `seed.js` — Database Population Script

A utility script run **once by the developer** (not by users). It:
1. Connects to MongoDB Atlas
2. Clears existing exercise data
3. Inserts all 28 exercises with full details (descriptions, steps, goals, GIF paths)
4. Creates the default admin user account

---

### 5.3 Frontend Files (`frontend/`)

#### `pubspec.yaml` — Flutter Project Manifest

The equivalent of `package.json` for Flutter. Declares:
- App name: `hyperpulsex`
- SDK constraint: `>=3.2.0 <4.0.0`
- All dependencies (see tech stack table)
- Asset declarations: `assets/logo.png` and `assets/exercises/` (all GIF files)

---

#### `lib/main.dart` — App Entry Point

```dart
void main() {
  WidgetsFlutterBinding.ensureInitialized(); // Required before runApp
  runApp(const HyperPulseXApp());
}

class HyperPulseXApp extends StatelessWidget {
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'HyperPulseX',
      theme: AppTheme.darkTheme,    // Custom dark theme
      home: const SplashScreen(),   // First screen shown
    );
  }
}
```

**Routing Flow:**
```
SplashScreen → (check if logged in)
    ├── If YES → HomeScreen (Dashboard)
    └── If NO  → LoginScreen → RegisterScreen (Onboarding + Questionnaire)
```

---

#### `lib/logic/pose_utils.dart` — Math Engine

The **mathematical backbone** of the AI system. Every angle calculation goes through here.

**Key Functions:**

```dart
// 1. calculateAngle(a, b, c)
// Uses atan2 to compute the angle at joint B formed by landmarks A-B-C.
// Returns: degrees (0° to 180°)
// Used for: elbow angle (push-ups), knee angle (squats), hip angle (leg raises)

// 2. getSmoothedAngle(key, a, b, c)
// Applies Exponential Moving Average (EMA) — alpha = 0.1
// Formula: smoothed = (0.1 × current) + (0.9 × previous)
// Why: Raw ML Kit coordinates jitter frame-to-frame. EMA smooths noise.

// 3. getBestLandmark(pose, leftType, rightType)
// ML Kit gives a "likelihood" score (0.0–1.0) per landmark.
// Picks whichever side (left/right) has higher confidence.
// Why: Users may face camera from left or right — only one side is clearly visible.

// 4. isSideView(pose)
// If shoulder width < 60px → user is turned sideways → side view mode.

// 5. isProne(pose) / isUpright(pose)
// Detects body orientation (lying vs standing) by comparing horizontal vs vertical spread.
// Used by planks, crunches, leg raises to verify the user is on the floor.
```

---

#### `lib/logic/exercise_evaluator.dart` — The AI Brain (60 KB)

The **largest and most complex file** in the project. Contains a unique evaluator class for each of the 28 exercises.

**Base Architecture — State Machine Pattern:**

Every exercise evaluator follows the same pattern:

```
State: NEUTRAL
   │ (User starts movement — threshold crossed)
   ▼
State: MOVING (e.g., going DOWN for a squat)
   │ (Peak position reached)
   ▼
State: PEAK (e.g., bottom of squat)
   │ (Returns to start position)
   ▼
State: NEUTRAL  ←── REP COUNTED HERE ✅
```

A rep is **only counted when the user completes the full cycle back to NEUTRAL.** This enforces full range of motion.

**Example — Push-up Evaluator:**
```
Input:  ElbowAngle (from pose_utils.calculateAngle)
DOWN:   ElbowAngle < 140°  →  Voice: "Go Deeper!"
UP:     ElbowAngle > 160°  →  Rep Counted! Voice: "Straighten Arms!"
```

**Example — Squat Evaluator:**
```
Input:  Hip.Y position vs Knee.Y position (pixel coordinates)
DOWN:   Knee.Y - Hip.Y < 10  →  hips at/below knee → "Drive Up!"
UP:     Knee.Y - Hip.Y > 40  →  standing tall → Rep Counted!
```

> **Why pixel thresholds?** ML Kit returns landmark positions as pixel coordinates in the camera preview. Thresholds like `50px` are frame-relative — they work regardless of the user's actual height.

---

#### `lib/logic/sync_service.dart` — Network & Sync Layer

Manages all communication between the app and the backend.

**Base URL:** `https://exercise-app-ppo1.onrender.com/api`

| Method | What It Does |
|---|---|
| `syncUser()` | POSTs user data to `/api/user/sync` — creates or updates cloud profile |
| `fetchUserFromCloud()` | GETs user profile from cloud on login |
| `getRecommendations()` | POSTs fitness profile, gets back personalized exercise list |
| `fetchAllExercises()` | GETs full exercise library; falls back to `LocalExerciseData` if backend fails |
| `syncWorkout()` | POSTs a completed workout record to the cloud |
| `syncHistoryDownstream()` | Pulls cloud workout history and saves missing records to local DB |
| `syncHistoryUpstream()` | Pushes all local workout records up to the cloud |

**Offline Fallback Logic:**
```dart
// Try backend first
// → If response has > 20 exercises: use it (fully seeded database)
// → If response has ≤ 20 exercises: backend returned stubs → use LocalExerciseData
// → If network error: use LocalExerciseData
// This guarantees the exercise library is ALWAYS available
```

---

#### `lib/data/` — Data Layer

| File | Purpose |
|---|---|
| `database_helper.dart` | SQLite manager — creates tables (`users`, `workouts`), handles INSERT/SELECT |
| `local_exercise_data.dart` | Hardcoded backup list of all 28 exercises — the offline guarantee |
| `models/user_model.dart` | Dart class for User — `toJson()` / `fromJson()` for serialization |
| `models/workout_record.dart` | Dart class for WorkoutRecord — matches the backend Workout schema |

---

#### `lib/ui/screens/` — All App Screens

| Screen Folder | Screens Inside | Description |
|---|---|---|
| `onboarding/` | `SplashScreen` | First screen — checks login state, routes accordingly |
| `auth/` | `LoginScreen`, `RegisterScreen` | Username/password login; new user registration |
| `onboarding/` | `QuestionnaireScreen` (35 questions) | Collects fitness goals, injuries, equipment, location |
| `dashboard/` | `HomeScreen`, `ExercisesScreen`, `ProfileScreen` | Main app post-login |
| `workout/` | `ExercisePreviewScreen`, `WorkoutScreen` | Instructional preview + live camera workout session |

---

## 6. The AI Pose Detection — Deep Dive

### How Google ML Kit Works (Step by Step)

```
1. Camera Stream
   Each video frame (30 fps) is sent to ML Kit

2. ML Kit Pose Detector
   Neural Network runs on-device (NNAPI / GPU delegate)
   Outputs: 33 PoseLandmarks for the detected person
   Each landmark: { x: pixels, y: pixels, likelihood: 0.0-1.0 }

3. PoseUtils Math Layer
   calculateAngle(leftShoulder, leftElbow, leftWrist)
   → Returns elbow angle in degrees

4. Exercise Evaluator
   Receives angles + landmark positions
   Runs state machine logic
   Updates rep count + form feedback

5. Output to UI
   Rep counter increments
   Voice coach speaks feedback
   Skeleton overlay drawn on camera preview
```

### The 33 Key Landmarks

ML Kit provides: nose, eyes, ears, shoulders, elbows, wrists, hips, knees, ankles, heels, foot indices — for both left and right sides.

Most exercises use a subset:
- **Push-ups:** Shoulder, Elbow, Wrist (elbow angle)
- **Squats:** Hip, Knee, Ankle (hip vs knee vertical position)
- **Planks:** Shoulder, Hip, Knee (body linearity angle)
- **Pull-ups:** Nose, Wrist, Elbow (nose above wrists)

---

## 7. All 28 Exercises — AI Logic Summary

### Category 1: Cardio / Weight Loss (10 exercises)

| # | Exercise | Key Measurement | Rep Trigger |
|---|---|---|---|
| 1 | Burpees | Hip-Shoulder alignment + Wrist position | Stand upright after plank |
| 2 | Jumping Jacks | Leg spread vs shoulder width + wrist height | Return to starting position |
| 3 | High Knees | Knee Y vs Hip Y | Knee rises above hip line |
| 4 | Mountain Climbers | Knee distance from torso | Knee drives to torso |
| 5 | Jump Squats | Hip depth + cooldown for air time | Full extension after squat |
| 6 | Skaters | Lateral leg distance (curtsy stance) | Feet cross and spread |
| 7 | Butt Kicks | Ankle Y vs Knee + Thigh length | Heel rises to knee level |
| 8 | Tuck Jumps | Both knees above hips simultaneously | Peak tuck achieved |
| 9 | Plank Jacks | Leg width in plank position | Legs spread and return |
| 10 | Sprint in Place | Same as High Knees with faster cooldowns | Rapid alternating knees |

### Category 2: Strength / Muscle Building (7 exercises)

| # | Exercise | Key Measurement | Rep Trigger |
|---|---|---|---|
| 11 | Push-ups | Elbow angle (140° down, 160° up) | Full arm extension |
| 12 | Squats | Knee.Y − Hip.Y (< 10 down, > 40 up) | Return to standing |
| 13 | Lunges | Hip drop vs torso length (> 20% down) | Return to standing height |
| 14 | Glute Bridges | Body angle Shoulder-Hip-Knee (> 165°) | Full hip extension |
| 15 | Calf Raises | Vertical rise vs baseline (> 8% torso height) | Rise and return |
| 16 | Dips | Elbow angle (< 100° down, > 160° up) | Full arm lockout |
| 17 | Pull-ups | Nose Y vs Wrist Y; Elbow angle > 150° | Nose above wrist line |

### Category 3: Core & Statics (11 exercises)

| # | Exercise | Key Measurement | Rep/Hold Trigger |
|---|---|---|---|
| 18 | Plank | Body angle > 160° AND horizontal (|Shoulder.Y - Hip.Y| < 100) | Static hold timer |
| 19 | Crunches | Torso angle (Shoulder-Hip-Knee) < 135° | Curl and release |
| 20 | Bicycle Crunches | Alternating knee driving in | Each knee drive |
| 21 | Leg Raises | Hip angle < 130° up, > 160° down + prone check | Legs up and down |
| 22 | Side Plank | Body angle > 160° AND |Shoulder.Y - Ankle.Y| < 200 | Static hold timer |
| 23 | Superman Holds | Hip Y > Shoulder Y + 20 AND Hip Y > Ankle Y + 20 | Both lifted |
| 24 | Wall Sits | |Hip.Y - Knee.Y| < 50 (thighs parallel) | Static hold timer |
| 25 | Hollow Body Holds | Static hold logic (supine) | Hold duration |
| 26 | L-Sits | Hip angle 70°-110° AND |Hip.Y - Ankle.Y| < 100 | Static hold timer |
| 27 | Nordic Curls | Lean angle from vertical > 30° forward, < 15° return | Controlled lean |
| 28 | V-Ups | Hip angle < 110° AND Hand-to-foot distance < 50% torso | Peak V shape |

---

## 8. Offline-First Architecture — Explained

HyperPulseX follows a **Local-First, Cloud-Second** strategy:

```
USER ACTION: Complete a workout
      │
      ▼
[1] SAVE TO LOCAL SQLite DB immediately  ← 0ms latency, always works
      │
      ▼
[2] ATTEMPT push to MongoDB Atlas cloud  ← needs internet
      │
      ├── SUCCESS → Score updated on leaderboard ✅
      └── FAILURE → Record stays safe locally 🔒
                    Auto-retry on next app open
```

**Benefits:**
- App works on a plane, in a basement, in areas with no signal
- No data loss ever — local DB is the source of truth
- Cloud sync happens transparently in the background
- On next login from a new device → `syncHistoryDownstream()` pulls all records

---

## 9. Scoring / Gamification System

```
REP VALIDATION:
  State Machine must complete full cycle → Rep counted
  "Bad reps" (incomplete range of motion) → Not counted

SCORE FORMULA:
  Points per workout = (Reps × 10) × (Accuracy + 0.5)

  Example: 20 push-ups at 100% accuracy
  = (20 × 10) × (1.0 + 0.5)
  = 200 × 1.5
  = 300 XP

PROFILE ACCUMULATION:
  User.totalScore += pointsEarned (per workout)
  Synced to MongoDB → appears on global leaderboard
```

---

## 10. Data Flow — Full User Journey

```
1. FIRST OPEN
   SplashScreen → No login found → LoginScreen

2. REGISTRATION
   RegisterScreen
     → Fill username, email, password, age, weight, height
     → 35-question Fitness Questionnaire
     → POST /api/user/sync → User created in MongoDB
     → User saved to local SQLite DB
     → Navigate to HomeScreen

3. GETTING RECOMMENDATIONS
   HomeScreen
     → POST /api/recommendations (fitness profile sent)
     → Backend filters 28 exercises by goal, injury, equipment
     → Top 5 shown as "Recommended for You"

4. STARTING A WORKOUT
   ExercisesScreen → Select exercise
     → ExercisePreviewScreen (watch GIF + read steps)
     → WorkoutScreen:
         - Camera opens
         - ML Kit starts pose detection
         - ExerciseEvaluator begins processing landmark stream
         - Voice Coach provides audio feedback
         - Rep counter increments on screen

5. FINISHING A WORKOUT
   WorkoutScreen "Done"
     → WorkoutRecord created (reps, duration, accuracy, calories)
     → DatabaseHelper.saveWorkout() → Local SQLite
     → SyncService.syncWorkout() → Cloud MongoDB (background)
     → User score updated → Results screen shown

6. VIEWING HISTORY
   ProfileScreen
     → DatabaseHelper.getWorkouts() → displays local history
     → fl_chart renders progress graphs
     → table_calendar shows workout days
```

---

## 11. API Communication — Request/Response Examples

### POST /api/recommendations
**Request:**
```json
{
  "q15": "Weight Loss",
  "q6": "No",
  "q31": "Home",
  "q32": ["None"]
}
```
**Response:**
```json
[
  { "title": "Burpees", "goals": ["Weight Loss"], "isInjurySafe": true },
  { "title": "High Knees", "goals": ["Weight Loss", "Cardio"], "isInjurySafe": true }
]
```

### POST /api/workout/sync
**Request:**
```json
{
  "username": "john_doe",
  "exercise_name": "Push-ups",
  "reps": 20,
  "accuracy": 1.0,
  "duration_sec": 45,
  "calories_burned": 12.5,
  "timestamp": "2026-03-22T15:30:00.000Z"
}
```
**Response:**
```json
{
  "message": "Workout synced & Score updated!",
  "pointsEarned": 300
}
```

---

## 12. Security Notes

| Area | Current Status | Production Recommendation |
|---|---|---|
| Passwords | Stored as plaintext (prototype) | Hash with bcrypt |
| Authentication | Username lookup, no JWT | Add JWT tokens |
| API Security | No rate limiting | Add express-rate-limit |
| Score Integrity | Client reports score; server trusts it | Validate score server-side |

---

## 13. Suggested Conference Presentation Flow (15 minutes)

| Segment | Duration | Key Points |
|---|---|---|
| **Opening Hook** | 1 min | "Your phone's camera can now count your reps and correct your form — no subscription or internet needed." |
| **Problem Statement** | 1 min | Personal trainers cost money. Apps rely on self-reporting. HyperPulseX solves both. |
| **Live Demo** | 3 min | Show app detecting a squat → rep count going up → voice feedback → results screen |
| **Architecture Walkthrough** | 3 min | Walk through the 3-layer diagram (camera → ML Kit → evaluator → UI → backend) |
| **AI Logic Deep Dive** | 3 min | Pick push-ups: show angle calculation → state machine → rep count pipeline |
| **Offline-First Strategy** | 2 min | Explain local-first save → background cloud sync |
| **Tech Stack & Scalability** | 1 min | Flutter cross-platform, MongoDB Atlas, Render.com — scales globally |
| **Q&A** | 2 min | Be ready for: accuracy, device support, custom exercises |

---

## 14. Frequently Asked Technical Questions

**Q: How accurate is the rep counting?**
> ML Kit achieves ~95% accuracy in good lighting with the user fully visible. EMA smoothing in `pose_utils.dart` eliminates jitter. The state machine enforces full range of motion — partial reps are never counted.

**Q: Does it work on all Android devices?**
> Yes. Google ML Kit uses NNAPI on Android 8.1+ and falls back to CPU on older devices. Performance scales with device capability.

**Q: Why Flutter instead of native Android?**
> Flutter allows one codebase for both Android and iOS, compiled to native ARM — near-native performance. The premium UI is easier to maintain cross-platform.

**Q: Why MongoDB instead of a relational DB?**
> The fitness profile is a flexible JSON object (35 questionnaire answers that may evolve). NoSQL's schemaless design allows the profile to grow without database migrations.

**Q: What happens if the backend is down?**
> The app continues to function fully. Exercises load from `LocalExerciseData`. Workouts save to SQLite. Sync retries automatically when connectivity restores. Zero user-visible disruption.

**Q: Can it support more exercises?**
> Yes. Adding a new exercise requires: (1) Create a new `ExerciseEvaluator` subclass with threshold logic, (2) Add the exercise record to `seed.js`, (3) Add the GIF to `assets/exercises/`. Fully modular design.

---

## 15. Project Metrics Summary

| Metric | Value |
|---|---|
| Total Exercises Supported | 28 (expandable) |
| Frontend Language | Dart (Flutter) |
| Backend Language | JavaScript (Node.js) |
| AI Framework | Google ML Kit Pose Detection |
| Body Landmarks Tracked | 33 per frame |
| Local Database | SQLite via sqflite |
| Cloud Database | MongoDB Atlas |
| Backend Hosting | Render.com |
| Architecture Pattern | Offline-First / Local-First Sync |
| State Management | Provider + StateMachine per exercise |
| Scoring | Gamified XP with leaderboard sync |

---

*This document provides a complete technical reference for presenting HyperPulseX at any technical conference, hackathon, or project summit.*
