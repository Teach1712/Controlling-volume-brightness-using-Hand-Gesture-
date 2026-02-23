Hand Gesture Volume & Brightness Controller
This project allows you to control system Volume using your Right Hand and Screen Brightness using your Left Hand. It uses MediaPipe hand tracking, OpenCV, Pycaw, and Screen Brightness Control.
Features
Real-time hand tracking
Thumb & index finger distance detection
Right Hand → Volume Control
Left Hand → Brightness Control
Live FPS display
Visual volume & brightness bars
Smooth interpolation to avoid sudden jumps
Technologies Used
Python
OpenCV
MediaPipe
NumPy
Pycaw (Windows volume control)
Screen Brightness Control
Installation
1. Install Python (3.8 or higher).
2. Install required libraries using the following command:
pip install opencv-python mediapipe numpy pycaw comtypes screen-brightness-control
How to Run
1.Save the Python file (e.g., final.py).
2.Open terminal in that folder.
3.Run: python final.py
4.Press Q to exit the program.
How It Works
Right Hand → Volume Control
Distance between thumb tip and index tip controls system volume. Smaller distance means lower volume, larger distance means higher volume.
Left Hand → Brightness Control
Distance between thumb tip and index tip controls screen brightness. Smaller distance means lower brightness, larger distance means higher brightness.
Gesture Logic
Distance Calculation Formula:
distance = hypot(x2 - x1, y2 - y1)
Mapping Distance using interpolation:
np.interp() is used to convert finger distance into volume and brightness ranges.
Project Structure
Hand-Gesture-Control/
│
├── final.py
├── README.docx
Future Improvements
Add mute gesture
Add gesture to lock screen
Add GUI interface
Add gesture sensitivity control
Cross-platform support