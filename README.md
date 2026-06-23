# 🎯 AI Face Attendance System

A simple AI-powered attendance system built with **OpenCV**, **LBPH Face Recognition**, and **Excel automation**.

The application allows users to:

- Register new faces
- Train a face recognition model
- Recognize people in real time using a webcam
- Automatically record attendance in Excel
- Prevent duplicate attendance entries on the same day

---

# ✨ Features

## 👤 Face Registration
- Capture face samples directly from webcam
- Store images automatically in dataset folders
- Collect up to 100 samples per person

## 🧠 Face Recognition
- Uses OpenCV LBPH Face Recognizer
- Real-time face detection and recognition
- Labels known users automatically
- Unknown faces are flagged instantly

## 📋 Attendance Management
- Attendance stored in Excel (.xlsx)
- Records:
  - Name
  - Date
  - Time
- Prevents duplicate attendance entries on the same day

## 📷 Real-Time Detection
- Webcam-based recognition
- Face tracking
- Name overlay on detected faces
- Confidence-based verification

---

# 🏗 Project Structure

```text
project/
│
├── dataset/
│   ├── Person1/
│   ├── Person2/
│   └── ...
│
├── trainer.yml
├── labels.npy
├── attendance.xlsx
└── main.py
```

---

# 🛠 Technologies Used

- Python
- OpenCV
- NumPy
- OpenPyXL
- Haar Cascade Classifier
- LBPH Face Recognizer

---

# 📦 Installation

## Clone Repository

```bash
git clone https://github.com/your-username/ai-face-attendance-system.git
cd ai-face-attendance-system
```

## Install Dependencies

```bash
pip install opencv-contrib-python
pip install numpy
pip install openpyxl
```

Or:

```bash
pip install opencv-contrib-python numpy openpyxl
```

---

# ▶ Usage

Run:

```bash
python main.py
```

Menu:

```text
1. Register New Face
2. Train Model
3. Start Recognition
4. Exit
```

---

# 👤 Register New Face

1. Select option 1
2. Enter person's name
3. Look at the webcam
4. System captures 100 face samples
5. Press Q to stop early

Samples are stored inside:

```text
dataset/<PersonName>/
```

---

# 🧠 Train Model

After registering faces:

```text
Option 2
```

The system:

- Reads all face samples
- Creates labels
- Trains LBPH recognizer
- Saves:

```text
trainer.yml
labels.npy
```

---

# 📋 Attendance Recognition

Choose:

```text
Option 3
```

The system:

- Opens webcam
- Detects faces
- Identifies registered users
- Records attendance automatically

Example:

```text
Name: Ahmed
Date: 2026-06-23
Time: 09:15:32
```

---

# 📊 Attendance File

Attendance is stored in:

```text
attendance.xlsx
```

Structure:

| Name | Date | Time |
|--------|--------|--------|
| Ahmed | 2026-06-23 | 09:15:32 |
| Mohamed | 2026-06-23 | 09:20:10 |

---

# ⚙ Recognition Logic

Face is considered recognized when:

```python
confidence < 70
```

Otherwise:

```text
Unknown
```

You can adjust the threshold to improve accuracy.

---

# 🚀 Future Improvements

- GUI Interface (Tkinter/PyQt)
- Face Recognition using Deep Learning
- MySQL Database Integration
- Employee ID Support
- Department Management
- Attendance Reports
- PDF Export
- Email Notifications
- Cloud Storage

---

# 🔒 Notes

- Good lighting improves accuracy.
- Multiple samples improve recognition quality.
- Webcam access is required.
- Train the model after adding new faces.

---

# ⭐ Support

If you find this project useful:

- Star the repository
- Fork the project
- Submit improvements
- Report bugs

---

# 📄 License

This project is open-source and available for educational purposes.

---

Made with ❤️ using Python and OpenCV.
