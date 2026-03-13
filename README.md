# Skin Disease Detection using YOLOv5

This project is an academic computer vision prototype that uses common skin disease image samples from the Philippines to train a YOLOv5 object detection model. It was built as part of a thesis / research effort and serves as an archive of an early deep learning project focused on medical-image-related detection workflows.

## Overview

The repository contains raw and annotated image datasets, thesis-related graphs, a Jupyter notebook workflow, and a Python training/inference script based on YOLOv5. The goal of the project was to explore whether skin disease samples could be used to train a custom object detection model for identifying disease patterns from images.

This repository is best viewed as a research and learning project rather than a production-ready medical system.

## Features

- Custom skin disease dataset workflow
- Raw and annotated image data included
- YOLOv5-based object detection training pipeline
- Jupyter Notebook experimentation
- Python script for model training and inference
- Thesis graphs / results materials included
- Roboflow dataset integration
- Basic evaluation and inference flow

## Tech Stack

- **Language:** Python
- **Notebook:** Jupyter Notebook / Google Colab style workflow
- **Model Framework:** YOLOv5
- **Libraries / Tools:** PyTorch, Roboflow, W&B
- **Use Case:** Skin disease object detection research

## Repository Structure

```text
Skin-Disease-Detection-Python-YoloV5-Project/
├── ANNOTATED DATA/
├── RAW DATA/
├── Thesis Graphs HMS/
├── Main Notebook.ipynb
├── Program.py
└── README.md
```

## Project Contents

### `RAW DATA/`
Contains the original collected image samples used in the project.

### `ANNOTATED DATA/`
Contains the labeled / prepared data used for model training.

### `Main Notebook.ipynb`
Notebook-based workflow for experimentation, training setup, and research steps.

### `Program.py`
Python / Colab-style script used for:
- installing dependencies
- cloning YOLOv5
- downloading dataset versions through Roboflow
- configuring training
- running detection / inference
- visualizing training results

### `Thesis Graphs HMS/`
Contains graphs or output materials used in the thesis / analysis.

## How It Works

The project follows a typical custom object detection workflow:

1. Collect skin disease image samples
2. Prepare and annotate the dataset
3. Export the dataset in YOLOv5 format
4. Train a custom YOLOv5 model
5. Evaluate performance using generated metrics and result plots
6. Run inference on test images

## Model Workflow

The included script shows a pipeline that:

- installs required dependencies
- clones the YOLOv5 repository
- downloads the custom dataset from Roboflow
- reads dataset YAML configuration
- prepares model configuration
- trains a custom detector
- generates training result plots
- runs inference using trained weights
- supports optional deployment through Roboflow

## Requirements

To run or revisit this project, you will typically need:

- Python 3.x
- Jupyter Notebook or Google Colab
- PyTorch
- YOLOv5 dependencies
- Roboflow account / dataset access
- GPU runtime recommended for training

## Getting Started

### Option 1: Explore as a research archive
You can review:
- the dataset folders
- the notebook
- the Python script
- the thesis graphs

This is the easiest way to understand the project without rerunning training.

### Option 2: Re-run the notebook / training flow
1. Clone the repository:
   ```bash
   git clone https://github.com/shreyanshjain1/Skin-Disease-Detection-Python-YoloV5-Project.git
   ```

2. Open `Main Notebook.ipynb` in Jupyter Notebook or Google Colab.

3. Review and update dependency versions as needed.

4. Replace any old API keys / external dataset references with your own credentials.

5. Reconfigure paths and dataset sources if needed.

6. Run training on a GPU-enabled environment.

## Important Notes

- This is an older academic / experimental repository.
- It is not a medical diagnostic product.
- It should not be used for real-world diagnosis or treatment decisions.
- Some dependencies, commands, and YOLOv5 setup steps may now be outdated.
- The Python script is written in a notebook / Colab-export style and may need cleanup before production-style reuse.
- External service credentials and dataset access settings should be secured before public reuse.

## Suggested Improvements

If I revisit this project, these are the updates I would make:

- Clean and refactor `Program.py` into a proper Python training script
- Remove hardcoded credentials / API keys
- Add a `requirements.txt`
- Add environment variable support for secrets
- Document dataset classes clearly
- Add sample outputs / screenshots of detections
- Add model results summary (mAP, precision, recall)
- Improve folder organization
- Add reproducible setup instructions
- Upgrade the workflow to a more current YOLO version if needed
- Add a disclaimer section for research-only / non-clinical use
- Add licensing / dataset usage notes

## Portfolio Value

I keep this repository as part of my development and research journey. It represents an early hands-on project involving:

- Python
- computer vision
- YOLO object detection
- dataset preparation
- model training workflows
- applied AI research


## Author

**Shreyansh Jain**  
GitHub: [shreyanshjain1](https://github.com/shreyanshjain1)

---

This repository is kept primarily for learning history, academic portfolio, and project archiving purposes.
