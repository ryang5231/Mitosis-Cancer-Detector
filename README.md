# Mitosis Cancer Detector
\(Work in Progress\)  

## Overview
Uses OpenCV to preprocess images, and used bag of visual words to train a Support Vector Classifier and Random Forest Classifier.

(Note) I didn't use any ML frameworks due to school assignment requirements.

### My own notes  
**BOVW**: Image data expressed as histograms. In this scenario, the histograms are meant to provide a way to represent features of cells in the hopes that there are commonalities between cell histograms, and thus a definitive way to identify cells undergoing mitosis.  
  
**SVC**: Supervised ML model that finds the most optimal hyperplane to classify data into distinct classes. Excels with clearly separable data and overfitting resistant.  
  
**Random Forest Classifier**: Supervised ML model that takes many random subsets of data as training data to train many decision trees; predictions are formed either by using classification (majority wins) or regressing (averaging) all trees. Excels even when overfitted and handling non-linear relationships, providing easy interpretability of feature importance.  
  
## Project Structure
The training, testing and validation folders dictated from this file structure.  
The .pkl files are named according to the hyperparameters used.    

Training folder     > contains all files from A01_v2, A03_v2, A04_v2  
Testing folder      > contains all files from A00_v2  
Validation folder   > contains all files from A02_v2  

```
<your project directory\>/  
├── training/  
│   ├── stor/  (caching of preprocessed features)
│   │   ├── features/  
│   │   └── histograms/  
│   ├── A01_00.bmp  
│   ├── A01_00.csv  
│   ├── ...  
│   ├── A04_08.csv  
│   └── A04_08.bmp  
│  
├── testing/  
│   ├── stor/  (caching of preprocessed features)
│   │   ├── features/  
│   │   └── histograms/  
│   ├── A00_01.bmp  
│   └── A00_01.csv  
│  
├── validation/  
│   ├── stor/  (caching of preprocessed features)
│   │   ├── features/  
│   │   └── histograms/  
│   ├── A02_02.bmp  
│   └── A02_02.csv  
```
  
## Main File Explanation  
The main file is separated into stages:  
  
### Stage 1: Marking Mitosis Cells  
All sample images have corresponding CSV files marking the pixel locations of mitosis cells. This stage provides a visual representation of the marked cells.  
  
### Stage 2: Separating Cells from Background
From the red background, remove the red dye and isolate the noteworthy cells for observation.  
  
### Stage 3: "Describing" Mitosis  
Feature extraction using BOVW to "describe" mitosis to our classifiers.  
  
### Stage 4: Training, Testing and Validation
Results obtained from predictions of each model are recorded in the results folder.
  