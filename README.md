# AI Face Detection using OpenCV

A real-time face detection application built using **Python and OpenCV**. The application uses a webcam to detect human faces, draws bounding boxes around each detected face, and **continuously displays the number of faces detected in the current frame**.

The main objective of this project is to demonstrate real-time face detection and **live face counting** using OpenCV's Haar Cascade Classifier.

---

## 📌 Project Overview

This project detects multiple human faces from a live webcam feed and provides an instant count of the faces detected in each video frame.

For every frame captured from the webcam, the application:

1. Captures the live video frame
2. Converts the frame to grayscale
3. Detects human faces using a pre-trained Haar Cascade Classifier
4. Counts the detected faces
5. Draws a bounding box around each detected face
6. Displays the live face count on the screen
7. Continuously updates the count as the camera view changes

---

## ⭐ Main Feature — Live Face Counting

The main feature of this project is **real-time face counting**.

The application does not only detect faces. It also **counts how many faces are currently visible in the webcam frame** and displays the count continuously.

For example:

```text
        LIVE CAMERA
   ┌─────────────────────┐
   │  👤        👤       │
   │                     │
   │       👤            │
   └─────────────────────┘

      Faces Detected: 3
````

If the number of people in front of the camera changes, the displayed count changes automatically.

```text
1 face  → Faces Detected: 1
2 faces → Faces Detected: 2
3 faces → Faces Detected: 3
4 faces → Faces Detected: 4
```

This allows the application to provide a simple **real-time people counting capability based on detected faces**.

---

## 🎯 Project Purpose

This project was developed as part of my hands-on learning journey in **Artificial Intelligence, Computer Vision, and Python development**.

The main purpose is to gain practical experience with:

* Real-time computer vision
* Webcam video processing
* Face detection
* Image preprocessing
* Object detection using Haar Cascade
* Multiple face detection
* Real-time face counting

---

## 🚀 Key Features

* 🎥 Real-time webcam face detection
* 👥 Multiple face detection
* 🔢 **Live face counting**
* 🔲 Bounding box around each detected face
* 🔄 Continuous frame-by-frame processing
* 📊 Dynamic face count based on the current frame
* 📷 Webcam availability check
* ⌨️ `Q` and `ESC` keyboard controls
* ⚡ Lightweight OpenCV-based implementation

---

## 🛠️ Technologies Used

| Technology              | Purpose                              |
| ----------------------- | ------------------------------------ |
| Python                  | Application development              |
| OpenCV                  | Computer vision and video processing |
| Haar Cascade Classifier | Face detection                       |
| Webcam                  | Real-time video input                |

---

## 📂 Project Structure

```text
face-detection-opencv/
│
├── face-detection-opencv.py
├── requirements.txt
├── .gitignore
├── README.md
└── output.png
```

### File Description

#### `face-detection-opencv.py`

The main Python program responsible for:

* Accessing the webcam
* Capturing video frames
* Converting frames to grayscale
* Detecting faces
* Counting detected faces
* Drawing bounding boxes
* Displaying the live face count
* Handling keyboard controls

#### `requirements.txt`

Contains the Python dependency required to run the project.

```text
opencv-python==4.13.0.92
```

#### `.gitignore`

Prevents unnecessary files from being tracked by Git, including:

* Python cache files
* Virtual environments
* IDE configuration files
* Unnecessary images and videos

#### `README.md`

Contains the complete project documentation, setup instructions, workflow, and implementation details.

#### `output.png`

A sample screenshot showing the actual face detection output and live face count.

---

## ⚙️ Requirements

Before running the project, make sure you have:

* Python 3.x
* A working webcam
* pip
* OpenCV

Check your Python version:

```bash
python --version
```

Check pip:

```bash
python -m pip --version
```

---

## 📥 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yuvashreedhanasekaren-coder/face-detection-opencv.git
```

### 2. Navigate to the Project Directory

```bash
cd face-detection-opencv
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

---

## ▶️ How to Run

Run the application using:

```bash
python face-detection-opencv.py
```

Once the application starts:

1. The default webcam opens.
2. The live video feed is displayed.
3. Faces are detected in real time.
4. A bounding box is drawn around every detected face.
5. The current number of detected faces is displayed.
6. The face count updates continuously as the camera view changes.

### Exit Controls

Press:

```text
Q
```

or:

```text
ESC
```

to close the webcam window and stop the application.

---

## 🔍 How It Works

The application follows a simple computer vision pipeline:

```text
                 ┌───────────────┐
                 │    Webcam     │
                 └───────┬───────┘
                         │
                         ▼
                 ┌───────────────┐
                 │ Capture Frame │
                 └───────┬───────┘
                         │
                         ▼
                 ┌───────────────┐
                 │ Convert to    │
                 │   Grayscale   │
                 └───────┬───────┘
                         │
                         ▼
                 ┌───────────────┐
                 │ Haar Cascade  │
                 │ Face Detector │
                 └───────┬───────┘
                         │
                         ▼
                 ┌───────────────┐
                 │ Detect Faces  │
                 └───────┬───────┘
                         │
                         ▼
                 ┌───────────────┐
                 │  Count Faces  │
                 └───────┬───────┘
                         │
                         ▼
                 ┌───────────────┐
                 │ Draw Bounding │
                 │     Boxes     │
                 └───────┬───────┘
                         │
                         ▼
                 ┌───────────────┐
                 │ Display Live  │
                 │   Face Count  │
                 └───────────────┘
```

---

## 🧠 Haar Cascade Classifier

The project uses OpenCV's pre-trained:

```text
haarcascade_frontalface_default.xml
```

Haar Cascade is a machine-learning-based object detection method that can be used to detect objects such as human faces.

In this project, the classifier is used to detect **frontal human faces** from each webcam frame.

### Why Haar Cascade?

Haar Cascade is suitable for this project because it is:

* Pre-trained
* Lightweight
* Fast enough for real-time detection
* Simple to implement
* Available through OpenCV

### Limitations

Detection performance can be affected by:

* Poor lighting
* Large head rotations
* Extreme facial angles
* Very small faces
* Faces covered by objects
* Heavy occlusion

---

## 🔢 Live Face Counting

For every captured video frame, the application detects the faces present in that frame.

The number of detected faces is then calculated and displayed on the webcam window.

The basic process is:

```text
Current Video Frame
        ↓
Detect Faces
        ↓
Count Detected Faces
        ↓
Display Face Count
```

For example:

```text
Faces Detected: 1
```

means one face is currently detected in the frame.

```text
Faces Detected: 3
```

means three faces are currently detected in the frame.

The displayed value is updated continuously while the webcam is running.

---

## 📸 Output

The application displays the live webcam feed, highlights each detected face with a bounding box, and continuously updates the number of faces detected in the current frame.

### Example Output

![Face Detection Output](output.png)

In this example, the application successfully detects **1 face** and displays the live count:

```text
Faces Detected: 1
```

The face count updates dynamically based on the number of faces detected in the webcam frame.

---

## 🧪 Testing

The application was tested using a system webcam.

| Test                    | Result   |
| ----------------------- | -------- |
| Python execution        | ✅ Passed |
| OpenCV installation     | ✅ Passed |
| Webcam access           | ✅ Passed |
| Real-time video capture | ✅ Passed |
| Face detection          | ✅ Passed |
| Multiple face detection | ✅ Passed |
| Live face counting      | ✅ Passed |
| Bounding box detection  | ✅ Passed |
| `Q` exit control        | ✅ Passed |
| `ESC` exit control      | ✅ Passed |

---

## 🎯 Learning Outcomes

Through this project, I practiced and learned:

* Python programming for computer vision
* OpenCV fundamentals
* Webcam access using OpenCV
* Real-time video processing
* Image preprocessing
* Grayscale conversion
* Haar Cascade classifiers
* Face detection
* Multiple face detection
* Live face counting
* Bounding box visualization
* Video frame handling
* OpenCV window management
* Keyboard event handling

---

## 🔮 Future Improvements

The current face detection and counting system can be extended into more advanced computer vision applications.

Possible improvements include:

* Face recognition
* Face tracking
* Face attendance system
* Age estimation
* Emotion detection
* Facial landmark detection
* Mask detection
* Image-based face detection
* Video file face detection
* Multiple camera support
* Web-based interface
* AI-powered facial analysis

---

## 📈 Future Project Direction

The current project can be developed into a more advanced AI-based system:

```text
Face Detection
      ↓
Live Face Counting
      ↓
Face Tracking
      ↓
Face Recognition
      ↓
Person Identification
      ↓
Attendance / Analytics
      ↓
Advanced Computer Vision System
```

This project provides a foundation for exploring more advanced **Artificial Intelligence and Computer Vision** applications.

---

## 🔐 Privacy Note

This application processes webcam frames locally through OpenCV.

Basic face detection does not require uploading webcam footage to an external server.

Any future implementation involving face recognition or biometric information should consider appropriate privacy requirements and user consent.

---

## 📚 Concepts Covered

```text
Python
   ↓
OpenCV
   ↓
Computer Vision
   ↓
Image Processing
   ↓
Video Processing
   ↓
Haar Cascade
   ↓
Face Detection
   ↓
Live Face Counting
```

---

## 📄 License

This project is created for learning and educational purposes.

````