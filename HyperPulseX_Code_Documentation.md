# HyperPulseX — Technical Code Documentation

---

## 1. App Entry Point

**File:** `frontend/lib/main.dart`
**Purpose:** Bootstraps the Flutter app and routes to the splash screen.

```dart
void main() {
  WidgetsFlutterBinding.ensureInitialized();
  runApp(const HyperPulseXApp());
}

class HyperPulseXApp extends StatelessWidget {
  const HyperPulseXApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'HyperPulseX',
      debugShowCheckedModeBanner: false,
      theme: AppTheme.darkTheme,
      home: const SplashScreen(),
    );
  }
}
```

---

## 2. Pose Detection

**File:** `frontend/lib/logic/pose_utils.dart`
**Purpose:** Computes joint angles from ML Kit landmarks with EMA smoothing and body orientation detection.

```dart
class PoseUtils {
  static const double alpha = 0.1;
  static final Map<String, double> _angleHistory = {};

  static double calculateAngle(PoseLandmark a, PoseLandmark b, PoseLandmark c) {
    final double radians =
        math.atan2(c.y - b.y, c.x - b.x) -
        math.atan2(a.y - b.y, a.x - b.x);
    double angle = radians * 180.0 / math.pi;
    angle = angle.abs();
    if (angle > 180.0) angle = 360.0 - angle;
    return angle;
  }

  static double getSmoothedAngle(String key, PoseLandmark a, PoseLandmark b, PoseLandmark c) {
    double currentAngle = calculateAngle(a, b, c);
    double prevAngle = _angleHistory[key] ?? currentAngle;
    double smoothed = (alpha * currentAngle) + ((1.0 - alpha) * prevAngle);
    _angleHistory[key] = smoothed;
    return smoothed;
  }

  static PoseLandmark getBestLandmark(Pose pose, PoseLandmarkType left, PoseLandmarkType right) {
    final lmLeft  = pose.landmarks[left]!;
    final lmRight = pose.landmarks[right]!;
    return lmLeft.likelihood > lmRight.likelihood ? lmLeft : lmRight;
  }

  static bool isSideView(Pose pose) {
    final ls = pose.landmarks[PoseLandmarkType.leftShoulder]!;
    final rs = pose.landmarks[PoseLandmarkType.rightShoulder]!;
    return (ls.x - rs.x).abs() < 60;
  }

  static bool isProne(Pose pose) {
    final shoulder   = pose.landmarks[PoseLandmarkType.leftShoulder]!;
    final hip        = pose.landmarks[PoseLandmarkType.leftHip]!;
    final ankle      = pose.landmarks[PoseLandmarkType.leftAnkle]!;
    final lowerPoint = ankle.likelihood > 0.5 ? ankle : hip;
    return (shoulder.x - lowerPoint.x).abs() > (shoulder.y - lowerPoint.y).abs() * 0.6;
  }

  static bool isUpright(Pose pose) {
    final shoulder   = pose.landmarks[PoseLandmarkType.leftShoulder]!;
    final hip        = pose.landmarks[PoseLandmarkType.leftHip]!;
    final ankle      = pose.landmarks[PoseLandmarkType.leftAnkle]!;
    final lowerPoint = ankle.likelihood > 0.5 ? ankle : hip;
    return (shoulder.y - lowerPoint.y).abs() > (shoulder.x - lowerPoint.x).abs() * 0.6;
  }
}
```

---

## 3. Exercise Evaluator

**File:** `frontend/lib/logic/exercise_evaluator.dart`
**Purpose:** Abstract state-machine base class for all 28 exercise evaluators with rep counting logic.

```dart
enum ExerciseState { neutral, initiating, eccentric, bottom, concentric, completed }

class EvaluationResult {
  final String feedback;
  final String? voiceMessage;
  final bool isRepCompleted;
  final double? currentMetric;

  EvaluationResult({
    this.feedback = "",
    this.voiceMessage,
    this.isRepCompleted = false,
    this.currentMetric,
  });
}

abstract class ExerciseEvaluator {
  int repCount         = 0;
  ExerciseState state  = ExerciseState.neutral;
  int cooldownFrames   = 0;
  int stabilityCounter = 0;

  EvaluationResult evaluate(Pose pose);

  bool checkCooldown() {
    if (cooldownFrames > 0) { cooldownFrames--; return true; }
    return false;
  }

  void triggerCooldown({int newFrames = 10}) => cooldownFrames = newFrames;

  void reset() {
    repCount         = 0;
    state            = ExerciseState.neutral;
    cooldownFrames   = 0;
    stabilityCounter = 0;
  }

  static ExerciseEvaluator getEvaluator(String exerciseName) {
    final n = exerciseName.toLowerCase();
    if (n.contains("push-up") || n.contains("pushup")) return PushupEvaluator();
    if (n.contains("squat") && !n.contains("jump"))    return SquatEvaluator();
    if (n.contains("jump squat"))   return JumpSquatEvaluator();
    if (n.contains("lunge"))        return LungeEvaluator();
    if (n.contains("plank jack"))   return PlankJackEvaluator();
    if (n.contains("side plank"))   return SidePlankEvaluator();
    if (n.contains("plank"))        return PlankEvaluator();
    if (n.contains("crunch"))       return CrunchesEvaluator();
    if (n.contains("leg raise"))    return LegRaiseEvaluator();
    if (n.contains("v-up"))         return VUpEvaluator();
    if (n.contains("glute bridge")) return GluteBridgeEvaluator();
    if (n.contains("high knee"))    return HighKneesEvaluator();
    if (n.contains("jumping jack")) return JumpingJackEvaluator();
    if (n.contains("dip"))          return DipEvaluator();
    if (n.contains("pull"))         return PullupsEvaluator();
    if (n.contains("calf"))         return CalfRaiseEvaluator();
    if (n.contains("nordic"))       return NordicCurlEvaluator();
    return GenericEvaluator();
  }
}
```

---

### 3.1 Push-up Evaluator

**File:** `frontend/lib/logic/exercise_evaluator.dart`
**Purpose:** Counts push-up reps by tracking elbow flexion angle through a two-phase state machine.

```dart
class PushupEvaluator extends ExerciseEvaluator {
  @override
  EvaluationResult evaluate(Pose pose) {
    final shoulder = PoseUtils.getBestLandmark(pose,
        PoseLandmarkType.leftShoulder, PoseLandmarkType.rightShoulder);
    final elbow = PoseUtils.getBestLandmark(pose,
        PoseLandmarkType.leftElbow, PoseLandmarkType.rightElbow);
    final wrist = PoseUtils.getBestLandmark(pose,
        PoseLandmarkType.leftWrist, PoseLandmarkType.rightWrist);

    if (shoulder.likelihood < 0.2 || elbow.likelihood < 0.2) {
      return EvaluationResult(feedback: "Show Arms");
    }

    double angle = PoseUtils.getSmoothedAngle("pushup", shoulder, elbow, wrist);

    if (angle > 160) {
      if (state == ExerciseState.bottom) {
        repCount++;
        triggerCooldown(newFrames: 15);
        state = ExerciseState.neutral;
        return EvaluationResult(feedback: "Good!", isRepCompleted: true, currentMetric: 180);
      }
    } else if (angle < 140) {
      state = ExerciseState.bottom;
      return EvaluationResult(feedback: "Push Up!", currentMetric: angle);
    }

    return state == ExerciseState.neutral
        ? EvaluationResult(feedback: "Go Deeper!", currentMetric: angle)
        : EvaluationResult(feedback: "Straighten Arms!", currentMetric: angle);
  }
}
```

---

### 3.2 Squat Evaluator

**File:** `frontend/lib/logic/exercise_evaluator.dart`
**Purpose:** Counts squat reps using hip-to-knee pixel depth to determine squat phase.

```dart
class SquatEvaluator extends ExerciseEvaluator {
  @override
  EvaluationResult evaluate(Pose pose) {
    final hip  = PoseUtils.getBestLandmark(pose,
        PoseLandmarkType.leftHip, PoseLandmarkType.rightHip);
    final knee = PoseUtils.getBestLandmark(pose,
        PoseLandmarkType.leftKnee, PoseLandmarkType.rightKnee);

    if (hip.likelihood < 0.3 || knee.likelihood < 0.3) {
      return EvaluationResult(feedback: "Show Full Body");
    }

    double depth    = knee.y - hip.y;
    bool isStanding = depth > 40;
    bool isDeep     = depth < 10;

    if (state == ExerciseState.neutral && isDeep) {
      state = ExerciseState.eccentric;
      return EvaluationResult(feedback: "Drive Up!", currentMetric: 180);
    }

    if (state == ExerciseState.eccentric && isStanding) {
      repCount++;
      triggerCooldown(newFrames: 25);
      state = ExerciseState.neutral;
      return EvaluationResult(feedback: "Good Squat!", isRepCompleted: true, currentMetric: 180);
    }

    double metric = (1.0 - (depth / 100)) * 180;
    metric = metric.clamp(0, 180);

    return state == ExerciseState.eccentric
        ? EvaluationResult(feedback: "Push Up!",   currentMetric: metric)
        : EvaluationResult(feedback: "Squat Down", currentMetric: metric);
  }
}
```

---

### 3.3 Crunch Evaluator

**File:** `frontend/lib/logic/exercise_evaluator.dart`
**Purpose:** Counts crunches by tracking shoulder-hip-knee angle flexion.

```dart
class CrunchesEvaluator extends ExerciseEvaluator {
  @override
  EvaluationResult evaluate(Pose pose) {
    final shoulder = PoseUtils.getBestLandmark(pose,
        PoseLandmarkType.leftShoulder, PoseLandmarkType.rightShoulder);
    final hip  = PoseUtils.getBestLandmark(pose,
        PoseLandmarkType.leftHip, PoseLandmarkType.rightHip);
    final knee = PoseUtils.getBestLandmark(pose,
        PoseLandmarkType.leftKnee, PoseLandmarkType.rightKnee);

    double angle = PoseUtils.getSmoothedAngle("crunch", shoulder, hip, knee);

    if (angle < 135) {
      state = ExerciseState.concentric;
      return EvaluationResult(feedback: "Squeeze");
    } else {
      if (state == ExerciseState.concentric) {
        repCount++;
        triggerCooldown();
        state = ExerciseState.neutral;
        return EvaluationResult(feedback: "Good!", isRepCompleted: true);
      }
    }
    return EvaluationResult(feedback: "Crunch Up", currentMetric: angle);
  }
}
```

---

### 3.4 Leg Raise Evaluator

**File:** `frontend/lib/logic/exercise_evaluator.dart`
**Purpose:** Counts leg raises with orientation guard to prevent false reps while standing.

```dart
class LegRaiseEvaluator extends ExerciseEvaluator {
  @override
  EvaluationResult evaluate(Pose pose) {
    final shoulder = PoseUtils.getBestLandmark(pose,
        PoseLandmarkType.leftShoulder, PoseLandmarkType.rightShoulder);
    final hip  = PoseUtils.getBestLandmark(pose,
        PoseLandmarkType.leftHip, PoseLandmarkType.rightHip);
    final knee = PoseUtils.getBestLandmark(pose,
        PoseLandmarkType.leftKnee, PoseLandmarkType.rightKnee);

    if (shoulder.likelihood < 0.3 || hip.likelihood < 0.3) {
      return EvaluationResult(feedback: "Show Full Body");
    }

    if ((shoulder.y - hip.y).abs() > 150) {
      return EvaluationResult(feedback: "Lie Flat!");
    }

    double hipAngle = PoseUtils.getSmoothedAngle("leg_raise", shoulder, hip, knee);

    if (hipAngle < 130) {
      state = ExerciseState.concentric;
      return EvaluationResult(feedback: "Lower Slowly", currentMetric: hipAngle);
    } else if (state == ExerciseState.concentric && hipAngle > 160) {
      repCount++;
      triggerCooldown(newFrames: 25);
      state = ExerciseState.neutral;
      return EvaluationResult(feedback: "Good Lift!", isRepCompleted: true, currentMetric: 180);
    }
    return EvaluationResult(feedback: "Lift Legs", currentMetric: hipAngle);
  }
}
```

---

### 3.5 V-Up Evaluator

**File:** `frontend/lib/logic/exercise_evaluator.dart`
**Purpose:** Counts V-ups using both hip angle and wrist-to-ankle proximity as peak detection.

```dart
class VUpEvaluator extends ExerciseEvaluator {
  @override
  EvaluationResult evaluate(Pose pose) {
    final shoulder = PoseUtils.getBestLandmark(pose,
        PoseLandmarkType.leftShoulder, PoseLandmarkType.rightShoulder);
    final hip   = PoseUtils.getBestLandmark(pose,
        PoseLandmarkType.leftHip, PoseLandmarkType.rightHip);
    final knee  = PoseUtils.getBestLandmark(pose,
        PoseLandmarkType.leftKnee, PoseLandmarkType.rightKnee);
    final ankle = PoseUtils.getBestLandmark(pose,
        PoseLandmarkType.leftAnkle, PoseLandmarkType.rightAnkle);
    final wrist = PoseUtils.getBestLandmark(pose,
        PoseLandmarkType.leftWrist, PoseLandmarkType.rightWrist);

    double hipAngle  = PoseUtils.getSmoothedAngle("vup_hip", shoulder, hip, knee);
    double torsoLen  = _dist(shoulder, hip).clamp(20, double.infinity);
    double touchDist = _dist(wrist, ankle);

    bool isPeak = hipAngle < 110 && touchDist < (torsoLen * 0.5);
    bool isFlat = hipAngle > 150;

    if (state == ExerciseState.neutral && isPeak) {
      state = ExerciseState.concentric;
      return EvaluationResult(feedback: "Hold!", currentMetric: 180);
    } else if (state == ExerciseState.concentric && isFlat) {
      repCount++;
      triggerCooldown(newFrames: 20);
      state = ExerciseState.neutral;
      return EvaluationResult(feedback: "Good V-Up!", isRepCompleted: true, currentMetric: 180);
    }

    return state == ExerciseState.concentric
        ? EvaluationResult(feedback: "Lower Slowly", currentMetric: hipAngle)
        : EvaluationResult(feedback: "Reach for Toes!", currentMetric: 180 - hipAngle);
  }

  double _dist(PoseLandmark p1, PoseLandmark p2) =>
      math.sqrt(math.pow(p1.x - p2.x, 2) + math.pow(p1.y - p2.y, 2));
}
```

---

## 4. Database

**File:** `frontend/lib/data/database_helper.dart`
**Purpose:** Singleton SQLite manager with schema creation, versioned migrations, and CRUD operations.

```dart
class DatabaseHelper {
  static final DatabaseHelper instance = DatabaseHelper._init();
  static Database? _database;
  DatabaseHelper._init();

  Future<Database> get database async {
    if (_database != null) return _database!;
    _database = await _initDB('hyperpulsex.db');
    return _database!;
  }

  Future<Database> _initDB(String filePath) async {
    final path = join(await getDatabasesPath(), filePath);
    return await openDatabase(path, version: 3, onCreate: _createDB, onUpgrade: _upgradeDB);
  }

  Future _upgradeDB(Database db, int oldVersion, int newVersion) async {
    if (oldVersion < 2) {
      await db.execute("ALTER TABLE users ADD COLUMN total_score INTEGER DEFAULT 0");
    }
    if (oldVersion < 3) {
      await db.execute("ALTER TABLE users ADD COLUMN email TEXT DEFAULT 'old_user@example.com'");
    }
  }

  Future _createDB(Database db, int version) async {
    await db.execute('''
CREATE TABLE users (
  id            INTEGER PRIMARY KEY AUTOINCREMENT,
  username      TEXT NOT NULL,
  email         TEXT NOT NULL,
  password      TEXT,
  age           INTEGER NOT NULL,
  gender        TEXT NOT NULL,
  height_cm     REAL NOT NULL,
  weight_kg     REAL NOT NULL,
  total_score   INTEGER DEFAULT 0,
  created_at    TEXT NOT NULL
)''');

    await db.execute('''
CREATE TABLE fitness_profiles (
  id           INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id      INTEGER NOT NULL,
  answers_json TEXT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES users (id) ON DELETE CASCADE
)''');

    await db.execute('''
CREATE TABLE workouts (
  id              INTEGER PRIMARY KEY AUTOINCREMENT,
  username        TEXT NOT NULL,
  exercise_name   TEXT NOT NULL,
  reps            INTEGER NOT NULL,
  accuracy        REAL NOT NULL,
  duration_sec    INTEGER NOT NULL,
  calories_burned REAL NOT NULL,
  timestamp       TEXT NOT NULL
)''');
  }

  Future<int> createUser(User user) async =>
      (await instance.database).insert('users', user.toJson());

  Future<User?> getUser(String username) async {
    final maps = await (await instance.database).query(
        'users', where: 'username = ?', whereArgs: [username]);
    return maps.isNotEmpty ? User.fromJson(maps.first) : null;
  }

  Future<int> updateScore(int userId, int points) async {
    final db   = await instance.database;
    final user = await getUserById(userId);
    if (user == null) return 0;
    return db.update('users',
        {'total_score': user.totalScore + points},
        where: 'id = ?', whereArgs: [userId]);
  }

  Future<int> saveWorkout(WorkoutRecord record) async =>
      (await instance.database).insert('workouts', record.toJson());

  Future<List<WorkoutRecord>> getWorkouts(String username) async {
    final result = await (await instance.database).query(
        'workouts',
        where: 'username = ?',
        whereArgs: [username],
        orderBy: 'timestamp DESC');
    return result.map((json) => WorkoutRecord.fromJson(json)).toList();
  }
}
```

---

## 5. Sync Service

**File:** `frontend/lib/logic/sync_service.dart`
**Purpose:** Manages REST API calls with offline fallback and bi-directional workout sync.

```dart
class SyncService {
  static String baseUrl = "https://exercise-app-ppo1.onrender.com/api";

  static Future<User?> syncUser(User user, Map<String, dynamic> profile) async {
    final response = await http.post(
      Uri.parse("$baseUrl/user/sync"),
      headers: {"Content-Type": "application/json"},
      body: json.encode({"user": user.toJson(), "profile": profile}),
    ).timeout(const Duration(seconds: 10));

    if (response.statusCode == 200) {
      final data = json.decode(response.body);
      return User.fromJson(data['user']);
    }
    throw Exception("Sync failed: ${response.body}");
  }

  static Future<List<Map<String, dynamic>>> getRecommendations(
      Map<String, dynamic> profile) async {
    try {
      final response = await http.post(
        Uri.parse("$baseUrl/recommendations"),
        headers: {"Content-Type": "application/json"},
        body: json.encode(profile),
      ).timeout(const Duration(seconds: 10));
      if (response.statusCode == 200) {
        return List<Map<String, dynamic>>.from(json.decode(response.body));
      }
    } catch (_) {}
    return [];
  }

  static Future<List<Map<String, dynamic>>> fetchAllExercises() async {
    try {
      final response = await http.get(Uri.parse("$baseUrl/exercises"))
          .timeout(const Duration(seconds: 10));
      if (response.statusCode == 200) {
        final list = List<Map<String, dynamic>>.from(json.decode(response.body));
        if (list.length > 20) return list;
      }
    } catch (_) {}
    return LocalExerciseData.exercises;
  }

  static Future<bool> syncWorkout(WorkoutRecord record) async {
    try {
      final response = await http.post(
        Uri.parse("$baseUrl/workout/sync"),
        headers: {"Content-Type": "application/json"},
        body: json.encode(record.toJson()),
      ).timeout(const Duration(seconds: 10));
      return response.statusCode == 200;
    } catch (_) {
      return false;
    }
  }

  static Future<void> syncHistoryDownstream(String username) async {
    try {
      final response = await http.get(
          Uri.parse("$baseUrl/workout/history/$username"))
          .timeout(const Duration(seconds: 5));

      if (response.statusCode != 200) return;

      final cloudRecords    = json.decode(response.body) as List<dynamic>;
      final local           = await DatabaseHelper.instance.getWorkouts(username);
      final localTimestamps = local.map((w) => w.timestamp.toIso8601String()).toSet();

      for (var record in cloudRecords) {
        if (!localTimestamps.contains(record['timestamp'])) {
          await DatabaseHelper.instance.saveWorkout(WorkoutRecord(
            username:       username,
            exerciseName:   record['exerciseName'],
            reps:           record['reps'],
            accuracy:       (record['accuracy'] as num).toDouble(),
            durationSec:    record['durationSec'],
            caloriesBurned: (record['caloriesBurned'] as num).toDouble(),
            timestamp:      DateTime.parse(record['timestamp']),
          ));
        }
      }
    } catch (e) {}
  }

  static Future<void> syncHistoryUpstream(String username) async {
    final localRecords = await DatabaseHelper.instance.getWorkouts(username);
    for (var record in localRecords) {
      await syncWorkout(record);
    }
  }
}
```

---

## 6. Backend API

**File:** `backend/server.js`
**Purpose:** Express.js server exposing 6 REST endpoints with MongoDB graceful degradation.

```javascript
const express  = require('express');
const mongoose = require('mongoose');
const cors     = require('cors');
const dotenv   = require('dotenv');

dotenv.config();

const app  = express();
const PORT = process.env.PORT || 5000;

app.use(cors());
app.use(express.json());

let isDbConnected = false;
mongoose.connect(process.env.MONGODB_URI, { serverSelectionTimeoutMS: 5000 })
  .then(() => { isDbConnected = true; })
  .catch(() => {});

const FALLBACK_EXERCISES = [
  { name: "Push-ups",        goals: ["Muscle Building", "Weight Loss"], isInjurySafe: true, equipmentNeeded: ["None"], location: "Any" },
  { name: "Squats",          goals: ["Muscle Building", "Weight Loss"], isInjurySafe: true, equipmentNeeded: ["None"], location: "Any" },
  { name: "Lunges",          goals: ["Weight Loss", "Toning"],          isInjurySafe: true, equipmentNeeded: ["None"], location: "Any" },
  { name: "Sprint in Place", goals: ["Weight Loss", "Cardio"],          isInjurySafe: true, equipmentNeeded: ["None"], location: "Any" },
];

const User     = require('./models/User');
const Workout  = require('./models/Workout');
const Exercise = require('./models/Exercise');

app.post('/api/recommendations', async (req, res) => {
  try {
    const { q15: goal, q6: hasInjuries, q31: location, q32: equipment } = req.body;
    let exercises = isDbConnected ? await Exercise.find({}) : [];
    if (exercises.length === 0) exercises = FALLBACK_EXERCISES;

    const filtered = exercises.filter(ex => {
      const goalMatch = ex.goals.includes(goal) || goal === "General Fitness";
      if (hasInjuries === "Yes" && !ex.isInjurySafe) return false;
      const needsEquip = ex.equipmentNeeded.some(e => e !== "None" && !(equipment || []).includes(e));
      if (needsEquip) return false;
      return goalMatch;
    });

    res.json(filtered.slice(0, 5));
  } catch (_) {
    res.json(FALLBACK_EXERCISES.slice(0, 3));
  }
});

app.get('/api/exercises', async (req, res) => {
  let exercises = isDbConnected ? await Exercise.find({}) : [];
  res.json(exercises.length > 0 ? exercises : FALLBACK_EXERCISES);
});

app.get('/api/user/profile/:username', async (req, res) => {
  const user = await User.findOne({ username: req.params.username });
  user ? res.json(user) : res.status(404).json({ error: "User not found" });
});

app.post('/api/user/sync', async (req, res) => {
  const { user: userData, profile: profileData } = req.body;
  const user = await User.findOneAndUpdate(
    { email: userData.email },
    { ...userData, fitnessProfile: profileData },
    { upsert: true, new: true }
  );
  res.json({ message: "User synced", user });
});

app.post('/api/workout/sync', async (req, res) => {
  const raw = req.body;
  const workoutData = {
    username:       raw.username,
    exerciseName:   raw.exercise_name || raw.exerciseName,
    reps:           raw.reps,
    accuracy:       raw.accuracy,
    durationSec:    raw.duration_sec || raw.durationSec,
    caloriesBurned: raw.calories_burned || raw.caloriesBurned,
    timestamp:      raw.timestamp,
  };

  await Workout.findOneAndUpdate(
    { username: workoutData.username, timestamp: workoutData.timestamp },
    workoutData,
    { upsert: true, new: true }
  );

  const points = Math.floor((workoutData.reps * 10) * (workoutData.accuracy + 0.5));
  await User.findOneAndUpdate(
    { username: workoutData.username },
    { $inc: { totalScore: points } }
  );

  res.json({ message: "Workout synced & Score updated!", pointsEarned: points });
});

app.get('/api/workout/history/:username', async (req, res) => {
  const history = await Workout.find({ username: req.params.username });
  res.json(history);
});

app.listen(PORT, '0.0.0.0');
```

---

## 7. Data Models

**File:** `backend/models/User.js` · `backend/models/Workout.js` · `backend/models/Exercise.js`
**Purpose:** Mongoose schemas defining the cloud data structure for users, workouts, and the exercise library.

```javascript
const UserSchema = new mongoose.Schema({
  username:       { type: String, required: true },
  email:          { type: String, required: true, unique: true },
  password:       { type: String },
  age:            Number,
  gender:         String,
  heightCm:       Number,
  weightKg:       Number,
  fitnessProfile: { type: Object },
  totalScore:     { type: Number, default: 0 },
  createdAt:      { type: Date,   default: Date.now },
});

const WorkoutSchema = new mongoose.Schema({
  username:       { type: String, required: true },
  exerciseName:   { type: String, required: true },
  reps:           { type: Number, default: 0 },
  durationSec:    { type: Number, default: 0 },
  accuracy:       { type: Number, default: 0 },
  caloriesBurned: { type: Number, default: 0 },
  timestamp:      { type: String, default: () => new Date().toISOString() },
});

const ExerciseSchema = new mongoose.Schema({
  title:           { type: String, required: true },
  subtitle:        { type: String, required: true },
  goals:           [String],
  equipmentNeeded: [String],
  location:        { type: String, enum: ["Home", "Gym", "Outdoor", "Any"], default: "Any" },
  intensity:       { type: String, enum: ["Low", "Medium", "High"] },
  isInjurySafe:    { type: Boolean, default: true },
  difficulty:      { type: String, enum: ["Beginner", "Intermediate", "Advanced"] },
  steps:           [String],
  description:     String,
});
```

---

## 8. XP Scoring Formula

**File:** `backend/server.js`
**Purpose:** Calculates gamification XP points per workout based on rep count and form accuracy.

```javascript
const points = Math.floor((workoutData.reps * 10) * (workoutData.accuracy + 0.5));

await User.findOneAndUpdate(
  { username: workoutData.username },
  { $inc: { totalScore: points } }
);
```

---

## 9. Offline-First Save Pattern

**File:** `frontend/lib/logic/sync_service.dart`
**Purpose:** Guarantees zero data loss by saving locally first, then syncing to cloud in background.

```dart
Future<void> finishWorkout(WorkoutRecord record) async {
  await DatabaseHelper.instance.saveWorkout(record);
  final synced = await SyncService.syncWorkout(record);
}

Future<void> onAppLaunch(String username) async {
  await SyncService.syncHistoryUpstream(username);
  await SyncService.syncHistoryDownstream(username);
}
```
