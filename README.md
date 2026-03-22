# HFEF: High-Frequency Energy Fusion for Nuclei Segmentation

🚀 Official implementation of our QIMS paper:  
**"High-frequency energy fusion: enhancing nuclei segmentation using high-frequency energy fusion and boundary-aware loss"**

---

## 🧠 Overview

Nuclei segmentation in histopathology images remains challenging due to:

- Blurry or weak boundaries
- Overlapping nuclei (clustered regions)
- High intra-class variability

To address these challenges, we propose **HFEF**, a boundary-enhanced segmentation framework that:

- Integrates **high-frequency energy (via SWT)** as an additional input channel
- Introduces a **boundary-aware loss (ST-Loss)** to improve edge precision
- Leverages **multi-task learning** for nuclei and edge prediction

---

<img width="670" height="421" alt="image" src="https://github.com/user-attachments/assets/2c28aec6-a72a-4d4a-8ea7-9c0f9de74f74" />


## 🏗️ Framework

The HFEF framework consists of:

1. **High-Frequency Extraction (SWT)**
   - Extracts edge-sensitive high-frequency components
   - Augmented as the 4th channel alongside RGB

2. **Multi-task Segmentation Network**
   - Main task: nuclei segmentation
   - Auxiliary tasks:
     - Normal edge detection
     - Cluster edge detection

3. **Boundary-aware Loss**
   - Combines Dice, CE, and Structure-aware loss (ST-Loss)
   - Improves boundary delineation

---

## 📊 Key Results

<img width="798" height="282" alt="image" src="https://github.com/user-attachments/assets/c69a9ed4-3230-46f7-8023-eb7674b74c63" />
<img width="698" height="382" alt="image" src="https://github.com/user-attachments/assets/7ae25556-979e-4d79-a836-99b993480d24" />


> HFEF significantly improves boundary accuracy while maintaining strong segmentation performance.

### Citation

If you find this work useful, please cite:
@article{wu2025hfef,
  title={High-frequency energy fusion: enhancing nuclei segmentation using high-frequency energy fusion and boundary-aware loss},
  author={Wu, Xuening and others},
  journal={Quantitative Imaging in Medicine and Surgery},
  year={2025}
}
