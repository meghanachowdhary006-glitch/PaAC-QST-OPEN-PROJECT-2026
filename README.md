# Data Directory

This directory is intended for storing static datasets (e.g., `.npy`, `.npz`, `.csv`).

## Why is this folder empty?
For this project, we primarily use **synthetic data** generated on-the-fly during training and evaluation.

-   **Assignment 2**: The `src/data.py` script (`QuantumDataset` class) generates random density matrices and simulates measurements (Pauli shadows) dynamically.
-   **Assignment 3**: The notebook generates random random pure states for scalability testing using `scipy.stats.unitary_group`.

Therefore, no large static dataset files are required to be stored here. This ensures the repository remains lightweight and the experiments are fully reproducible from code.
