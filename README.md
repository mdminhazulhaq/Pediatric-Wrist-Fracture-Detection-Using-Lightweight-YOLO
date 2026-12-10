# Pediatric Wrist Fracture Detection Using Lightweight YOLOv8 Model Under Resource-Constrained Devices

**Attention-enhanced YOLOv8n for pediatric wrist fracture detection from X-ray images using the GRAZPEDWRI-DX dataset, evaluated on NVIDIA RTX 3070 and Jetson Nano.**

## Overview

This project presents an optimized YOLOv8n model for detecting pediatric distal radius fractures in wrist X-ray images. The work focuses on improving the detection of small and subtle fracture regions while retaining practical inference performance on resource-constrained hardware.

The proposed model modifies the baseline YOLOv8n architecture by introducing an attention-based convolution block, replacing the default SiLU activation with GELU, and integrating a C2PSA block into the backbone. The model was evaluated using the GRAZPEDWRI-DX pediatric wrist X-ray dataset and tested on an NVIDIA RTX 3070 GPU and an NVIDIA Jetson Nano.

## Research Objectives

- Develop an improved lightweight YOLOv8n model for pediatric distal radius fracture detection.
- Improve feature learning for detecting small and subtle fracture regions in wrist X-rays.
- Maintain computational efficiency for inference on resource-constrained devices.
- Evaluate the proposed model against the baseline YOLOv8n architecture.

## Dataset

**GRAZPEDWRI-DX: A Pediatric Wrist Trauma X-ray Dataset for Machine Learning**

The model was trained and evaluated using the GRAZPEDWRI-DX pediatric wrist X-ray dataset.

- [Dataset files on Figshare](https://doi.org/10.6084/m9.figshare.14825193)
- [Original dataset paper](https://doi.org/10.1038/s41597-022-01328-z)

Please obtain the dataset from its original source and cite the dataset publication when using it. This repository does not redistribute the dataset. The dataset is licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. Users must follow the dataset license and must not attempt to re-identify individuals represented in the data.

## Proposed Model

The proposed model is based on the YOLOv8n baseline and includes the following modifications:

1. **Attention-based convolution block:** Replaces the standard C2f block to enhance feature learning.
2. **GELU activation:** Replaces the default SiLU activation function.
3. **C2PSA integration:** Adds a C2PSA block to the backbone to strengthen feature extraction for small-object detection.

These modifications were introduced to improve pediatric wrist-fracture detection while maintaining a lightweight architecture suitable for embedded deployment.

## Experimental Setup

| Item | Configuration |
|---|---|
| Baseline model | YOLOv8n |
| Proposed model | Attention-enhanced YOLOv8n |
| Dataset | GRAZPEDWRI-DX |
| GPU evaluation platform | NVIDIA RTX 3070 |
| Embedded evaluation platform | NVIDIA Jetson Nano |
| Detection task | Pediatric distal radius fracture detection in wrist X-rays |

The conference abstract documents the dataset, model modifications, and evaluation platforms. Detailed training settings such as the train/validation/test split, input resolution, number of epochs, batch size, and optimizer are not specified here because they should be taken from the original experiment configuration rather than inferred.

## Quantitative Results

The proposed model was compared with the baseline YOLOv8n model.

| Evaluation metric | YOLOv8n baseline | Proposed model |
|---|---:|---:|
| Precision | 0.925 (92.5%) | **0.946 (94.6%)** |
| Recall | 0.68 (68.0%) | **0.69 (69.0%)** |
| F1-score | 0.50 | **0.51** |
| mAP50 | 53.6% | **57.8%** |
| mAP95* | 28.8% | **30.3%** |
| Inference speed — RTX 3070 | 72.4 FPS | 70.1 FPS |
| Inference speed — Jetson Nano | 18 FPS | 17 FPS |

The proposed model achieved higher precision, recall, F1-score, and mAP50 than the baseline. Its mAP50 increased by **4.2 percentage points** (from 53.6% to 57.8%). Inference speed remained comparable on both tested platforms, although the proposed model recorded slightly lower FPS than the baseline.

* The metric is labelled **mAP95** in the original conference abstract. Please verify the precise metric definition against the original evaluation output before treating it as a standard metric label.

## Qualitative Detection Results

The following figure presents representative detection results of the baseline YOLOv8n and the proposed attention-enhanced model on the GRAZPEDWRI-DX pediatric wrist X-ray dataset.

![Pediatric wrist fracture detection comparison](Picture1.jpg)

*Figure 1. Detection results on the GRAZPEDWRI-DX wrist X-ray dataset: (a) fracture and text; (b) soft tissue, pronator sign, fracture, and text.*

## Embedded Deployment

The proposed model was evaluated on two hardware platforms:

- **NVIDIA RTX 3070:** 70.1 FPS for the proposed model.
- **NVIDIA Jetson Nano:** 17 FPS for the proposed model.

These results demonstrate that the model maintained inference performance suitable for real-time processing on the tested Jetson Nano platform. They do not, by themselves, establish clinical readiness or diagnostic performance in a clinical workflow.

## Conference Presentation and Award

This research was presented at the **4th International Orthopaedic Postgraduate Symposium (IOPS4)**, organized by the National Orthopaedic Centre of Excellence in Research and Learning (NOCERAL), Department of Orthopaedic Surgery, Faculty of Medicine, Universiti Malaya.

- **Date:** October 29, 2025
- **Presentation:** Oral presentation
- **Recognition:** **First Prize Oral Presentation Winner**
- **Category:** Free Paper

**Presentation title:** *Lightweight YOLOv8 with Attention-Enhanced Backbone for Real-Time Pediatric Wrist Fracture Detection Using Resource Constrained Device.*
## Conference Abstract

The research abstract was included in the official program book of the **4th International Orthopaedic Postgraduate Symposium (IOPS4)**, Universiti Malaya, 2025.

- **Program book section:** Postgraduate Oral Presentation
- **Presentation listing:** Page 7
- **Research abstract:** Pages 26–27

[Read the Conference Abstract (PDF)](IOPS4_Conference_Abstract.pdf)


[View the IOPS4 First Prize Oral Presentation Certificate (PDF)](Best_Presenter_Award_IOPS.pdf)

## Code Availability

This repository currently documents the research objective, dataset source, model modifications, selected experimental results, and conference recognition. The complete training implementation and trained model weights are not included in this repository at this stage. If code or weights are added later, their availability, setup instructions, and reproduction steps should be documented here.

## Responsible Use

This project is an academic research prototype evaluated on a public research dataset. It has not been established as a clinically validated medical device and must not be used as a substitute for assessment by qualified healthcare professionals or for making clinical decisions.

Use the dataset only in accordance with its original license and terms. Do not attempt to identify any individual represented in the dataset.

## References

1. Nagy, E., Janisch, M., Hržić, F., Sorantin, E., and Tschauner, S. (2022). **A pediatric wrist trauma X-ray dataset (GRAZPEDWRI-DX) for machine learning.** *Scientific Data*, 9, 222. [https://doi.org/10.1038/s41597-022-01328-z](https://doi.org/10.1038/s41597-022-01328-z)
2. [GRAZPEDWRI-DX dataset — Figshare](https://doi.org/10.6084/m9.figshare.14825193)
3. [Ultralytics YOLO documentation](https://docs.ultralytics.com/)

## License

No open-source license is currently provided for the original code or materials in this repository. Unless a license is added, reuse, redistribution, or modification of the original project materials is not granted. The GRAZPEDWRI-DX dataset is separately licensed under CC BY 4.0; that dataset license does not automatically apply to this repository's original code or materials.
