🧠 Overview

This experiment demonstrates how a hybrid quantum–classical system can perform binary classification using a Variational Quantum Classifier (VQC) built with PennyLane. The circuit uses only two qubits, yet it captures nonlinear decision boundaries through quantum interference, showing the potential of quantum-enhanced learning even with limited qubit counts.

✏️ Objective

To build and train a two-qubit variational quantum model for classifying nonlinear data (the “two moons” dataset). The goal is to observe how quantum feature encoding and parameterized rotation layers can approximate complex boundaries that are challenging for simple classical models.

📗 Results

The trained model achieved a test accuracy between 85% and 95%, depending on initialization and training parameters. The results confirm that hybrid quantum–classical pipelines can effectively learn expressive decision surfaces while remaining computationally feasible on classical simulators.

📓 Notes


Increasing the number of layers improves expressivity but raises optimization cost.


Learning rate and batch size tuning significantly impact stability.


The circuit can be extended to 3–4 qubits for richer feature mappings.


PennyLane allows seamless integration with TensorFlow or PyTorch for hybrid gradient optimization.

