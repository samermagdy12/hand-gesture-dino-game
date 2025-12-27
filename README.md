# Hand Gesture Dino Game Controller

## 🎯 Project Goal
This project aims to create an interactive, hands-free controller for the Chrome Dino Game using real-time hand gesture recognition. It demonstrates the application of computer vision and deep learning techniques to create a fun and practical human-computer interaction system.

## ✨ Features
*   **Real-time Hand Tracking:** Utilizes MediaPipe for robust and efficient hand landmark detection.
*   **Gesture Classification:** Employs a trained PyTorch neural network and traditional Machine Learning models (SVC, XGBoost) to classify hand gestures (e.g., "Jump" and "Walk").
*   **Game Control:** Automatically translates recognized gestures into game commands to control the Chrome Dino Game.

## 🛠️ Tech Stack
| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **Computer Vision** | MediaPipe | Real-time hand tracking and landmark extraction. |
| **Deep Learning** | PyTorch | Training and inference for the primary gesture classification model. |
| **Machine Learning** | Scikit-learn (SVC, XGBoost) | Alternative classification models for comparison. |
| **Language** | Python | Core programming language. |

## 🚀 Setup and Run Instructions

### Prerequisites
*   Python 3.x
*   A webcam for real-time gesture input.

### Installation
1.  **Clone the repository:**
    ```bash
    git clone https://github.com/samermagdy12/hand-gesture-dino-game.git
    cd hand-gesture-dino-game
    ```
2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

### Example Usage
1.  **Data Collection:** Run the `notebooks/data_collection.ipynb` notebook to capture images for new gestures or to expand the existing dataset.
2.  **Model Training:** Run `notebooks/model_training.ipynb` to train the PyTorch model or the traditional ML models using the collected data.
3.  **Game Control:** Execute the main script (or the relevant notebook) to start the webcam feed and begin controlling the Dino Game with your hand gestures.

## 📁 Project Structure
The project is organized into logical directories for data, models, and development notebooks:
```
hand-gesture-dino-game/
├── data/               # Contains raw images for gesture classification training
│   ├── 0/              # Images for Gesture 0 (e.g., "Walk")
│   └── 1/              # Images for Gesture 1 (e.g., "Jump")
├── models/             # Stores trained model weights and pickles
│   ├── hand_model_full.pth # PyTorch Deep Learning model weights
│   ├── svc_model.pkl       # Trained Support Vector Classifier model
│   └── xgb_model.pkl       # Trained XGBoost model
├── notebooks/          # Jupyter notebooks for development and experimentation
│   ├── data_collection.ipynb
│   ├── model_training.ipynb
│   └── dino_game_controller.ipynb
├── requirements.txt    # List of required Python packages
└── README.md           # Project documentation (this file)
```
