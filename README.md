# Hand Gesture Dino Game Controller

Play the Chrome Dino game with your hand. A webcam frame goes through MediaPipe Hands, a small classifier decides
between two gestures, and a "jump" gesture presses the space bar.

| Gesture | Class | Game action |
|---------|-------|-------------|
| Closed fist | `0` | walk (nothing happens) |
| Index finger raised | `1` | jump (space bar) |

## How it works

```
Webcam frame -> MediaPipe Hands (21 landmarks) -> 42 features -> classifier -> JUMP / WALK -> space key
```

1. **Features.** MediaPipe returns 21 hand landmarks. Their x/y coordinates, relative to the top-left corner of the
   landmarks, give 42 features. The same `extract_features` function is used for training and for the live controller.
2. **Classifier.** Three models are trained and compared: an SVC, an XGBoost classifier and a small PyTorch MLP.
3. **Game control.** The space key is pressed once when the prediction switches from walk to jump (rising edge),
   so holding the gesture does not spam the key.

## Results

Models are evaluated on a stratified 80 / 20 split of the dataset (189 images with a detected hand, 38 test images).

| Model                      | CV accuracy | Test accuracy |
|----------------------------|-------------|---------------|
| SVC (RBF, C = 7.9, gamma = 0.60) | 1.00  | 100 %         |
| XGBoost                    | 0.993       | 100 %         |
| PyTorch MLP (`42-128-64-2`)| -           | 100 %         |

The MLP's best trial (lr = 0.065, momentum = 0.88) was selected on the same 38 validation images, so its score is slightly optimistic. 9 of the 25 random-search trials reached 100 %.

The images are consecutive webcam frames from one session, so training and test images look almost the same.
The perfect scores show that the two gestures are easy to separate, not how the model behaves with another person,
background or camera.

## Repository structure

```
hand-gesture-dino-game/
├── data/
│   ├── 0/                      # closed fist (walk), 100 images
│   └── 1/                      # index finger raised (jump), 100 images
├── models/
│   ├── svc_model.pkl           # SVC
│   ├── xgb_model.pkl           # XGBoost
│   └── hand_model_full.pth     # PyTorch MLP
├── notebooks/
│   ├── collect_images.ipynb    # capture training images with the webcam
│   ├── program.ipynb           # SVC + XGBoost: training, evaluation and the live game controller
│   └── dl_program.ipynb        # PyTorch MLP: training, evaluation and the live game controller
├── requirements.txt
└── README.md
```

## Getting started

```bash
git clone https://github.com/samermagdy12/hand-gesture-dino-game.git
cd hand-gesture-dino-game
python -m venv .venv && source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

1. **(Optional) Collect your own images:** run `notebooks/collect_images.ipynb`. Press `s` to start capturing each class.
2. **(Optional) Retrain:** run `notebooks/program.ipynb` (SVC + XGBoost) or `notebooks/dl_program.ipynb` (PyTorch).
   The models are saved to `models/`.
3. **Play:** open the Dino game in Chrome (`chrome://dino`), click on the page so it has keyboard focus, then run the
   last cell of `program.ipynb` (or `dl_program.ipynb`). Show your hand to the webcam and press `q` in the video window to quit.

The `keyboard` package works out of the box on Windows; on Linux it needs root.

## Notes and limitations

- **Mirroring matters.** The training images are mirrored before landmark extraction, so the live loop mirrors each frame
  in the same way. In a quick check on the dataset images, XGBoost accuracy dropped from 100 % to about 91 % when the input
  was not mirrored (the SVC was not affected).
- The features are not scaled by hand size, so the distance to the camera changes them. Keep roughly the same distance as
  when the images were collected.
- `svc_model.pkl` was saved with scikit-learn 1.6.1 and `xgb_model.pkl` with an older XGBoost. If you use other versions,
  re-run `program.ipynb` to regenerate the models.
- `torch.load(..., weights_only=False)` loads a full pickle, so only load model files you trust.

## Tech stack

| Component        | Technology                     | Purpose                                      |
|------------------|--------------------------------|----------------------------------------------|
| Computer vision  | MediaPipe, OpenCV              | Hand landmark detection and webcam capture   |
| Machine learning | scikit-learn (SVC), XGBoost    | Gesture classification                       |
| Deep learning    | PyTorch                        | MLP gesture classifier                       |
| Game control     | keyboard                       | Sends the space key                          |
