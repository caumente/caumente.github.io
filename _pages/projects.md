---
layout: archive
permalink: /projects/
title: "Projects"
author_profile: true
profile_styles: true
hide_title: true
redirect_from:
  - /projects.html
---

## BTS U-Net {#data-driven-approach-for-brain-tumor-segmentation}
{: .project-heading}

A lightweight architecture for brain tumor segmentation in MRI. In the reported BraTS 2020 experiments, training time was 11.3–79.2% lower than for the four baseline architectures, with segmentation performance comparable to the strongest baseline. The study also explored whether classifying glioma type before segmentation could improve results.

[BTS U-Net code](https://github.com/caumente/brain_tumor_segmentation) · [BTS U-Net paper](https://doi.org/10.1016/j.bspc.2025.107490)

## Multi-task learning for breast ultrasound {#multi-task-learning-breast-cancer-classification-and-segmentation}
{: .project-heading}

A framework for segmenting and classifying breast lesions in ultrasound images. The repository includes model training and dataset preprocessing. The study compared joint and single-task training and produced Curated BUSI after identifying duplicate images and annotation inconsistencies.

[Multi-task learning code](https://github.com/caumente/multi_task_breast_cancer) · [Multi-task learning paper](https://doi.org/10.1016/j.cmpb.2024.108540) · [Curated BUSI dataset](https://doi.org/10.5281/zenodo.19047974)

## AUDIT {#audit-analysis-and-evaluation-dashboard-of-artificial-intelligence-models}
{: .project-heading}

A Python library and interactive dashboard for evaluating segmentation models and MRI datasets. Use the dashboard to compare models, inspect individual cases and analyse changes in performance over time. The documentation includes installation instructions and tutorials for running analyses on your own data.

[AUDIT documentation](https://caumente.github.io/AUDIT/) · [AUDIT code](https://github.com/caumente/AUDIT) · [AUDIT paper](https://doi.org/10.1016/j.cmpb.2025.108991)
