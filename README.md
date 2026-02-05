# Optimization of Acrylic Laser Cutting Quality Using Computer Vision

**Abstract.** Laser cutting is widely used in various manufacturing industries, where cut quality is highly dependent on process parameters such as material type, material thickness, heat level, and cutting speed. This study investigates the effect of laser cutting parameters on the geometric conformity of acrylic samples using computer vision–based evaluation. A total of 28 cutting samples were produced under systematically varied combinations of laser power and cutting speed, while material type and thickness were kept constant. The conformity of each sample to the ground-truth reference was assessed using the Intersection over Union (IoU) metric, calculated by comparing the binary mask of each cutting result with the ideal mask. The results show that higher laser power tends to improve cut accuracy, while excessively high cutting speeds reduce conformity. The optimal performance was achieved at a power of 80 and a speed of 10, yielding the highest IoU value of approximately 0.926. Although numerical differences across samples were relatively small, the findings highlight that precise adjustment of cutting parameters can still yield measurable improvements in accuracy. Beyond experimental validation, this study demonstrates the potential of integrating computer 
vision techniques into industrial cutting workflows. The use of automated IoU-based evaluation provides a reliable and objective means of quality control, reducing reliance on manual inspection and enhancing consistency. Such an approach could be to improve efficiency, minimize material waste, and ensure high-quality output in industries where precision is critical.  

---

## Overview 
Laser cutting quality is highly influenced by process parameters such as laser power and cutting speed. Traditional visual inspection is subjective and inconsistent. This project proposes an automated approach using computer vision to:
* Convert cutting results into binary masks
* Compare results with a ground-truth reference
* Quantify geometric accuracy using IoU
* Analyze the relationship between parameters and cutting quality

The system helps identify parameter combinations that yield the most accurate cutting results.


## Research Objectives 
* Develop a computer vision pipeline for evaluating laser cutting quality
* Analyze the influence of laser power and cutting speed on geometric conformity
* Identify optimal parameter settings for acrylic laser cutting
* Demonstrate the feasibility of IoU-based evaluation for industrial quality control


## Experimental Setup
* Material: Acrylic (constant thickness and type)
* Design Pattern: Universitas Hasanuddin logo
* Variables:
  * Laser Power (%)
  * Cutting Speed (mm/s)
* Number of Samples: 28 cutting results + 1 ground-truth reference 


## Methodology 
1. Ground-truth image preprocessing
2. Capture cutting result images using HD camera
3. Convert images to grayscale
4. Apply Otsu thresholding to obtain binary masks
5. Resize masks using nearest-neighbor interpolation
6. Compute IoU between each sample and ground-truth mask
7. Visualize results using tables, scatter plots, and heatmaps

```
Ground Truth Image
        ↓
Binary Mask (GT_mask)
        ↓
Cut Result Images → Grayscale → Otsu Threshold → cut_mask
        ↓
Resize (if needed)
        ↓
IoU Computation
        ↓
Visualization (Scatter Plot, Heatmap)
```

**Intersection over Union (IoU)**

![IoU Formula](image.png) 
Higher IoU indicates better geometric conformity.


## Key Findings 
* Higher laser power generally improves cutting accuracy
* Higher cutting speed tends to reduce accuracy
* Best result achieved at:
  * Power = 80%
  * Speed = 10 mm/s
  * IoU ≈ 0.926
* Although differences are small, proper parameter tuning yields measurable improvements.


## Requirements 
* Python 3.8+
* OpenCV
* NumPy
* Matplotlib
* scikit-image


## Output 
* IoU values for each parameter combination
* Scatter plots:
  * Power vs IoU
  * Speed vs IoU
* Heatmap of Power–Speed–IoU relationship

