# Deep Learning Labs

My lab work for the Deep Learning course of the AI Engineering program at Ferhat Abbas University Sétif 1
(Prof. Abdelouahab Moussaoui, 2025–2026). Each notebook builds, trains and evaluates models, then compares the results.

## Contents

### Warm-up
| Notebook | What it covers |
|---|---|
| `boston_housing_regression.ipynb` | Boston housing prices: data loading, exploration and regression |
| `fashion_mnist_ann_vs_cnn.ipynb` | Fashion-MNIST: a dense network against a CNN, accuracy and training time |

### Lab 2: deep neural networks ([lab2/README.md](lab2/README.md))
| Notebook | What it covers |
|---|---|
| `lab2/tensorflow_setup_check.ipynb` | TensorFlow and Keras installation check |
| `lab2/boston_housing_ml_vs_mlp.ipynb` | Linear, Ridge, Lasso and random forest regression against a Keras MLP |
| `lab2/learning to use keras/BinaryClassificationWithKeras.ipynb` | Bank customer churn, binary classification with Keras |
| `lab2/learning to use keras/K-Fold Cross-Validation with Keras.ipynb` | K-fold cross-validation of a Keras model |
| `lab2/learning to use keras/Grid Search for Hyperparameter Optimization.ipynb` | Hyperparameter grid search |
| `lab2/part 2/part2_exo2.ipynb` | Wine dataset, multi-class classification |
| `lab2/part 2/part2_exo3.ipynb` | Breast cancer dataset, binary classification |
| `lab2/part 2/part2_exo5.ipynb` | MNIST, comparing optimizers |
| `lab2/mini-prj-1.ipynb` | **Mini-project:** Telco customer churn, from EDA and preprocessing to a neural network |

### Lab 3: convolutional networks
| Notebook | What it covers |
|---|---|
| `lab3/ex01_ex02_ex03_ex04.ipynb` | MNIST, Fashion-MNIST and CIFAR-10: data preparation and first CNNs |
| `lab3/ex11_ex12_ex13.ipynb` | CIFAR-10 cats against dogs, and full CIFAR-10 classification |
| `lab3/miniProject01.ipynb` | **Mini-project:** Food-101 image classification with PyTorch, heavy data augmentation and a pretrained ResNet-50 |
| `lab3/miniProject02.ipynb` | **Mini-project:** HAM10000 skin lesion classification on a highly imbalanced dataset, with a stratified split |

## Stack

Python, TensorFlow and Keras, PyTorch and torchvision, scikit-learn, pandas, NumPy, Matplotlib, Jupyter.

## Running

```bash
pip install tensorflow torch torchvision scikit-learn pandas numpy matplotlib jupyter
jupyter notebook
```

Most datasets download automatically. `Churn_Modelling.csv` is in `lab2/learning to use keras/`. The Telco churn CSV
(Kaggle, `WA_Fn-UseC_-Telco-Customer-Churn.csv`) and HAM10000 must be downloaded separately and placed next to their notebook.

## License

MIT, see [LICENSE](LICENSE).
