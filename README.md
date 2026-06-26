# Thought Topology Interface

A gesture-controlled, real-time mind-mapping tool that turns your hand movements into an interactive thought graph — all through your webcam.

---

## 🧠 What is this project about?

**Thought Topology Interface** lets you turn your thoughts into interactive graphs using only your hand gestures and a webcam. By tracking your hand movements with MediaPipe, you can:

- ✋ **Create nodes** by pinching in the air
- 🔗 **Connect nodes** with a linking gesture
- ✋ **Drag & move** nodes freely on the canvas
- 🗑️ **Delete nodes** with a gesture
- 🎨 **Visualize** your ideas as a live, interactive graph

No mouse. No keyboard. Just your hands and your thoughts.

---

## 👨‍💻 Author

**Prince Maurya**
- GitHub: [@alwaysprince05](https://github.com/alwaysprince05)

---

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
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

   Or use the setup helper:
   ```bash
   python "Setup and run.py"
   ```

---

## 🗂️ Project Structure

```
Thought-Topology-Interface/
├── main.py                  # Entry point
├── gesture_controller.py    # Gesture recognition logic
├── graph_engine.py          # Node/edge graph engine
├── renderer.py              # Canvas rendering
├── hand_tracking.py         # MediaPipe hand tracking
├── config.py                # Configuration & settings
├── hand_landmarker.task     # MediaPipe hand landmark model
├── download_model.py        # Model downloader
├── requirements.txt         # Python dependencies
└── README.md
```

---

## 📚 Relevant Links

- [Graph Theory – Wikipedia](https://en.wikipedia.org/wiki/Graph_(discrete_mathematics))
- [Gesture Recognition – Wikipedia](https://en.wikipedia.org/wiki/Gesture_recognition)
- [Human–Computer Interaction – Wikipedia](https://en.wikipedia.org/wiki/Human%E2%80%93computer_interaction)
- [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker)

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
