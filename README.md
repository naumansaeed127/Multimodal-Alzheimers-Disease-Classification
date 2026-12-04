# A Multimodal Deep-Learning and Machine-Learning Framework for the Classification of Alzheimer's Disease Using MRI, Cognitive and Fluid-Biomarker Data

## 1. Project Overview

This Final Year Project focuses on multimodal Alzheimer's disease analysis by integrating three different types of medical data:

- **MRI Data:** Brain MRI images for extracting imaging features.
- **Clinical Data:** Clinical and cognitive assessment information.
- **Biomarker Data:** Biological indicators associated with Alzheimer's disease.

The objective is to investigate how combining multiple data modalities can support Alzheimer's disease classification.

## 2. Project Architecture

The project follows these main stages:

1. Dataset merging and deduplication.
2. MRI preprocessing and metadata cleaning.
3. MRI feature extraction using deep learning.
4. Clinical and biomarker data preparation.
5. Multimodal data linking.
6. Multimodal model development and evaluation.

## 3. Repository Structure

```text
Final_Year_Project/
│
├── Dataset_merging_deduplication_and_kag.../
│   └── 02_dataset_merging_deduplication_and_kaggle_upload.ipynb
│
├── MRI_features_3d_resnet18_scratch/
│   └── 04a_mri_features_3d_resnet18_scratch.ipynb
│
├── MRI_features_medicalnet_resnet10/
│   └── 04b_mri_features_medicalnet_resnet10.ipynb
│
├── MRI_preprocessing_and_metadata_cleaning/
│   └── 01_mri_preprocessing_and_metadata_cleaning.ipynb
│
├── Multimodal_data_linking_and_3dcnn_bas.../
│   └── 03_multimodal_data_linking_and_3dcnn_baseline.ipynb
│
├── Thesis/
│   └── Thesis.pdf
│
├── README.md
├── requirements.txt
```

## 4. Technologies Used

- Python
- Jupyter Notebook
- PyTorch
- NumPy
- Pandas
- Scikit-learn
- MedicalNet
- 3D ResNet18


## 5. Dataset Information

The project uses three data modalities:

| Modality   | Data                                       |
| ---------- | ------------------------------------------ |
| MRI        | Structural brain MRI images                |
| Clinical   | Cognitive and clinical assessment features |
| Biomarkers | Biological and biomarker measurements      |

**Dataset note:** The dataset is intended for research purposes. Access and use must follow the relevant dataset permissions and privacy requirements.

## 6. Models and Feature Extraction

The project includes:

- 3D ResNet18-based MRI feature extraction.
- MedicalNet ResNet10-based MRI feature extraction.
- Multimodal data linking.
- 3D CNN-based multimodal modelling.

## 7. How to Run the Project

### Step 1: Clone the repository

```bash
git clone https://github.com/naumansaeed127/Multimodal-Alzheimers-Disease-Classification.git
```

### Step 2: Open the project folder

```bash
cd Final_Year_Project
```

### Step 3: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the notebooks

Open the notebooks in the relevant folders and execute them according to the project workflow.

**Important:** Update dataset paths in the notebooks to match your local environment.

## 8. Results and Evaluation

Model performance, evaluation metrics, graphs, and experimental comparisons should be documented here after the final experiments.

## 9. Thesis Documentation

The `Thesis` folder contains the academic documentation describing the research problem, methodology, experiments, results, and conclusions.

## 10. Privacy and Data Usage

This repository should contain source code and permitted documentation. Do not upload identifiable patient records, private MRI scans, or restricted medical datasets without authorization.

## 11. Author

**Final Year Project:&#x20;**&#x41; Multimodal Deep-Learning and Machine-Learning Framework for the Classification of Alzheimer's Disease Using MRI, Cognitive and Fluid-Biomarker Data

**Degree:** Bachelor of Science (BS)

**Project Type:** Final Year Project (FYP)
