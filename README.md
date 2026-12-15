# P&ID Symbol Detection and Tag Recognition using DE-DETR

An AI-based **Piping and Instrumentation Diagram (P&ID) Symbol Detection and Tag Recognition** project using DE-DETR, EasyOCR and spatial association techniques.

## Project Overview

P&ID diagrams contain engineering symbols and associated alphanumeric tags. Manually identifying these symbols and connecting them to their corresponding tags is time-consuming.

This project aims to automate the process through:

- Object detection using DE-DETR.
- Text extraction using EasyOCR.
- Normal and rotated-image OCR processing.
- Spatial association of detected symbols with extracted text.
- Interactive visualization through a Gradio application.

## Kaggle Notebook

The complete project implementation and execution are available in Kaggle:

**[Open P&ID Symbol Detection Project – Kaggle Notebook](https://www.kaggle.com/code/nidharshanaamj/pid-symbol-detection-project/edit/run/379299506)**

The Kaggle notebook contains the experimental workflow, model execution, evaluation and application development.

## Dataset Overview

| Description | Details |
|---|---:|
| Total image tiles | 30,000 |
| Image dimensions | 1280 × 1280 |
| Source drawings | 500 |
| Annotated objects | 195,759 |
| Symbol categories | 32 |
| Training drawings | 350 |
| Validation drawings | 75 |
| Test drawings | 75 |
| Test image tiles | 4,500 |

The dataset was divided at drawing level to reduce data leakage between training, validation and testing.

## Project Workflow

1. **Dataset Preparation:** Dataset inspection, annotation analysis, class distribution and drawing-level splitting.
2. **DE-DETR Model:** Model configuration, training workflow, checkpoint loading and object detection.
3. **OCR Processing:** EasyOCR-based text extraction using normal and rotated-image passes.
4. **Symbol–Tag Association:** Spatial candidate generation and association of detected symbols with extracted text.
5. **Evaluation:** COCO-based object detection evaluation and class-wise performance analysis.
6. **Interactive Application:** Gradio interface for image upload, symbol detection, OCR visualization and class-wise highlighting.

## Model Architecture

The DE-DETR configuration used in the project includes:

- ResNet-50 backbone.
- Three feature levels.
- Six encoder and six decoder layers.
- Hidden dimension: 256.
- Attention heads: 8.
- Object queries: 100.
- Box refinement enabled.
- 32 detection categories.

## Evaluation Results

The model was evaluated on 4,500 held-out test tiles.

| Metric | Result |
|---|---:|
| mAP @ IoU 0.50:0.95 | **89.45%** |
| AP @ IoU 0.50 | **97.54%** |
| AP @ IoU 0.75 | **97.42%** |
| Precision | **89.12%** |
| Recall | **98.10%** |
| F1-score | **93.40%** |

Additional evaluation outputs include:

- Precision–Recall curves.
- Per-class Average Precision.
- Confusion matrix.
- Small, medium and large object evaluation.
- True positive, false positive and false negative counts.

These metrics describe object detection performance. OCR extraction and symbol–tag association outputs are not independently verified accuracy measurements.

## Interactive Application

The Gradio application provides:

- P&ID image upload.
- DE-DETR symbol detection.
- Normal and rotated OCR visualization.
- Class-wise symbol highlighting.
- OCR text selection and highlighting.
- Detection and OCR result tables.
- CSV export of results.

## Technologies Used

- Python
- PyTorch
- DE-DETR
- ResNet-50
- EasyOCR
- OpenCV
- COCO Evaluation API
- Gradio