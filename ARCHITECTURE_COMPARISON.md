# Architecture Comparison: Detailed Analysis

## 🏗️ Architecture Overview

This document provides detailed comparison of the 4 CNN architectures used in the FORTUNE project.

---

## 📊 Architecture Comparison Table

| Feature | VGG-11 | AlexNet | ResNet-18 | Inception v3 |
|---------|--------|---------|-----------|--------------|
| **Dataset** | CIFAR-10 | Fashion-MNIST | CIFAR-10 | CIFAR-10 |
| **Input Size** | 32×32×3 | 227×227×1 | 32×32×3 | 32×32×3 |
| **Total Layers** | 11 | 8 | 18 | Variable |
| **Conv Layers** | 8 | 5 | 17 | Variable |
| **FC Layers** | 3 | 3 | 1 | Variable |
| **Quantization Levels** | 3, 4, 5, 8-bit | 3, 4, 5, 8-bit | 3, 4, 5, 8-bit | 4, 5, 8-bit |
| **Layer Naming** | `features[i]`, `classifier[i]` | `conv[i][0]`, `fc[i]` | `conv1`, `layer[i][j].conv[k]`, `fc` | Complex nested |
| **Architecture File** | `models/vgg.py` | Inline in script | `models/resnet.py` | `models/inception.py` |
| **Model Weights** | `qvgg-normal.pth` | `qalex-normal.pth` | `qresnet-normal.pth` | `qinception-normal.pth` |

---

## 🧠 VGG-11 Architecture

### **Structure:**
- **Type**: Sequential CNN
- **Design**: Deep convolutional layers followed by fully connected layers
- **Features**: 
  - 8 convolutional layers in `features` module
  - 3 fully connected layers in `classifier` module
  - Batch normalization after each conv layer

### **Targeted Layers:**
```python
# Convolutional Layers (8)
'features[0]', 'features[4]', 'features[8]', 'features[11]',
'features[15]', 'features[18]', 'features[22]', 'features[25]'

# Fully Connected Layers (3)
'classifier[0]', 'classifier[3]', 'classifier[6]'
```

### **Layer Details:**
- **Features Module**: Convolutional layers with ReLU and BatchNorm
- **Classifier Module**: 3 fully connected layers (4096 → 4096 → 10)
- **Pooling**: Adaptive average pooling (7×7 → 1×1 for CIFAR-10)

### **Dataset:**
- **CIFAR-10**: 32×32×3 color images
- **Classes**: 10 classes (airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck)
- **Normalization**: Mean=(0.4914, 0.4822, 0.4465), Std=(0.2471, 0.2435, 0.2616)

### **Characteristics:**
- ✅ Simple sequential structure
- ✅ Easy to target specific layers
- ✅ Good baseline for comparison
- ✅ Well-established architecture

---

## 🧠 AlexNet Architecture

### **Structure:**
- **Type**: Classic CNN
- **Design**: 5 convolutional layers + 3 fully connected layers
- **Features**:
  - Larger input size (227×227)
  - Grayscale input (Fashion-MNIST)
  - Max pooling after conv layers

### **Targeted Layers:**
```python
# Convolutional Layers (5)
'conv1[0]', 'conv2[0]', 'conv3[0]', 'conv4[0]', 'conv5[0]'

# Fully Connected Layers (3)
'fc1', 'fc2', 'fc3'
```

### **Layer Details:**
- **Conv1**: 96 filters, 11×11 kernel, stride 4
- **Conv2**: 256 filters, 5×5 kernel
- **Conv3-5**: 384, 384, 256 filters, 3×3 kernel
- **FC Layers**: 4096 → 4096 → 10

### **Dataset:**
- **Fashion-MNIST**: 28×28 grayscale images (resized to 227×227)
- **Classes**: 10 classes (T-shirt, Trouser, Pullover, Dress, Coat, Sandal, Shirt, Sneaker, Bag, Ankle boot)
- **Normalization**: Mean=(0.1307,), Std=(0.3081,)

### **Characteristics:**
- ✅ Different dataset (Fashion-MNIST vs CIFAR-10)
- ✅ Grayscale input (1 channel vs 3 channels)
- ✅ Larger input size (227×227 vs 32×32)
- ✅ Architecture defined inline in script

### **Special Considerations:**
- Uses custom `FashionDataset` class
- Input images resized from 28×28 to 227×227
- Grayscale images (single channel)

---

## 🧠 ResNet-18 Architecture

### **Structure:**
- **Type**: Residual Network
- **Design**: Residual blocks with skip connections
- **Features**:
  - 18 layers total
  - Residual connections (skip connections)
  - Batch normalization
  - More complex layer structure

### **Targeted Layers:**
```python
# Initial Conv Layer
'conv1'

# Residual Blocks (16 conv layers)
'layer1[0].conv1', 'layer1[0].conv2', 'layer1[1].conv1', 'layer1[1].conv2',
'layer2[0].conv1', 'layer2[0].conv2', 'layer2[1].conv1', 'layer2[1].conv2',
'layer3[0].conv1', 'layer3[0].conv2', 'layer3[1].conv1', 'layer3[1].conv2',
'layer4[0].conv1', 'layer4[0].conv2', 'layer4[1].conv1', 'layer4[1].conv2'

# Fully Connected Layer (1)
'fc'
```

### **Layer Details:**
- **Conv1**: Initial 7×7 convolution
- **Layer1-4**: 4 residual blocks, each with 2 conv layers
- **FC**: Single fully connected layer (512 → 10)
- **Residual Connections**: Skip connections between blocks

### **Dataset:**
- **CIFAR-10**: 32×32×3 color images
- **Classes**: Same as VGG-11
- **Normalization**: Same as VGG-11

### **Characteristics:**
- ✅ Residual connections (skip connections)
- ✅ More layers (18 vs 11 for VGG)
- ✅ Deeper architecture
- ✅ More complex layer naming (nested structure)
- ✅ Better feature extraction

### **Special Considerations:**
- Nested layer structure requires careful attribute access
- Residual connections may affect fault propagation
- More parameters than VGG-11

---

## 🧠 Inception v3 Architecture

### **Structure:**
- **Type**: Inception Network
- **Design**: Inception modules with multiple parallel paths
- **Features**:
  - Inception modules (parallel convolutions)
  - Multiple filter sizes in parallel
  - Complex nested structure
  - Adapted for CIFAR-10 (smaller input)

### **Targeted Layers:**
- Variable structure depending on implementation
- Complex nested Inception modules
- Multiple parallel convolutional paths

### **Layer Details:**
- **Inception Modules**: Multiple parallel convolutions (1×1, 3×3, 5×5)
- **Auxiliary Classifiers**: Multiple classification heads
- **Adapted for CIFAR-10**: Modified for 32×32 input

### **Dataset:**
- **CIFAR-10**: 32×32×3 color images
- **Classes**: Same as VGG-11 and ResNet-18
- **Normalization**: Same as other CIFAR-10 models

### **Characteristics:**
- ✅ Most complex architecture
- ✅ Inception modules (parallel paths)
- ✅ Multiple filter sizes
- ✅ No 3-bit quantization (only 4, 5, 8-bit)
- ✅ Complex layer structure

### **Special Considerations:**
- Most complex architecture to target layers
- May have additional FI classes (FI3) for special layers
- Inception modules may have different fault tolerance properties

---

## 🔍 Layer Targeting Comparison

### **VGG-11:**
```python
# Simple sequential access
model.features[0]  # First conv layer
model.classifier[0]  # First FC layer
```

### **AlexNet:**
```python
# Sequential conv layers
model.conv1[0]  # First conv layer
model.fc1  # First FC layer
```

### **ResNet-18:**
```python
# Nested residual blocks
model.conv1  # Initial conv
model.layer1[0].conv1  # First conv in first residual block
model.layer1[0].conv2  # Second conv in first residual block
model.fc  # Final FC layer
```

### **Inception v3:**
```python
# Complex nested Inception modules
# Structure varies by implementation
# May require FI3 class for special layers
```

---

## 📈 Expected Performance Differences

### **Baseline Accuracy (Typical):**
- **VGG-11**: ~92-93%
- **AlexNet**: Varies (different dataset)
- **ResNet-18**: ~90-92%
- **Inception v3**: ~90-92%

### **Fault Tolerance:**
- **VGG-11**: Simple structure, easy to analyze
- **AlexNet**: Different dataset, may have different fault patterns
- **ResNet-18**: Residual connections may help fault tolerance
- **Inception v3**: Complex structure, may have varying fault tolerance

### **Quantization Impact:**
- **VGG-11**: Well-studied, predictable behavior
- **AlexNet**: Grayscale may affect quantization differently
- **ResNet-18**: Residual connections may mitigate quantization errors
- **Inception v3**: Complex structure may have different quantization effects

---

## 🎯 Research Implications

### **Architecture Selection:**
1. **VGG-11**: Baseline for comparison (simple structure)
2. **AlexNet**: Different dataset (Fashion-MNIST) for diversity
3. **ResNet-18**: Residual connections test fault propagation
4. **Inception v3**: Complex structure tests robustness

### **Fault Injection Strategy:**
- **VGG-11**: Straightforward layer targeting
- **AlexNet**: Similar to VGG but different dataset
- **ResNet-18**: Nested structure requires careful targeting
- **Inception v3**: Most complex, may need special handling

### **DMR Protection:**
- All architectures use same DMR strategy
- Layer structure doesn't affect DMR implementation
- Fault tolerance may vary due to architecture differences

---

## 📊 Summary Table: Key Differences

| Aspect | VGG-11 | AlexNet | ResNet-18 | Inception v3 |
|--------|--------|---------|-----------|--------------|
| **Complexity** | Low | Low | Medium | High |
| **Layer Structure** | Sequential | Sequential | Residual | Inception |
| **Dataset** | CIFAR-10 | Fashion-MNIST | CIFAR-10 | CIFAR-10 |
| **Input Channels** | 3 | 1 | 3 | 3 |
| **Input Size** | 32×32 | 227×227 | 32×32 | 32×32 |
| **Total Layers** | 11 | 8 | 18 | Variable |
| **Quantization** | All levels | All levels | All levels | 4,5,8-bit |
| **Fault Tolerance** | Baseline | Dataset-specific | Residual helps? | Complex |

---

## 🔗 Related Documentation

- **PROJECT_GUIDE.md**: Comprehensive project documentation
- **QUICK_REFERENCE.md**: Quick reference guide
- **README.md**: Project overview and setup

---

## 🎓 Key Takeaways

1. **VGG-11**: Simple baseline, easy to understand and analyze
2. **AlexNet**: Different dataset provides diversity in evaluation
3. **ResNet-18**: Residual connections test fault propagation in deeper networks
4. **Inception v3**: Complex structure tests robustness of FORTUNE technique

All architectures use the same DMR protection strategy, but architecture-specific differences may affect fault tolerance and accuracy under quantization.



