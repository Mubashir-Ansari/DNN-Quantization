# FORTUNE Project: Quick Reference Guide

## 🎯 Project Quick Overview

**FORTUNE** = Fault Tolerance technique using Quantization + DMR (Dual Modular Redundancy)

### Key Innovation
- Uses **unused bits from quantization** for redundancy
- **Zero memory overhead** (no extra memory needed)
- **Hardware-agnostic** (works on any hardware)

---

## 📊 Architecture Comparison

| Architecture | Dataset | Input Size | Layers | Quantization Levels |
|--------------|---------|------------|--------|---------------------|
| **VGG-11** | CIFAR-10 | 32×32×3 | 11 | 3, 4, 5, 8-bit |
| **AlexNet** | Fashion-MNIST | 227×227×1 | 8 | 3, 4, 5, 8-bit |
| **ResNet-18** | CIFAR-10 | 32×32×3 | 18 | 3, 4, 5, 8-bit |
| **Inception v3** | CIFAR-10 | 32×32×3 | Variable | 4, 5, 8-bit |

---

## 🔢 Quantization Level Quick Reference

### **8-bit (Baseline)**
- **Value Range**: 0-255
- **Vulnerable Bits**: All 8 bits (0-7)
- **Protection**: ❌ None
- **Purpose**: Measure fault impact
- **Files**: `fi.py`, `fi2.py`, `q0-normalber00001.py`

### **5-bit (Protected)**
- **Value Range**: 0-31
- **Vulnerable Bits**: 7 bits (0-6)
- **Protected Bits**: Bit 7
- **DMR**: Bit 3 (data), Bits 1-2 (redundancy)
- **Files**: `fi031.py`, `dmr031.py`, `q0-31ber00001.py`

### **4-bit (Protected)**
- **Value Range**: 0-15
- **Vulnerable Bits**: 6 bits (0-5)
- **Protected Bits**: Bits 6-7
- **DMR**: Bit 4 (data), Bits 2-3 (redundancy)
- **Files**: `fi015.py`, `dmr015.py`, `q0-15ber00001.py`

### **3-bit (Protected)**
- **Value Range**: 0-7
- **Vulnerable Bits**: 5 bits (0-4)
- **Protected Bits**: Bits 5-7
- **DMR**: Bit 5 (data), Bits 3-4 (redundancy)
- **Files**: `fi07.py`, `dmr.py`, `q0-7ber00001.py`

---

## 📁 File Structure Quick Reference

### **Each Architecture/Bit-width Directory Contains:**

```
Architecture/Bit-width/
├── q0-XXber00001.py      # Main test script
├── fiXX.py / fiXX2.py    # Fault injection (conv/FC)
├── dmrXX.py / dmrXX2.py  # DMR protection (conv/FC)
├── qarchitecture-XX.pth  # Quantized model weights
├── models/               # Model definitions
├── datasets/             # Dataset (if needed)
├── output_*.csv          # Accuracy results
└── output_*              # Detailed predictions
```

### **Naming Patterns:**
- **XX** = `7` (3-bit), `15` (4-bit), `31` (5-bit), or `normal` (8-bit)
- **fiXX.py** = Fault injection for convolutional layers
- **fiXX2.py** = Fault injection for fully connected layers
- **dmrXX.py** = DMR protection for convolutional layers
- **dmrXX2.py** = DMR protection for fully connected layers

---

## 🔄 Workflow Summary

```
1. Load Model → 2. Setup DMR → 3. Save Baseline → 4. For 20 iterations:
   a. Restore Weights
   b. Inject Faults (BER * total_bits)
   c. Apply DMR Protection
   d. Evaluate Accuracy
5. Calculate Average → 6. Compare with Baseline
```

---

## 🛡️ DMR Protection Strategy

### **How DMR Works:**

1. **Setup**: Copy data bit to redundancy bits
   ```
   Bit 4 (data) → Copy to Bits 2, 3 (redundancy)
   ```

2. **Fault Injection**: Random bit-flip in vulnerable bits
   ```
   Original: 00001100 (bit 4 = 1)
   Fault:    00000100 (bit 4 flipped to 0)
   ```

3. **Detection**: Compare data bit with redundancy bits
   ```
   Bit 4 = 0, Bit 3 = 1, Bit 2 = 1 → Mismatch detected!
   ```

4. **Correction**: Majority voting
   ```
   Votes: Bit 4=0, Bit 3=1, Bit 2=1
   Majority: 1 → Correct Bit 4 to 1
   ```

---

## 📊 Bit Encoding Comparison

### **3-bit DMR:**
```
[7][6][5][4][3][2][1][0]
 |  |  |  |  |  |  |  |
 |  |  D  R  R  |  |  |
 └──┴──┴──┴──┘  └──┘
 Protected    Vulnerable
```
- Data: Bit 5
- Redundancy: Bits 3, 4

### **4-bit DMR:**
```
[7][6][5][4][3][2][1][0]
 |  |  |  |  |  |  |  |
 |  └──┴──┴──┘  |  |  |
 |   Protected  |  |  |
 └─── Data (4) ────┘
     Redundancy (2,3)
```
- Data: Bit 4
- Redundancy: Bits 2, 3

### **5-bit DMR:**
```
[7][6][5][4][3][2][1][0]
 |  |  |  |  |  |  |  |
 └──┴──┴──┴──┘  |  |  |
   Protected    |  |  |
              Data ────┘
           Redundancy
```
- Data: Bit 3
- Redundancy: Bits 1, 2

---

## 🎯 Key Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| **BER** | 0.00001 | Bit Error Rate (0.001% bits flipped) |
| **Iterations** | 20 | Number of test runs |
| **Batch Size** | 128/100 | Depends on architecture |
| **Total Bits (8-bit)** | `sum * 8` | Total vulnerable bits |
| **Total Bits (5-bit)** | `sum * 7` | Total vulnerable bits |
| **Total Bits (4-bit)** | `sum * 6` | Total vulnerable bits |
| **Total Bits (3-bit)** | `sum * 5` | Total vulnerable bits |

---

## 🔍 Layer Targeting by Architecture

### **VGG-11:**
```python
layer_list = [
    'features[0]', 'features[4]', 'features[8]', 'features[11]',
    'features[15]', 'features[18]', 'features[22]', 'features[25]',
    'classifier[0]', 'classifier[3]', 'classifier[6]'
]
```

### **AlexNet:**
```python
layer_list = [
    'conv1[0]', 'conv2[0]', 'conv3[0]', 'conv4[0]', 'conv5[0]',
    'fc1', 'fc2', 'fc3'
]
```

### **ResNet-18:**
```python
layer_list = [
    'conv1',
    'layer1[0].conv1', 'layer1[0].conv2', 'layer1[1].conv1', 'layer1[1].conv2',
    'layer2[0].conv1', 'layer2[0].conv2', 'layer2[1].conv1', 'layer2[1].conv2',
    'layer3[0].conv1', 'layer3[0].conv2', 'layer3[1].conv1', 'layer3[1].conv2',
    'layer4[0].conv1', 'layer4[0].conv2', 'layer4[1].conv1', 'layer4[1].conv2',
    'fc'
]
```

---

## 📈 Expected Results Pattern

### **Accuracy Trends:**
1. **8-bit (Baseline)**: Highest baseline accuracy, no protection
2. **5-bit (Protected)**: Slight accuracy drop, DMR protection
3. **4-bit (Protected)**: Moderate accuracy drop, better protection
4. **3-bit (Protected)**: Larger accuracy drop, strongest protection

### **Fault Tolerance:**
- **Protected models** (3/4/5-bit) should maintain accuracy better under faults
- **Higher quantization** = More protection bits but lower baseline
- **Trade-off**: Accuracy vs Fault Tolerance

---

## 🚀 Quick Start Commands

### **Run VGG-11 8-bit:**
```bash
cd VGG-11/8-bit
python vgg-q-normal00001.py
```

### **Run VGG-11 5-bit (Protected):**
```bash
cd VGG-11/5-bit
python q0-31ber00001.py
```

### **Run ResNet-18 4-bit (Protected):**
```bash
cd ResNet-18/4-bit
python q0-15ber00001.py
```

### **Run AlexNet 3-bit (Protected):**
```bash
cd AlexNet/3-bit
python q0-7ber00001.py
```

---

## 💡 Key Insights

1. **Quantization creates unused bits** → Used for redundancy
2. **DMR provides fault tolerance** → Majority voting corrects faults
3. **Zero memory overhead** → No extra memory needed
4. **Trade-off exists** → Higher quantization = More protection but lower accuracy
5. **Architecture matters** → Different architectures have different fault tolerance

---

## 📚 File Naming Cheat Sheet

| Quantization | Test Script | FI Classes | DMR Classes | Model Weights |
|--------------|-------------|------------|-------------|---------------|
| **8-bit** | `q0-normalber00001.py` | `fi.py`, `fi2.py` | None | `qarch-normal.pth` |
| **5-bit** | `q0-31ber00001.py` | `fi031.py`, `fi0312.py` | `dmr031.py`, `dmr0312.py` | `qarch-0-31.pth` |
| **4-bit** | `q0-15ber00001.py` | `fi015.py`, `fi0152.py` | `dmr015.py`, `dmr0152.py` | `qarch-0-15.pth` |
| **3-bit** | `q0-7ber00001.py` | `fi07.py`, `fi072.py` | `dmr.py`, `dmr2.py` | `qarch-0-7.pth` |

---

## 🎓 Research Questions

1. ✅ Does quantization improve fault tolerance?
2. ✅ Does DMR protection help?
3. ✅ Which quantization level is optimal?
4. ✅ How does architecture affect fault tolerance?
5. ✅ What is the accuracy vs compression trade-off?

---

## 🔗 Related Files

- **PROJECT_GUIDE.md**: Comprehensive project documentation
- **README.md**: Project overview and setup instructions
- **requirements.txt**: Python dependencies

---

## 📖 Summary

**FORTUNE** evaluates fault tolerance across:
- **4 Architectures** × **4 Quantization Levels** = **16 Configurations**
- **Protected vs Unprotected** models
- **Multiple Datasets** (CIFAR-10, Fashion-MNIST)
- **Systematic Evaluation** of accuracy under faults

The goal is to demonstrate that **quantization can provide fault tolerance without memory overhead**, making it suitable for resource-constrained and fault-prone environments.



