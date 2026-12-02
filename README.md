# SnapClass – AI-Based Attendance Management System

**Making Attendance Faster Using Artificial Intelligence**

SnapClass is an AI-powered attendance management system that automates classroom attendance using **Face Recognition and Voice Recognition**. It reduces the time and manual effort required by teachers to record student attendance.

The application allows teachers to manage subjects, enroll students, take attendance using classroom photographs or audio recordings, and maintain attendance records. Students can register their profiles, join subjects, and view their attendance.

---

## 🚀 Features

### 1. Face Recognition-Based Attendance
- Upload classroom photographs.
- Detect and recognize registered students using facial features.
- Generate face embeddings using Dlib.
- Use a Support Vector Machine (SVM) classifier for student identification.
- Automatically generate Present and Absent records.
- Allow teachers to review and confirm attendance before saving.

### 2. Voice Recognition-Based Attendance
- Record classroom audio.
- Extract voice embeddings using Resemblyzer.
- Identify students by comparing voice embeddings.
- Process multiple speakers from audio recordings.
- Generate attendance results for teacher confirmation.

### 3. Teacher Portal
- Teacher registration and login.
- Secure password hashing using bcrypt.
- Create and manage subjects.
- Share subject joining codes.
- Take attendance using face or voice recognition.
- View attendance records.

### 4. Student Portal
- Student registration and face-based login.
- Enroll in subjects using joining codes.
- Register face and voice profiles.
- View enrolled subjects.
- Check attendance records.

### 5. Database Management
- Store teacher and student information.
- Store facial and voice embeddings.
- Manage subjects and student enrollments.
- Maintain attendance records using Supabase.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Web application interface |
| Dlib | Face detection and facial feature extraction |
| Face Recognition Models | Pre-trained facial recognition models |
| Scikit-learn | SVM classification |
| NumPy | Numerical operations and embeddings |
| Pandas | Attendance data management |
| Resemblyzer | Voice recognition and embeddings |
| Librosa | Audio processing |
| Supabase | Cloud database |
| bcrypt | Password hashing |
| Pillow | Image processing |
| Segno | QR code generation |

---

## 📂 Project Structure

```text
ai-attendance-project-app/
│
├── app.py
├── requirements.txt
├── README.md
│
└── src/
    │
    ├── components/
    │   ├── dialog_add_photo.py
    │   ├── dialog_attendance_results.py
    │   ├── dialog_auto_enroll.py
    │   ├── dialog_create_subject.py
    │   ├── dialog_enroll.py
    │   ├── dialog_share_subject.py
    │   ├── dialog_voice_attendance.py
    │   ├── header.py
    │   ├── footer.py
    │   └── subject_card.py
    │
    ├── database/
    │   ├── config.py
    │   └── db.py
    │
    ├── pipelines/
    │   ├── face_pipeline.py
    │   └── voice_pipeline.py
    │
    ├── screens/
    │   ├── home_screen.py
    │   ├── teacher_screen.py
    │   └── student_screen.py
    │
    └── ui/
        └── base_layout.py
```

---

## 🧠 How It Works

### Face Recognition Workflow

1. The teacher selects a subject.
2. Classroom photographs are uploaded.
3. Images are converted into numerical arrays using NumPy.
4. Dlib detects faces and extracts 128-dimensional facial embeddings.
5. The SVM classifier predicts the identity of detected students.
6. The predicted identities are checked against enrolled students.
7. The system generates Present and Absent records.
8. The teacher reviews and confirms the results.
9. Attendance is saved in Supabase.

### Voice Recognition Workflow

1. The teacher selects a subject.
2. Classroom audio is recorded.
3. Librosa processes the audio.
4. Resemblyzer extracts voice embeddings.
5. The system compares the extracted embeddings with registered student voice embeddings.
6. Students are identified using similarity scores.
7. Attendance results are generated.
8. The teacher reviews and confirms the attendance.
9. Records are stored in Supabase.


## 📊 AI Models and Algorithms

### Face Recognition
- Face Detection: Dlib Frontal Face Detector.
- Facial Landmark Detection: Dlib Shape Predictor.
- Feature Extraction: Dlib Face Recognition Model.
- Face Embedding: 128-dimensional facial feature vector.
- Classification: Support Vector Machine (SVM) with a linear kernel.
- Similarity Check: Euclidean distance with a resemblance threshold of 0.6.

### Voice Recognition
- Audio Processing: Librosa.
- Voice Embedding Extraction: Resemblyzer.
- Speaker Identification: Cosine similarity.
- Similarity Threshold: 0.65.

---

## 🔐 Security

- Teacher passwords are hashed using bcrypt before being stored.
- Supabase credentials are loaded through Streamlit secrets.
- Teacher and student information is maintained in the database.

---

## 🎯 Project Objectives

- Automate the traditional attendance process.
- Reduce manual attendance-taking time.
- Use AI for face and voice-based student identification.
- Maintain centralized attendance records.
- Provide an easy-to-use interface for teachers and students.
- Improve attendance management through automation.

---

## 🔮 Future Improvements

- Real-time classroom attendance using live camera feeds.
- Improved recognition accuracy in different lighting conditions.
- Liveness detection to prevent photo-based impersonation.
- Enhanced multi-speaker voice recognition.
- Attendance analytics and visualization.
- Export attendance reports in PDF and Excel formats.
- Improved authentication and role-based access control.

---

## 👩‍💻 Contributors

**SnapClass – AI-Based Attendance Management System**

Developed using Python, Artificial Intelligence, Machine Learning, and Supabase.

---

## 📜 License

This project is developed for educational and academic purposes.