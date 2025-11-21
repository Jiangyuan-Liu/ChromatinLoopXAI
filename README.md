# Predicting Chromatin Loops from 1D Epigenomic Features  
### CNN Model • Performance Evaluation • Explainable AI (XAI) via SHAP

> **Note:** This is a *practice project* created for learning and exploration.  
> It is **not** an official analysis, publication, or part of any manuscript.

This repository presents a convolutional neural network (CNN) designed to predict **chromatin loops** using only 1D epigenomic signals—**CTCF**, **RAD21**, and **ATAC-seq**—as an efficient, low-cost alternative to Hi-C–based loop detection.

The model operates on **21×21 chromatin signal patches at 5 kb resolution** centered on candidate interaction pairs, learning spatial binding patterns that distinguish **true chromatin loops** from **non-loop** controls.

Negative interactions were selected to: <br>
- lie within the **same chromosome arm**,  
- match each cooresponding positive loop’s **genomic distance**,  
- **overlap CTCF peaks** at both anchors,  
- but **are not Hi-C loops**.  
These represent realistic CTCF-bound but non-looping controls.

---

## CNN Model Overview

- **Input:** 21 × 21 × 4 tensor  
  - Channels: CTCF, RAD21, ATAC, distance-to-center  
- **Architecture:**  
  - 2 convolutional layers  
  - Global average pooling  
  - Dense layer  
  - Sigmoid classifier  
- **Goal:** Identify anchor-like epigenomic patterns that characterize true chromatin loops.

---

## Data Source

This project uses Hi-C and epigenomic datasets from:

**Bond et al., 2023 — “Chromatin loop dynamics during cellular differentiation are associated with changes to both anchor and internal regulatory features.”**  
Genome Research 33(8):1258–1277  
https://genome.cshlp.org/content/33/8/1258

We specifically use the **0 h, 6 h, and 72 h Hi-C time points** with matched CTCF, RAD21, and ATAC-seq data.

---

## Model Performance

Evaluated on a held-out test set:

<table>
  <tr>
    <td><img src="images/ROC_curve.png" width="100%"/></td>
    <td><img src="images/PR_curve.png" width="100%"/></td>
  </tr>
</table>

---

## Hi-C heatmaps: sample 1799 (loop, left) and sample 2708 (non-loop control, right)

<table>
  <tr>
    <td style="border-right: 3px solid #ccc; padding-right: 10px;">
      <img src="images/HiC_heatmap_loop.png" width="100%"/>
    </td>
    <td style="padding-left: 10px;">
      <img src="images/HiC_heatmap_non_loop.png" width="100%"/>
    </td>
  </tr>
</table>

---

## CNN Activation Maps: What the Model Learns

<table>
  <tr>
    <td style="border-right: 3px solid #ccc; padding-right: 10px;">
      <img src="images/CNN_Activation_Maps_loop.png" width="100%"/>
    </td>
    <td style="padding-left: 10px;">
      <img src="images/CNN_Activation_Maps_non_loop.png" width="100%"/>
    </td>
  </tr>
</table>

---

## Explainable AI (XAI) with SHAP

To understand *how* the CNN makes loop vs. non-loop predictions, we applied **Explainable AI (XAI)** techniques using **SHAP**.

### **Global SHAP (What the model learns overall)**
We averaged absolute SHAP values across all samples to identify globally important features.

![](images/global_shap.png)

- **CTCF** shows the strongest, centrally focused importance.
- **RAD21** provides additional central structure.
- **ATAC** contributes broader contextual information.
- All channels peak at the **center pixel**, consistent with true loop anchors.

**Global XAI insight:**  
The CNN relies on biologically meaningful anchor signatures: central CTCF geometry supported by cohesin and chromatin accessibility.

### **Local SHAP (Why each individual prediction was made)**
For specific samples, we visualized signed SHAP maps:

<table>
  <tr>
    <td style="border-right: 3px solid #ccc; padding-right: 10px;">
      <img src="images/local_shap_loop.png" width="100%"/>
    </td>
    <td style="padding-left: 10px;">
      <img src="images/local_shap_non_loop.png" width="100%"/>
    </td>
  </tr>
</table>

- **True loops:** strong **red** SHAP at the center → evidence supporting loop formation.  
- **Non-loops:** central **blue** SHAP → evidence opposing loop formation.

**Local XAI insight:**  
The model makes decisions based on **precise spatial patterns**, not just peak intensity.

### **Summary of XAI Findings**
- The CNN is **not a black box** — XAI shows it uses correct biological cues.  
- True loops show aligned CTCF–RAD21–ATAC patterns with strong positive SHAP.  
- Non-loops lack proper alignment and receive negative SHAP.  
- SHAP confirms the model learned **real chromatin biology**, not spurious correlations.

---

## Final Summary

This project demonstrates that a compact CNN can accurately distinguish **true chromatin loops** from **non-loop** interactions using only 1D epigenomic features at 5 kb resolution.  
Even though many non-loop candidates contain **CTCF peaks at both anchors**, the model successfully learns the subtle **spatial and combinatorial patterns** of CTCF, RAD21, and ATAC-seq signals that are characteristic of real loop anchors.

Through Explainable AI (XAI) analyses with SHAP, we show that the CNN focuses on biologically meaningful features—such as central, high-intensity CTCF/RAD21 patterns—and correctly identifies when these features are misaligned or absent in non-loop controls.

Overall, this practice project highlights how **1D epigenomic profiles contain sufficient information to approximate aspects of 3D genome architecture**, and how deep learning can reveal the regulatory logic that separates looping from non-looping interactions.

---

## Acknowledgments
- Data used in this project comes from **Bond et al., Genome Research (2023)**.  
- Thanks to the open-source Python/ML ecosystem (TensorFlow, NumPy, Matplotlib, SHAP).  
- This project was developed solely for **learning, practice, and exploration**.

