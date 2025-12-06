# FORTUNE Project: Comprehensive Guide

## 📋 Table of Contents
1. [Project Overview](#project-overview)
2. [Project Structure](#project-structure)
3. [CNN Architectures](#cnn-architectures)
4. [Quantization Levels](#quantization-levels)
5. [File Naming Conventions](#file-naming-conventions)
6. [DMR Protection Strategy](#dmr-protection-strategy)
7. [Workflow Overview](#workflow-overview)
8. [Key Differences Between Architectures](#key-differences-between-architectures)
9. [Experimental Setup](#experimental-setup)

---

## 🎯 Project Overview

**FORTUNE: A Negative Memory Overhead Hardware-Agnostic Fault Tolerance Technique in DNNs**

This project evaluates fault tolerance in quantized Deep Neural Networks (DNNs) using the FORTUNE technique, which leverages quantization to create redundancy without additional memory overhead.

### Research Goal
- Test fault tolerance across multiple CNN architectures
- Evaluate different quantization levels (3-bit, 4-bit, 5-bit, 8-bit)
- Measure accuracy degradation under bit-flip faults
- Compare protected (DMR) vs unprotected models

---

## 📁 Project Structure

```
DNN-Quantization/
├── AlexNet/          # AlexNet architecture experiments
│   ├── 3-bit/       # 3-bit quantization
│   ├── 4-bit/       # 4-bit quantization
│   ├── 5-bit/       # 5-bit quantization
│   └── 8-bit/       # 8-bit quantization (baseline)
├── VGG-11/          # VGG-11 architecture experiments
│   ├── 3-bit/
│   ├── 4-bit/
│   ├── 5-bit/
│   └── 8-bit/
├── ResNet-18/       # ResNet-18 architecture experiments
│   ├── 3-bit/
│   ├── 4-bit/
│   ├── 5-bit/
│   └── 8-bit/
├── Inception/       # Inception v3 architecture experiments
│   ├── 4-bit/       # Note: No 3-bit for Inception
│   ├── 5-bit/
│   └── 8-bit/
└── requirements.txt
```

### Directory Structure Per Architecture/Bit-Width

Each `Architecture/Bit-width/` directory contains:

```
Architecture/Bit-width/
├── q0-XXber00001.py      # Main test script (XX = 7, 15, 31, or "normal")
├── fiXX.py / fiXX2.py    # Fault Injection classes (conv/FC layers)
├── dmrXX.py / dmrXX2.py  # DMR protection classes (conv/FC layers)
├── qarchitecture-XX.pth  # Quantized model weights
├── models/               # Model architecture definitions
│   ├── architecture.py
│   └── state_dicts/
│       └── pretrained.pt
├── datasets/             # CIFAR-10 dataset (some architectures)
├── output_*.csv          # Accuracy results
└── output_*              # Detailed prediction results
```

---

## 🧠 CNN Architectures

### 1. **VGG-11** (Visual Geometry Group)
- **Dataset**: CIFAR-10
- **Input Size**: 32×32×3
- **Layers Targeted**: 11 layers
  - **Convolutional**: `features[0, 4, 8, 11, 15, 18, 22, 25]` (8 layers)
  - **Fully Connected**: `classifier[0, 3, 6]` (3 layers)
- **Architecture File**: `models/vgg.py`
- **Quantization Levels**: 3-bit, 4-bit, 5-bit, 8-bit

### 2. **AlexNet**
- **Dataset**: Fashion-MNIST (grayscale, resized to 227×227)
- **Input Size**: 227×227×1
- **Layers Targeted**: 8 layers
  - **Convolutional**: `conv1[0], conv2[0], conv3[0], conv4[0], conv5[0]` (5 layers)
  - **Fully Connected**: `fc1, fc2, fc3` (3 layers)
- **Architecture**: Defined inline in test script
- **Quantization Levels**: 3-bit, 4-bit, 5-bit, 8-bit

### 3. **ResNet-18** (Residual Network)
- **Dataset**: CIFAR-10
- **Input Size**: 32×32×3
- **Layers Targeted**: 18 layers
  - **Convolutional**: `conv1` + `layer1-4` blocks (17 layers)
  - **Fully Connected**: `fc` (1 layer)
- **Architecture File**: `models/resnet.py`
- **Quantization Levels**: 3-bit, 4-bit, 5-bit, 8-bit

### 4. **Inception v3**
- **Dataset**: CIFAR-10
- **Input Size**: 32×32×3 (adapted for CIFAR-10)
- **Layers Targeted**: Variable (depends on architecture)
- **Architecture File**: `models/inception.py`
- **Quantization Levels**: 4-bit, 5-bit, 8-bit (No 3-bit)

---

## 🔢 Quantization Levels

### **8-bit Quantization (Baseline)**
- **Range**: 0-255
- **Vulnerable Bits**: 0-7 (all 8 bits)
- **Protection**: None (baseline for comparison)
- **File Naming**: `q0-normalber00001.py`, `fi.py`, `fi2.py`
- **Purpose**: Measure fault impact without protection
- **Total Bits**: `sum * 8`

### **5-bit Quantization**
- **Range**: 0-31
- **Vulnerable Bits**: 0-6 (7 bits)
- **Protected Bits**: Bit 7
- **DMR Data Bit**: Bit 3
- **DMR Redundancy**: Bits 1, 2 (copy bit 3)
- **File Naming**: `q0-31ber00001.py`, `fi031.py`, `dmr031.py`
- **Total Bits**: `sum * 7`

### **4-bit Quantization**
- **Range**: 0-15
- **Vulnerable Bits**: 0-5 (6 bits)
- **Protected Bits**: Bits 6-7
- **DMR Data Bit**: Bit 4
- **DMR Redundancy**: Bits 2, 3 (copy bit 4)
- **File Naming**: `q0-15ber00001.py`, `fi015.py`, `dmr015.py`
- **Total Bits**: `sum * 6`

### **3-bit Quantization**
- **Range**: 0-7
- **Vulnerable Bits**: 0-4 (5 bits)
- **Protected Bits**: Bits 5-7
- **DMR Data Bit**: Bit 5
- **DMR Redundancy**: Bits 3, 4 (copy bit 5)
- **File Naming**: `q0-7ber00001.py`, `fi07.py`, `dmr.py`
- **Total Bits**: `sum * 5`

### **Quantization Comparison Table**

| Bit-Width | Value Range | Vulnerable Bits | Protected Bits | DMR Data Bit | Redundancy Bits | Total Bits Calc |
|-----------|-------------|-----------------|----------------|--------------|-----------------|-----------------|
| **8-bit** | 0-255 | 0-7 (8 bits) | None | N/A | N/A | `sum * 8` |
| **5-bit** | 0-31 | 0-6 (7 bits) | Bit 7 | Bit 3 | Bits 1, 2 | `sum * 7` |
| **4-bit** | 0-15 | 0-5 (6 bits) | Bits 6-7 | Bit 4 | Bits 2, 3 | `sum * 6` |
| **3-bit** | 0-7 | 0-4 (5 bits) | Bits 5-7 | Bit 5 | Bits 3, 4 | `sum * 5` |

---

## 📝 File Naming Conventions

### **Test Scripts**
- **8-bit**: `architecture-q-normal00001.py` (e.g., `vgg-q-normal00001.py`)
- **5-bit**: `q0-31ber00001.py` (31 = 2^5 - 1)
- **4-bit**: `q0-15ber00001.py` (15 = 2^4 - 1)
- **3-bit**: `q0-7ber00001.py` (7 = 2^3 - 1)

### **Fault Injection Classes**
- **Convolutional Layers**: `fiXX.py` or `fi.py` (8-bit)
- **Fully Connected Layers**: `fiXX2.py` or `fi2.py` (8-bit)
- **XX** = `07` (3-bit), `015` (4-bit), `031` (5-bit), or omitted (8-bit)

### **DMR Protection Classes**
- **Convolutional Layers**: `dmrXX.py` or `dmr.py` (3-bit)
- **Fully Connected Layers**: `dmrXX2.py` or `dmr2.py` (3-bit)
- **XX** = `015` (4-bit), `031` (5-bit), or omitted (3-bit)

### **Model Weights**
- **8-bit**: `qarchitecture-normal.pth` (e.g., `qvgg-normal.pth`)
- **5-bit**: `qarchitecture-0-31.pth` (e.g., `qvgg11-0-31.pth`)
- **4-bit**: `qarchitecture-0-15.pth` (e.g., `qvgg11-0-15.pth`)
- **3-bit**: `qarchitecture-0-7.pth` (e.g., `qvgg11-0-7.pth`)

### **Output Files**
- **Accuracy CSV**: `architecture-XX-fi50-ber00001.csv`
- **Predictions**: `output_architecture_XX_ber00001`

---

## 🛡️ DMR Protection Strategy

### **Dual Modular Redundancy (DMR) Principle**

DMR uses **majority voting** on redundant bits to detect and correct single-bit faults:

1. **Setup Phase**: Create redundancy by copying data bit to redundancy bits
2. **Fault Injection**: Random bit-flips in vulnerable bits
3. **Protection Phase**: Detect mismatches and correct using majority voting
4. **Evaluation**: Test model accuracy after correction

### **Bit Encoding Strategy by Quantization Level**

#### **3-bit DMR Encoding**
```
Bit Layout: [7][6][5][4][3][2][1][0]
            |  |  |  |  |  |  |  |
            |  |  └──┴──┴──┘  |  |
            |  |   Redundancy  |  |
            |  └── Data (bit 5)  |
            └─── Protected/Unused

- Data Bit: Bit 5
- Redundancy: Bits 3, 4 (copy bit 5)
- Vulnerable: Bits 0-4
- Protected: Bits 5-7
```

#### **4-bit DMR Encoding**
```
Bit Layout: [7][6][5][4][3][2][1][0]
            |  |  |  |  |  |  |  |
            |  └──┴──┴──┘  |  |  |
            |   Protected  |  |  |
            └─── Data (bit 4) ───┘
                  Redundancy (bits 2,3)

- Data Bit: Bit 4
- Redundancy: Bits 2, 3 (copy bit 4)
- Vulnerable: Bits 0-5
- Protected: Bits 6-7
```

#### **5-bit DMR Encoding**
```
Bit Layout: [7][6][5][4][3][2][1][0]
            |  |  |  |  |  |  |  |
            └──┴──┴──┴──┘  |  |  |
               Protected   |  |  |
                        Data ────┘
                    Redundancy

- Data Bit: Bit 3
- Redundancy: Bits 1, 2 (copy bit 3)
- Vulnerable: Bits 0-6
- Protected: Bit 7
```

### **DMR Workflow**

1. **Initialization (`dmr.set()`)**
   ```python
   # Create redundancy: copy data bit to redundancy bits
   int_bin_list[redundancy_bit1] = int_bin_list[data_bit]
   int_bin_list[redundancy_bit2] = int_bin_list[data_bit]
   ```

2. **Fault Injection (`fi.inject()`)**
   ```python
   # Randomly flip a vulnerable bit (0-4, 0-5, or 0-6)
   bit_position = random.randint(0, max_vulnerable_bit)
   flipped_value = original_value ^ (1 << bit_position)
   ```

3. **Protection (`dmr.protect()`)**
   ```python
   # Detect mismatch and correct using majority voting
   if redundancy_bits != data_bit:
       # Count votes from data bit and redundancy bits
       majority = majority_vote([data_bit, redundancy_bit1, redundancy_bit2])
       corrected_data_bit = majority
   ```

---

## 🔄 Workflow Overview

### **Standard Workflow (All Architectures)**

```
1. Load Quantized Model
   ↓
2. Setup DMR Redundancy (if protected)
   ↓
3. Save Protected Weights as Baseline
   ↓
4. For each iteration (20 iterations):
   a. Restore Baseline Weights
   b. Inject Faults (BER * total_bits)
   c. Apply DMR Protection (if protected)
   d. Evaluate on Test Dataset
   e. Record Accuracy
   ↓
5. Calculate Average Accuracy
6. Compare with Baseline
```

### **Key Parameters**

- **BER (Bit Error Rate)**: `0.00001` (0.001% of bits flipped)
- **Iterations**: `20` (Sufficient_no_faults)
- **Batch Size**: `128` (CIFAR-10) or `100` (Fashion-MNIST)
- **Dataset**: CIFAR-10 (VGG, ResNet, Inception) or Fashion-MNIST (AlexNet)

---

## 🔀 Key Differences Between Architectures

### **1. Layer Structure**

| Architecture | Conv Layers | FC Layers | Total Layers | Layer Naming |
|--------------|-------------|-----------|--------------|--------------|
| **VGG-11** | 8 | 3 | 11 | `features[i]`, `classifier[i]` |
| **AlexNet** | 5 | 3 | 8 | `conv[i][0]`, `fc[i]` |
| **ResNet-18** | 17 | 1 | 18 | `conv1`, `layer[i][j].conv[k]`, `fc` |
| **Inception** | Variable | Variable | Variable | Complex nested structure |

### **2. Dataset Differences**

| Architecture | Dataset | Input Size | Channels | Normalization |
|--------------|---------|------------|----------|---------------|
| **VGG-11** | CIFAR-10 | 32×32 | 3 | (0.4914, 0.4822, 0.4465) |
| **AlexNet** | Fashion-MNIST | 227×227 | 1 | (0.1307,) |
| **ResNet-18** | CIFAR-10 | 32×32 | 3 | (0.4914, 0.4822, 0.4465) |
| **Inception** | CIFAR-10 | 32×32 | 3 | (0.4914, 0.4822, 0.4465) |

### **3. Fault Injection Classes**

- **FI / FI2**: 8-bit (no bit restriction)
- **FI07 / FI072**: 3-bit (bits 0-4)
- **FI015 / FI0152**: 4-bit (bits 0-5)
- **FI031 / FI0312**: 5-bit (bits 0-6)

### **4. DMR Protection Classes**

- **DMR / DMR2**: 3-bit (bit 5 data, bits 3-4 redundancy)
- **DMR015 / DMR0152**: 4-bit (bit 4 data, bits 2-3 redundancy)
- **DMR031 / DMR0312**: 5-bit (bit 3 data, bits 1-2 redundancy)
- **No DMR**: 8-bit (baseline, no protection)

---

## 🧪 Experimental Setup

### **Common Experimental Parameters**

```python
BER = 0.00001                    # Bit Error Rate
Sufficient_no_faults = 20        # Number of test iterations
Batch Size = 128 (or 100)        # Depends on architecture
```

### **Output Files**

1. **Accuracy CSV**: Contains accuracy for each iteration
   - Columns: `noFI`, `Accuracy`
   - File: `architecture-XX-fi50-ber00001.csv`

2. **Detailed Predictions**: Contains predictions for each image
   - Columns: `fault_id`, `img_id`, `predicted`, `p0-p9`
   - File: `output_architecture_XX_ber00001`

### **Baseline Accuracies** (Typical values, may vary)

- **VGG-11**: ~92.4% (8-bit), ~92.2% (5-bit), ~92.2% (4-bit)
- **AlexNet**: Varies by quantization
- **ResNet-18**: Varies by quantization
- **Inception**: Varies by quantization

---

## 📊 Research Questions Addressed

1. **Does quantization improve fault tolerance?**
   - Compare 8-bit (baseline) vs quantized versions

2. **Does DMR protection help?**
   - Compare protected (3/4/5-bit) vs unprotected (8-bit)

3. **Which quantization level is optimal?**
   - Compare 3-bit, 4-bit, 5-bit accuracy under faults

4. **How does architecture affect fault tolerance?**
   - Compare VGG, AlexNet, ResNet, Inception

5. **What is the accuracy vs compression trade-off?**
   - Measure accuracy drop vs memory savings

---

## 🚀 Running Experiments

### **Step 1: Install Dependencies**
```bash
pip install -r requirements.txt
```

### **Step 2: Download Pretrained Weights**
Download from: https://drive.google.com/drive/folders/1R_EsvjougYKuMO2S44ArEI4xgYWuJ-bD

### **Step 3: Place Weights**
Place model weights in corresponding directories:
- `Architecture/Bit-width/qarchitecture-XX.pth`

### **Step 4: Run Experiment**
```bash
cd Architecture/Bit-width/
python q0-XXber00001.py
```

### **Step 5: View Results**
- Check console for accuracy metrics
- Check CSV file for detailed results
- Check output file for per-image predictions

---

## 📚 Key Concepts

### **Fault Injection (FI)**
- Simulates hardware faults (bit-flips)
- Randomly selects layer, weight, and bit position
- Flips selected bit to inject fault

### **Dual Modular Redundancy (DMR)**
- Uses redundant bits for error detection/correction
- Majority voting to correct single-bit faults
- Zero memory overhead (uses unused quantization bits)

### **Bit Error Rate (BER)**
- Fraction of bits that are flipped
- BER = 0.00001 means 0.001% of bits are faulty
- Used to calculate number of faults per iteration

### **Quantization**
- Reduces precision from 32-bit float to N-bit integer
- Creates unused bits that can be used for redundancy
- Trade-off: Accuracy vs Memory/Protection

---

## 🔍 Understanding Results

### **Accuracy Metrics**
- **Baseline Accuracy**: Accuracy without faults
- **Faulty Accuracy**: Accuracy after fault injection
- **Accuracy Drop**: Baseline - Faulty Accuracy
- **Average Faulty Accuracy**: Mean across 20 iterations

### **Interpretation**
- **Lower accuracy drop** = Better fault tolerance
- **Protected models** should have smaller accuracy drop
- **Higher quantization** = More protection bits but lower baseline accuracy

---

## 📖 References

- Paper: FORTUNE: A Negative Memory Overhead Hardware-Agnostic Fault Tolerance Technique in DNNs
- Link: https://www.techrxiv.org/users/777197/articles/1237379-fortune-a-negative-memory-overhead-hardware-agnostic-fault-tolerance-technique-in-dnns
- Quanto (Modified): https://github.com/nilay1400/quanto-modified

---

## 🎓 Summary

This project systematically evaluates fault tolerance in quantized CNNs across:
- **4 Architectures**: VGG-11, AlexNet, ResNet-18, Inception v3
- **4 Quantization Levels**: 3-bit, 4-bit, 5-bit, 8-bit
- **2 Protection Modes**: Protected (DMR) vs Unprotected (Baseline)
- **2 Datasets**: CIFAR-10, Fashion-MNIST

The goal is to demonstrate that quantization can provide fault tolerance through DMR without additional memory overhead, making it suitable for resource-constrained and fault-prone environments.



