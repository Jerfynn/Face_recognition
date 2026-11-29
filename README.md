# Face recognition with voice greeting

Webcam face recognition on a Raspberry Pi or a laptop. It finds faces with a
Haar cascade, identifies them with OpenCV's LBPH recognizer, and greets each
person by name through text-to-speech.

Three scripts, run in order:

| Script | What it does |
|---|---|
| `capture_faces.py` | Saves 70 cropped grayscale face images of one person to `dataset/<name>/` |
| `train_faces.py` | Trains the LBPH model on everything in `dataset/` and writes `trainer.yml` and `labels.npy` |
| `recognize_and_talk.py` | Runs the camera, labels faces on screen and says "Welcome <name>" once per new person |

## Setup

```
pip install opencv-contrib-python numpy pyttsx3
```

`opencv-contrib-python` is needed, not plain `opencv-python`, because
`cv2.face` lives in the contrib modules. On a Pi, `pyttsx3` also needs
`espeak` (`sudo apt install espeak`).

## Usage

```
python capture_faces.py jerfin
python capture_faces.py subin
python train_faces.py
python recognize_and_talk.py
```

Press `q` to close any of the camera windows.

## Notes

- A match is accepted when the LBPH distance is below 70. Lower is stricter.
  Around 50 cuts down false matches in good lighting; raise it if known
  people keep showing up as "Unknown".
- Capture each person in the same lighting you will run recognition in.
  LBPH copes badly with big lighting changes.
- `dataset/`, `trainer.yml` and `labels.npy` are git-ignored because they
  contain people's faces. Train your own.
