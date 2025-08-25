# XOR Neural Network — Manual, NumPy, and PyTorch
This repository documents the step-by-step journey of implementing a neural network to solve the classic XOR problem.  
The same architecture is built three times:
1. **Manual math (pen & paper)** — forward pass, loss, and backpropagation derived by hand(1 training loop).
2. **NumPy implementation** — matrix operations coded from scratch (no deep learning frameworks).
3. **PyTorch implementation** — leveraging `nn.Module`, autograd, and optimizers.

---

## Architecture
- **Hidden1**: Linear(2 → 1) + Sigmoid  
- **Hidden2**: Linear(2 → 1) + ReLU  
- **Concatenation**: outputs of Hidden1 and Hidden2  
- **Output**: Linear(2 → 1) + Sigmoid  

Diagram:

<img width="266" height="341" alt="initialization" src="https://github.com/user-attachments/assets/c232b09a-dc17-42a8-b95e-51915741faad" />

XOR:

<img width="281" height="222" alt="XOR" src="https://github.com/user-attachments/assets/f8c7db0f-81ba-4777-adb5-d746a2575331" />

## Training
- **Loss Function**: Mean Squared Error (MSE)  
- **Optimizer**: Stochastic Gradient Descent (SGD)  
- **Frameworks**: NumPy & PyTorch versions

## Outputs:
1. By Hand (1 training loop):
   
   <img width="204" height="88" alt="Updating" src="https://github.com/user-attachments/assets/869f6a70-dc8a-48fc-b27b-54a4c1bcc96e" />
2. Numpy:
   
   <img width="474" height="172" alt="image" src="https://github.com/user-attachments/assets/43265ced-1712-45cc-ae66-6a1e3a96c5f0" />
3. Pytorch:

   <img width="735" height="341" alt="image" src="https://github.com/user-attachments/assets/4cd69071-86e2-4f18-b0f8-ff23a57ad54f" />

