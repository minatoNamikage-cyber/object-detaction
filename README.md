# Real-Time HSV Color Detection and Contour Visualization

This project uses **OpenCV** to capture live video from a webcam and perform:

* HSV color range detection
* Interactive trackbars for selecting color ranges
* Binary thresholding
* Mask generation
* Contour detection
* Real-time contour visualization

## 📌 Features

* 🎥 Real-time webcam capture
* 🎚️ Interactive HSV range adjustment using trackbars
* 🎨 Color segmentation using `cv2.inRange()`
* ⚫ Binary threshold generation
* 🔍 Contour detection
* ✏️ Contour drawing on the original video frame
* 🖼️ Multiple OpenCV windows for visualization

## 🛠️ Technologies Used

* Python
* OpenCV
* NumPy

## 📦 Installation

Install the required libraries:

```bash
pip install opencv-python numpy
```

## 🚀 How It Works

### 1. Create a Control Window

A window named `siddharth` is created to hold multiple trackbars.

```python
cv2.namedWindow("siddharth")
```

These trackbars allow you to dynamically change:

* Threshold value
* Lower HSV values
* Upper HSV values

### 2. HSV Trackbars

The following values are controlled using trackbars:

| Trackbar | Purpose                        |
| -------- | ------------------------------ |
| `th`     | Binary threshold value         |
| `lb`     | Lower Blue / Hue value         |
| `lg`     | Lower Green / Saturation value |
| `lr`     | Lower Red / Value              |
| `hb`     | Upper Blue / Hue value         |
| `hg`     | Upper Green / Saturation value |
| `hr`     | Upper Red / Value              |

> Note: Although the variables are named `lb`, `lg`, `lr`, etc., after conversion to HSV they represent the three HSV channels: **Hue, Saturation, and Value**.

## 🎥 Webcam Capture

The webcam is accessed using:

```python
cap = cv2.VideoCapture(0)
```

Each frame is:

1. Captured from the webcam
2. Flipped horizontally
3. Resized to `400 × 400`
4. Converted from BGR to HSV

```python
frame = cv2.flip(frame, 1)
frame = cv2.resize(frame, (400, 400))
hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)
```

## 🎨 Color Detection

The lower and upper ranges are created from the trackbar values:

```python
lower = np.array([LB, LG, LR])
upper = np.array([HB, HG, HR])
```

A mask is generated using:

```python
m = cv2.inRange(hsv, lower, upper)
```

Only the pixels inside the selected HSV range are detected.

## 🖼️ Result Generation

The detected color region is extracted using:

```python
res = cv2.bitwise_and(frame, frame, mask=m)
```

## ⚫ Thresholding

The mask is converted into a binary image:

```python
_, thi = cv2.threshold(
    m,
    thr,
    255,
    cv2.THRESH_BINARY
)
```

## 🔍 Contour Detection

Contours are detected from the thresholded image:

```python
contours_info = cv2.findContours(
    thi.copy(),
    cv2.RETR_TREE,
    cv2.CHAIN_APPROX_SIMPLE
)

cnt = contours_info[0] if len(contours_info) == 2 else contours_info[1]
```

The conditional handling makes the code compatible with different OpenCV versions.

## ✏️ Drawing Contours

Detected contours are drawn on the original frame:

```python
cv2.drawContours(
    frame,
    cnt,
    -1,
    (255, 0, 0),
    2
)
```

## 🪟 Output Windows

The program displays multiple windows:

| Window | Description                  |
| ------ | ---------------------------- |
| `thr`  | Binary threshold image       |
| `res`  | Detected color region        |
| `mask` | HSV color mask               |
| `sid`  | Original frame with contours |

## ⌨️ Controls

Press:

```text
q
```

to stop the program and close all windows.

## ▶️ Running the Project

Save the code in a Python file, for example:

```text
color_detection.py
```

Then run:

```bash
python color_detection.py
```

Alternatively, run the notebook cells sequentially if you are using Jupyter Notebook.

## ⚠️ Common Error

You may encounter this error:

```text
NULL window: 'siddharth' in function 'cvGetTrackbarPos'
```

This means OpenCV cannot find the window associated with the trackbars.

Make sure this code executes successfully before calling `cv2.getTrackbarPos()`:

```python
cv2.namedWindow("siddharth")

cv2.createTrackbar("th", "siddharth", 0, 255, nothing)
cv2.createTrackbar("lb", "siddharth", 0, 255, nothing)
cv2.createTrackbar("lg", "siddharth", 0, 255, nothing)
cv2.createTrackbar("lr", "siddharth", 0, 255, nothing)
cv2.createTrackbar("hb", "siddharth", 255, 255, nothing)
cv2.createTrackbar("hg", "siddharth", 255, 255, nothing)
cv2.createTrackbar("hr", "siddharth", 255, 255, nothing)
```

If you are running this inside **Jupyter Notebook**, OpenCV GUI windows and trackbars may not work reliably depending on your environment. Running the project as a normal Python script from the terminal is generally recommended.

## 📁 Project Structure

```text
HSV-Color-Detection/
│
├── color_detection.py
├── README.md
└── requirements.txt
```

## requirements.txt

```text
opencv-python
numpy
```

## 🎯 Future Improvements

* Detect only the largest contour
* Display contour area
* Add bounding boxes around detected objects
* Add object center coordinates
* Perform shape detection
* Add color presets
* Save selected HSV values
* Integrate object tracking

## 👨‍💻 Author

**Siddharth Kumar**

A Computer Vision project built using **Python, OpenCV, and NumPy**.

