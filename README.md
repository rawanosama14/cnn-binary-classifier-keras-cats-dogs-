# CNN Binary Classification Model (Keras & TensorFlow)

This repository contains a Convolutional Neural Network (CNN) architecture designed for binary image classification tasks, built using **TensorFlow** and **Keras**[cite: 18].

## 🧠 Model Architecture

The model is a sequential neural network structured with the following layers[cite: 18]:
1. **Input Layer**: Accepts image tensors of shape `(50, 50, 1)` (Grayscale images).
2. **Convolutional Block 1**: 
   - `Conv2D`: 32 filters, `(3, 3)` kernel, ReLU activation.
   - `MaxPooling2D`: Pool size `(2, 2)`.
3. **Convolutional Block 2**: 
   - `Conv2D`: 64 filters, `(3, 3)` kernel, ReLU activation.
   - `MaxPooling2D`: Pool size `(2, 2)`.
4. **Convolutional Block 3**: 
   - `Conv2D`: 128 filters, `(3, 3)` kernel, ReLU activation.
   - `MaxPooling2D`: Pool size `(2, 2)`.
5. **Classification Head**:
   - `Flatten` layer.
   - `Dense`: 128 units with ReLU activation.
   - `Dropout`: 50% dropout rate for regularization.
   - `Dense` (Output): 2 units with **Softmax** activation for binary classification.

---

## ⚙️ Training Configuration

- **Loss Function**: `sparse_categorical_crossentropy`[cite: 18]
- **Optimizer**: `Adam` (Learning Rate: `0.001`)[cite: 18]
- **Metrics**: `accuracy`[cite: 18]
- **Framework Version**: TensorFlow / Keras 3.6.0[cite: 18]

---

## 🚀 Getting Started

### Prerequisites
Make sure you have Python and TensorFlow installed:
```bash
pip install tensorflow
Usage
You can load and use the model structure in your Python script as follows:

Python
import tensorflow as tf

# Example to load or define the model structure
model = tf.keras.models.Sequential([
    tf.keras.layers.InputLayer(input_shape=(50, 50, 1)),
    tf.keras.layers.Conv2D(32, (3, 3), activation='relu'),
    tf.keras.layers.MaxPooling2D((2, 2)),
    tf.keras.layers.Conv2D(64, (3, 3), activation='relu'),
    tf.keras.layers.MaxPooling2D((2, 2)),
    tf.keras.layers.Conv2D(128, (3, 3), activation='relu'),
    tf.keras.layers.MaxPooling2D((2, 2)),
    tf.keras.layers.Flatten(),
    tf.keras.layers.Dense(128, activation='relu'),
    tf.keras.layers.Dropout(0.5),
    tf.keras.layers.Dense(2, activation='softmax')
])

model.compile(
    optimizer=tf.keras.optimizers.Adam(learning_rate=0.001),
    loss='sparse_categorical_crossentropy',
    metrics=['accuracy']
)

model.summary()
📄 License
This project is open-source and available under the MIT License.
