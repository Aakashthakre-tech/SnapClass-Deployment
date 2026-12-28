# SnapClass

SnapClass is a Streamlit application for managing class enrollment and attendance. Teachers can manage subjects and record attendance from classroom photos. Students can create a profile, join subjects, and review their attendance. The application also contains a voice-attendance workflow; its current implementation has issues that need to be resolved before relying on it (see [Known limitations](#known-limitations)).

## Features

### Teacher portal

- Register and sign in with a username and password.
- Create subjects with a code, name, and section.
- Share a subject code and a QR code/link for enrollment.
- Capture classroom photos or upload image files for attendance analysis.
- Review proposed present/absent results before saving attendance.
- View attendance summaries grouped by class session and subject.

### Student portal

- Create a student profile using a camera capture.
- Sign in using face recognition.
- Optionally record a voice sample during registration.
- Enroll in a subject using its code or a shared join link.
- View enrolled subjects and attendance counts, and unenroll from a subject.

### Attendance methods

- **Face attendance:** Classroom photos are scanned for known student faces. Results are limited to students enrolled in the selected subject and can be reviewed before they are saved.
- **Voice attendance:** A teacher-facing workflow and supporting audio pipeline are present in the code, but this feature is not currently reliable. See [Known limitations](#known-limitations).

## Screenshots

| Home | Teacher login |
|---|---|
| ![SnapClass home screen with student and teacher portals](assets/screenshots/home.png) | ![Teacher login screen](assets/screenshots/teacher-login.png) |

| Capture or upload classroom photos | Teacher subject management |
|---|---|
| ![Dialog for capturing or uploading classroom photos](assets/screenshots/photo-capture.png) | ![Teacher dashboard showing subject management](assets/screenshots/teacher-subjects.png) |

## Technology

- Python and Streamlit
- Supabase Python client and Supabase database
- dlib, `face_recognition_models`, NumPy, and scikit-learn for face processing
- Resemblyzer, librosa, and NumPy for voice processing
- pandas, Pillow, bcrypt, and segno for data handling, images, password hashing, and QR generation

Dependencies are listed in [`requirements.txt`](requirements.txt). Most dependencies are not version-pinned, and the repository does not declare a supported Python version.

## Architecture

```text
app.py
├── src/screen/          Home, teacher, and student screens
├── src/components/      Reusable dialogs, cards, headers, and footers
├── src/pipelines/       Face and voice processing
├── src/ui/              Shared page styling
└── database/            Supabase client and database operations
```

- [`app.py`](app.py) configures the Streamlit page and routes between the home, teacher, and student screens. It also handles the `join-code` query parameter.
- [`src/screen/teacher_screen.py`](src/screen/teacher_screen.py) implements teacher registration/login, subject management, attendance capture/review, and attendance records.
- [`src/screen/student_screen.py`](src/screen/student_screen.py) implements face login, student registration, optional voice enrollment, subject enrollment, and student attendance summaries.
- [`src/pipelines/face_pipeline.py`](src/pipelines/face_pipeline.py) extracts face descriptors, trains/caches a classifier from stored student descriptors, and predicts student IDs.
- [`src/pipelines/voice_pipeline.py`](src/pipelines/voice_pipeline.py) loads and segments audio, computes speaker embeddings, and compares them with candidate student embeddings.
- [`database/config.py`](database/config.py) initializes the Supabase client. [`database/db.py`](database/db.py) contains table operations and teacher-password hashing/checking.
- [`src/components/`](src/components/) contains the subject, enrollment, photo, sharing, and attendance dialogs and UI helpers. [`src/ui/base_layout.py`](src/ui/base_layout.py) provides shared styling.

## AI/ML workflows

### Face recognition

1. The dlib frontal-face detector locates faces in a captured or uploaded image.
2. dlib's shape predictor supplies facial landmarks, and its face-recognition model produces a 128-dimensional descriptor.
3. During student registration, the first available descriptor is stored for that student.
4. The face pipeline builds a linear scikit-learn SVC from stored descriptors. A predicted ID is checked against a stored descriptor using Euclidean distance and a hard-coded threshold of `0.6`.
5. Student login requires exactly one detected face. For teacher attendance, each classroom image is analyzed and detected students are matched against the selected subject's enrollment list before results are prepared for confirmation.

### Voice recognition

Student registration can store a Resemblyzer speaker embedding from a short audio sample. For bulk attendance, the pipeline loads classroom audio at 16 kHz, splits non-silent segments with librosa, skips segments shorter than 0.5 seconds, and compares the resulting embeddings with enrolled students' stored voice embeddings.

The current teacher-facing voice flow has implementation defects affecting candidate extraction, similarity-threshold checking, result handling, missing audio handling, and attendance-log fields. Its presence in the interface does not mean end-to-end voice attendance is working. See [Known limitations](#known-limitations).

## Database

The application connects to Supabase and expects the following tables and fields, based on the queries and writes in the source code:

| Table | Fields used by the application | Purpose |
|---|---|---|
| `teachers` | `teacher_id`, `username`, `password`, `name` | Teacher accounts; passwords are stored as bcrypt hashes. |
| `students` | `student_id`, `name`, `face_embedding`, `voice_embedding` | Student profiles and recognition embeddings. Voice embeddings may be absent. |
| `subjects` | `subject_id`, `subject_code`, `name`, `section`, `teacher_id` | Subjects owned by a teacher. |
| `subject_students` | `student_id`, `subject_id` | Student-to-subject enrollment records. |
| `attendance_logs` | `student_id`, `subject_id`, `timestamp`, `is_present` | Present/absent records associated with a student and subject. |

The application queries embedded relationships between these tables: teachers and subjects; students and subjects through `subject_students`; and attendance records with their subjects. The repository does not include SQL migrations or a schema definition. Therefore, primary/foreign-key constraints, indexes, nullability, row-level security policies, and Supabase relationship configuration must be confirmed and set up in the Supabase project; they cannot be established from this repository alone.

## Requirements

- Python (the project does not specify a supported version).
- The dependencies in `requirements.txt`. The dlib-related packages may have platform-specific installation requirements.
- A Supabase project with the tables and relationships expected by the application.
- Streamlit secrets containing `SUPABASE_URL` and `SUPABASE_KEY`.

## Installation and running

Run these commands from the repository root in PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Create `.streamlit/secrets.toml` locally and provide your own Supabase credentials:

```toml
SUPABASE_URL = "https://<your-project>.supabase.co"
SUPABASE_KEY = "<your-supabase-key>"
```

Do not commit this file or paste real credentials into project documentation. `.streamlit/` and `.env` are ignored by the repository's `.gitignore`. Confirm that your Supabase schema and access policies allow the operations the app needs.

Start the app from the repository root:

```powershell
streamlit run app.py
```

The app's generated enrollment links currently use the fixed host `snapclass-as-app.streamlit.app` in [`dialog_share_subject.py`](src/components/dialog_share_subject.py). A different deployment domain is not configured automatically.

## Known limitations

- The voice attendance implementation is present but has apparent defects: it indexes the `.get` method rather than calling it when building candidates; does not guard against missing audio input; creates an invalid set-like result value where a dataframe/log pair is later expected; compares a student ID to the similarity threshold instead of comparing the similarity score; and builds attendance rows with a duplicate `subject_id` key rather than a `student_id`. Treat voice attendance as experimental/unverified until these problems are fixed and the flow is tested.
- There is no tracked database schema/bootstrap script, test suite, or declared Python version.
- The subject-sharing URL points to a fixed Streamlit host.
- No separate roadmap or planned-feature list is present in the tracked project files. This README describes code found in the repository and does not imply additional planned functionality.

## Privacy and credentials

Student face and optional voice embeddings are sent to and stored in the configured Supabase database. Teacher passwords are bcrypt-hashed before insertion. Keep Supabase credentials out of source control and configure database access policies appropriate to your deployment. The repository does not document a biometric-data retention or deletion policy.
