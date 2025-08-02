# Model

## Overview

The model used in this project is a fully connected neural network named `CancerNet`, implemented using PyTorch. It performs binary classification of breast cancer as malignant (1) or benign (0), based on 30 numerical features from the input data.

Unlike image-based models, this architecture directly operates on structured clinical data. It is trained using supervised learning with labeled examples.

## Architecture

CancerNet consists of three linear layers with ReLU activation functions:

- Input Layer: 30 input features → 64 neurons
- Hidden Layer: 64 → 32 neurons
- Output Layer: 32 → 2 neurons (for binary classification)

```python
class CancerNet(nn.Module):
    def __init__(self):
        super(CancerNet, self).__init__()
        self.fc1 = nn.Linear(30, 64)
        self.fc2 = nn.Linear(64, 32)
        self.fc3 = nn.Linear(32, 2)
        self.relu = nn.ReLU()

    def forward(self, x):
        x = self.relu(self.fc1(x))
        x = self.relu(self.fc2(x))
        x = self.fc3(x)
        return x
```
## Training Details

- **Loss Function**: CrossEntropyLoss
- **Optimizer**: Adam
- **Learning Rate**: 0.001
- **Epochs**: 100
- **Device**: Automatically uses CUDA if available

## Training Loop

```python
for epoch in range(epochs):
    model.train()
    optimizer.zero_grad()
    outputs = model(X_train_tensor)
    loss = criterion(outputs, y_train_tensor)
    loss.backward()
    optimizer.step()

    if (epoch + 1) % 10 == 0:
        print(f"Epoch {epoch + 1}/{epochs}, Loss: {loss.item():.4f}")
```

## Evaluation

After training, the model is evaluated using test set accuracy:
```python
model.eval()
with torch.no_grad():
    predictions = torch.argmax(model(X_test_tensor), dim=1)
    accuracy = (predictions == y_test_tensor).float().mean()
    print(f"Test Accuracy: {accuracy.item() * 100:.2f}%")
```
Typical accuracy is above 95%.

## Saving the Model
The model is saved in `.pth` format to be reused later in the GUI:
```python
torch.save(model.state_dict(), os.path.join("model", "model.pth"))
```
This file is then loaded in the GUI for inference from `.txt` input files.

Next: [GUI Application →](./GUI-Application)