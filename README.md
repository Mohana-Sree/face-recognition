# Face Recognition

Simple local face recognition tools using DeepFace and OpenCV.

This repository contains scripts to register faces, extract embeddings, and run live face recognition with your webcam.

## Contents

- `register.py` - Interactive registration tool. Use this to capture a face and store its embedding.
- `detect.py` - Lightweight realtime recognizer that uses OpenCV detection + DeepFace embeddings to identify faces against registered embeddings.
- `main.py` - Alternative/main application that can automatically capture multiple samples for unknown faces and create averaged embeddings.
- `face_utils.py` - Utility functions for extracting and storing embeddings, matching, and image handling.
- `yolov8n.pt` - (Optional) YOLO model file included in the project (not required for the DeepFace-based scripts unless you modify them to use YOLO for detection).

## Directory layout

- `known_faces/` - Stores saved images (one per registered identity).
- `embeddings/` - Stores `.npy` files containing averaged embeddings for each known identity.

> Both `known_faces` and `embeddings` are created automatically by the scripts when needed.

## Requirements

- Python 3.8+ (3.9/3.10 recommended)
- A webcam
- Packages (install with pip):
  - `opencv-python`
  - `numpy`
  - `deepface`

You can install the most common dependencies with:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install opencv-python numpy deepface
```

Notes:
- `deepface` will download models the first time they are used (Facenet, etc.). This requires an internet connection and may take time.
- On Windows, if you run into OpenCV window focus issues you may need to tweak window properties (the provided scripts attempt to bring windows forward).

## Usage

1. Register a face (interactive)

```powershell
python register.py
```

- Enter the person name when prompted.
- Press `s` to capture and register a face sample.

2. Run realtime recognition (detect.py)

```powershell
python detect.py
```

- `detect.py` expects that you have registered at least one face. It uses OpenCV Haar-cascades for detection and `DeepFace.represent` (Facenet) for embeddings.
- Press ESC to exit.

3. Run the alternative/main app (main.py)

```powershell
python main.py
```

- `main.py` will attempt to automatically capture multiple samples for unknown faces and create averaged embeddings when enough samples are collected.

## How embeddings & matching work

- The scripts extract a 1D embedding vector using `DeepFace.represent(model_name='Facenet')`.
- Embeddings are saved to `embeddings/<name>.npy` and loaded at runtime.
- Matching uses cosine similarity (or Euclidean distance in `main.py`). You can tune thresholds in the source files (`MATCH_THRESHOLD`, etc.).

## Pushing this project to GitHub (if you want to create a repo)

If this folder is not yet a git repository (no `.git`), you can initialize it and push to GitHub. **Only do this if you understand whether the remote already contains commits**. If your remote repo is empty, these commands will push your code as `main`:

```powershell
cd 'C:\path\to\project'  # adjust as needed
git init
git add -A
git commit -m "Initial import: face-recognition"
git branch -M main
git remote add origin https://github.com/Mohana-Sree/face-recognition.git
git push -u origin main
```

If the remote already has commits, it's safer to clone the remote and copy files into the clone to preserve history:

```powershell
cd ..
git clone https://github.com/Mohana-Sree/face-recognition.git repo-clone
# copy your project files into repo-clone (do not copy an existing .git folder)
robocopy .\face-recognition-main .\repo-clone /E /XD .git
cd repo-clone
git add -A
git commit -m "Import local project files"
git push
```

Authentication:
- For HTTPS push, create a GitHub Personal Access Token (PAT) and use it as the password when prompted, or enable `manager-core` credential helper.
- Alternatively configure SSH keys and use the `git@github.com:...` remote.

## Troubleshooting

- "not a git repository": You are in a folder without a `.git` directory. See the `git init` instructions above.
- Camera not opening: ensure no other process has the camera, and test with a simple OpenCV capture script.
- DeepFace model download failures: check your internet connection and allow the first-time model downloads to complete.

## License

Add your preferred license here (e.g., MIT). If you want, I can add a `LICENSE` file for you.

---

If you want, I can also create a `requirements.txt` containing the packages used, or initialize the git repo and push to your GitHub for you (I can run the commands and report the output). Tell me what you'd like next.