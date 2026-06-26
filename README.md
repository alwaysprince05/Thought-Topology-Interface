# Thought Topology Interface

A futuristic, gesture-controlled spatial mindspace that turns your hand movements into an interactive, real-time thought graph via your webcam. Now available both as a native Desktop App and a beautiful, high-fidelity Web Application!

---

## 🧠 What is this project about?

**Thought Topology Interface** lets you project your thoughts into an interactive graph using only hand gestures and a webcam. By tracking your hand movements with MediaPipe, you can:

- ☝️ **Hover & Navigate:** Point with your index finger to target and hover over elements.
- ⚡ **Spawn & Drag (Pinch):** Pinch your index and thumb together in the air to create new thought nodes or drag existing ones.
- 🌀 **Connect (Double-Finger):** Extend your index and middle fingers together over nodes to draw connection pathways.
- 💥 **Vaporize (Fist):** Clench your hand into a fist over a node to delete it instantly.
- 🎨 **Transition Topologies:** Shift between **Quantum Free** (force-directed), **Orbital Loop** (circular), and **Matrix Grid** layouts.

No mouse. No keyboard. Just your hands and your mind.

---

## 👨‍💻 Author

**Prince Maurya**
- GitHub: [@alwaysprince05](https://github.com/alwaysprince05)

---

## 🌐 Web Application (Recommended)

Run the high-fidelity web mindspace instantly in your browser:

1. Double-click the **[index.html](index.html)** file in the project folder.
2. Grant camera permissions.
3. If no camera is connected, the app automatically enables **Mouse Interaction Mode** (Shift+Click to connect, Click & Drag to move).

---

## 🚀 Desktop Application Setup

### Prerequisites
- Python 3.8 to 3.12 (For legacy MediaPipe Python support)
- A working webcam

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/alwaysprince05/Thought-Topology-Interface.git
   cd Thought-Topology-Interface
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the app**
   ```bash
   python main.py
   ```

---

## 🗂️ Project Structure

```
Thought-Topology-Interface/
├── index.html               # 🌐 Premium Web Application
├── main.py                  # 🖥️ Desktop Application Entry point
├── gesture_controller.py    # Desktop Gesture recognition logic
├── graph_engine.py          # Desktop Node/edge graph engine
├── renderer.py              # Desktop Canvas rendering
├── hand_tracking.py         # Desktop MediaPipe hand tracking
├── config.py                # Desktop Configuration & settings
├── hand_landmarker.task     # MediaPipe hand landmark model
├── download_model.py        # Model downloader
├── requirements.txt         # Python dependencies
├── LICENSE                  # MIT License
└── README.md
```

---

## 📚 Relevant Links

- [Graph Theory – Wikipedia](https://en.wikipedia.org/wiki/Graph_(discrete_mathematics))
- [Gesture Recognition – Wikipedia](https://en.wikipedia.org/wiki/Gesture_recognition)
- [Human–Computer Interaction – Wikipedia](https://en.wikipedia.org/wiki/Human%E2%80%93computer_interaction)
- [MediaPipe Hands API](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker)

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
