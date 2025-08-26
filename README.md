
# MNIST Digit Classifier with PyTorch (FCNN)

A simple yet effective **Fully Connected Neural Network (FCNN)** built using **PyTorch** to classify handwritten digits (0–9) from the **MNIST dataset**.

---

## 📌 Features
- Load and preprocess MNIST dataset (grayscale, 28×28 images).
- Build and train a custom **FCNN** from scratch using `torch.nn.Module`.
- Monitor **training & validation accuracy** with saved plots.
- Generate **confusion matrix** for detailed evaluation.
- Save trained models and results for reuse.

---

## 🧠 Model Architecture
```

Input (28×28 → 784)
→ Dense(256) + ReLU + Dropout(0.3)
→ Dense(128) + ReLU + Dropout(0.3)
→ Dense(10) → Output Classes (0–9)

````

---

## ⚙️ Requirements
Install dependencies before running:

```bash
pip install torch torchvision scikit-learn matplotlib numpy
````

---

## 🚀 How to Run

1. Clone this repository or download the notebook.

2. Open the Jupyter notebook:

   ```bash
   jupyter notebook PyTorchMain.ipynb
   ```

3. Run all cells to:

   * Train the model
   * Save accuracy/loss plots under `artifacts/`
   * Save trained model under `models/`

---

## 📊 Results

* **Training & Validation Accuracy Curve** → `artifacts/accuracyCurve_PyTorch.png`
* **Confusion Matrix** → `artifacts/confusionMatrix_PyTorch.png`

---

## 🗂️ Project Structure

```
.
├── PyTorchMain.ipynb        # Main notebook
├── models/                  # Saved models
├── artifacts/               # Accuracy plots & confusion matrix
└── README.md                # Project documentation
```

---

## ✅ Example Outputs

* Training reaches **\~97–98% accuracy** on MNIST.
* Confusion matrix shows model strengths and misclassifications.

---

## 📌 Future Improvements

* Add **CNN layers** for better feature extraction.
* Hyperparameter tuning with different learning rates/optimizers.
* Experiment with **batch normalization** and **regularization**.
* Deploy model with **Flask/FastAPI** for real-world use.

---

## 🙌 Acknowledgements

* [PyTorch](https://pytorch.org/)
* [MNIST Dataset](https://docs.pytorch.org/vision/0.22/datasets.html)

