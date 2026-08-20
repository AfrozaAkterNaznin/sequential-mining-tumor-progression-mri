# Sequential Mining Approach for Tumor Progression Analysis Using MRI Sequences

A hybrid CNNâ€“Sequential Pattern Mining framework for MRI-based tumor progression analysis, symbolic representation, pattern discovery, prediction, and longitudinal visualization.

## Overview

Tumor progression is a temporal process, yet many conventional medical image analysis approaches focus primarily on individual MRI scans and high-dimensional numerical representations.

This research investigates a hybrid framework that combines deep CNN-based feature extraction with symbolic representation and Sequential Pattern Mining (SPM) to analyze MRI-derived patterns associated with tumor progression.

The framework integrates:

- Deep feature extraction from MRI scans using pretrained CNN models
- Feature normalization
- Symbolic transformation into Low, Medium, and High states
- Sequential Pattern Mining for recurring pattern discovery
- Pattern-based classification using Random Forest
- Longitudinal disease progression analysis and visualization
- Comparative analysis across multiple MRI datasets

The research evaluates the framework using three medical imaging datasets:

- LUMIERE
- BraTS2021
- CirrMRI600plus

The implementation is provided through Jupyter Notebooks together with the derived experimental results.

---

## Research Objective

### General Objective

To develop, design, and implement a multi-dataset framework for tumor progression visualization and prediction using CNN-based feature extraction and Sequential Pattern Mining on MRI scan sequences.

### Specific Objectives

- Extract high-dimensional deep features from MRI scans using pretrained CNN models.
- Normalize continuous CNN-derived feature representations.
- Discretize numerical features into symbolic Low, Medium, and High states.
- Construct symbolic representations suitable for sequential analysis.
- Apply Sequential Pattern Mining to discover frequent patterns.
- Investigate pattern-based prediction of tumor progression using machine learning.
- Track tumor development over time through longitudinal MRI analysis.
- Perform comparative analysis across multiple medical imaging datasets.

---

## Research Motivation

The research addresses several limitations in conventional MRI-based tumor analysis:

- CNN-based approaches may focus on individual timepoints without explicitly representing progression.
- High-dimensional deep features are difficult to interpret directly.
- Sequential Pattern Mining has comparatively limited exploration in combination with CNN-derived medical imaging features.
- High predictive performance alone does not provide an intuitive representation of disease progression.
- Longitudinal visualization can provide an additional perspective for understanding tumor evolution over time.

The proposed framework therefore combines spatial representation learning with symbolic and sequential analysis to make MRI-derived patterns more interpretable.

---

## Methodology

The overall research workflow consists of the following stages:

MRI Datasets
â†’ Data Preprocessing
â†’ CNN Feature Extraction
â†’ Feature Normalization
â†’ Symbolic Discretization
â†’ Sequential Pattern Mining
â†’ Pattern Analysis
â†’ Classification
â†’ Longitudinal Progression Visualization

### 1. CNN-Based Feature Extraction

Pretrained CNN models are used as fixed feature extractors rather than as end-to-end classifiers.

A ResNet-based architecture is used to extract compact deep representations from multimodal MRI data.

The resulting feature dimensions are:

| Dataset | MRI Modalities | Feature Dimension |
|---|---:|---:|
| LUMIERE | Multimodal | 2,048 |
| BraTS2021 | Multimodal | 2,048 |
| CirrMRI600plus | Fewer available modalities | 1,024 |

The feature extraction experiments were performed using CPU-based computation to support reproducibility under resource-constrained experimental conditions.

---

### 2. Feature Normalization

The extracted numerical feature vectors are normalized using Min-Max scaling.

The normalized representation places feature values within the range [0, 1], reducing differences in numerical scale before symbolic transformation and sequential analysis.

---

### 3. Symbolic Discretization

The normalized numerical representations are converted into three symbolic states:

| Symbol | State |
|---|---|
| L | Low |
| M | Medium |
| H | High |

The discretization is based on tertile/percentile-based thresholds.

This transformation converts continuous numerical representations into symbolic sequences that are easier to analyze through sequential pattern mining.

Conceptually:

Numerical Features
â†’ Normalization
â†’ Percentile Thresholds
â†’ L / M / H Symbolic Representation

The symbolic representation provides an interpretable intermediate layer between deep feature extraction and sequential pattern analysis.

---

### 4. Sequential Pattern Mining

Sequential Pattern Mining is applied to the symbolic representations to identify recurring patterns.

A sliding-window approach is used to extract subsequences with lengths:

- 2
- 3
- 4
- 5

The most significant frequent patterns are retained, with the experimental pipeline maintaining the top 200 patterns for downstream analysis.

The resulting pattern representations are stored in the dataset-specific result directories.

The SPM stage is intended to reveal recurring symbolic configurations that may represent stable, changing, or progression-related feature behaviour.

---

### 5. Pattern-Based Classification

The mined pattern representations are used in a Random Forest classification experiment.

Random Forest was selected because of its suitability for high-dimensional feature spaces and its relatively interpretable decision structure.

Five-fold cross-validation is used in the reported classification evaluation.

The classification results are provided in the overall results directory.

The classification experiment is part of the research evaluation and should not be interpreted as a clinically validated diagnostic system.

---

### 6. Longitudinal Disease Progression Analysis

A dedicated analysis is performed for longitudinal MRI observations, particularly using the LUMIERE dataset.

The longitudinal component focuses on changes between successive MRI observations and provides progression measurements and visualization of representative patient trajectories.

This component complements the symbolic pattern-mining workflow by providing a direct visualization-oriented analysis of disease development over time.

---

## Datasets

### LUMIERE

LUMIERE is the primary longitudinal dataset used in this research for tumor progression analysis.

The thesis reports:

- 91 glioblastoma patients
- 638 longitudinal sessions
- 2,487 MRI scans

Its longitudinal structure makes it particularly relevant for analyzing tumor development across multiple timepoints.

---

### BraTS2021

BraTS2021 is used as a benchmark brain-tumor MRI dataset.

It provides multimodal MRI information for evaluating the feature extraction, symbolic transformation, and sequential pattern mining workflow in a benchmark setting.

---

### CirrMRI600plus

CirrMRI600plus is used to evaluate the framework on a different medical imaging domain.

Because the available MRI modalities differ from the brain-tumor datasets, the resulting CNN representation is smaller at 1,024 dimensions.

This provides an additional cross-domain evaluation of the proposed feature-to-symbolic-to-pattern workflow.

---

## Experimental Results

The reported classification results are:

| Dataset | Cross-Validation Accuracy | Standard Deviation |
|---|---:|---:|
| LUMIERE | 1.000 | 0.000 |
| BraTS2021 | 0.996 | 0.005 |
| CirrMRI600plus | 0.970 | 0.027 |

The sequential pattern analysis retains 200 patterns for each dataset.

Pattern statistics and derived representations are included in the `results/` directory.

The reported results demonstrate the applicability of the proposed hybrid representation and pattern-mining workflow across multiple medical imaging datasets.

---

## Repository Structure

- `README.md` â€” Project overview, methodology, results, and usage information
- `LICENSE` â€” MIT License
- `CITATION.cff` â€” Citation metadata
- `requirements.txt` â€” Python dependencies
- `.gitignore` â€” Files and directories excluded from version control
- `data/` â€” Dataset information and instructions; raw medical datasets are not included
- `figures/` â€” Selected research figures and visualizations
- `notebooks/` â€” Research implementation notebooks
- `results/` â€” Derived feature representations, symbolic representations, patterns, and evaluation summaries

### Notebooks

- `LUMIERE_Feature_Extraction_and_SPM.ipynb`
  - LUMIERE feature extraction
  - Feature normalization
  - Symbolic transformation
  - Sequential Pattern Mining

- `BraTS2021_Feature_Extraction_and_SPM.ipynb`
  - BraTS2021 feature extraction
  - Feature normalization
  - Symbolic transformation
  - Sequential Pattern Mining

- `CirrMRI600plus_Feature_Extraction_and_SPM.ipynb`
  - CirrMRI600plus feature extraction
  - Feature normalization
  - Symbolic transformation
  - Sequential Pattern Mining

- `Disease_Progression_Visualization.ipynb`
  - Longitudinal progression analysis
  - Progression measurement
  - Representative patient visualization

- `Result_Comparison_and_Analysis.ipynb`
  - Pattern comparison
  - Classification experiment
  - Cross-validation
  - Accuracy analysis
  - Comparative evaluation

---

## Results Structure

### LUMIERE

- `features.csv`
- `features_normalized.csv`
- `features_symbolic.csv`
- `patterns.csv`
- `lumiere_pattern_summary.csv`

### BraTS2021

- `features_brats.csv`
- `features_normalized_brats.csv`
- `features_symbolic_brats.csv`
- `patterns_brats.csv`
- `brats_pattern_summary.csv`

### CirrMRI600plus

- `features_cirr.csv`
- `features_normalized_cirr.csv`
- `features_symbolic_cirr.csv`
- `patterns_cirr.csv`
- `cirr_pattern_summary.csv`

### Overall

- `accuracy_summary.csv`
- `pattern_metrics.csv`

---

## Repository Workflow

The notebooks follow a dataset-specific processing workflow:

MRI Data
â†’ CNN Feature Extraction
â†’ Numerical Feature Representation
â†’ Normalization
â†’ Symbolic Encoding
â†’ Sequential Pattern Mining
â†’ Pattern Results

The longitudinal analysis is handled separately:

Longitudinal MRI Observations
â†’ Consecutive Scan Analysis
â†’ Progression Measurement
â†’ Disease Progression Visualization

The comparative analysis notebook then consolidates the experimental outputs for evaluation.

---

## Reproducibility

The implementation was developed using Python and Jupyter Notebook.

The repository includes:

- Research notebooks
- Python dependency specification
- Derived feature representations
- Normalized feature representations
- Symbolic representations
- Sequential pattern results
- Evaluation summaries

Install the required dependencies using:

    pip install -r requirements.txt

Then execute the notebooks in the following general order:

1. LUMIERE, BraTS2021, and CirrMRI600plus feature extraction and SPM notebooks
2. Disease progression visualization
3. Result comparison and analysis

---

## Dataset Availability

The original MRI datasets are intentionally excluded from this repository.

The datasets used in the research were obtained separately and are not redistributed here because of their size and applicable access, distribution, and usage conditions.

Users wishing to reproduce the experiments should obtain the required datasets from their respective official sources and comply with all applicable dataset terms and conditions.

No raw medical imaging data are stored in this repository.

---

## Limitations

The research has several limitations:

- The strongest longitudinal component is centered on the LUMIERE dataset.
- BraTS2021 and CirrMRI600plus are not equivalent longitudinal datasets and therefore provide a different type of evaluation.
- Fixed symbolic discretization thresholds may not be optimal for every dataset.
- The progression visualization represents selected longitudinal observations rather than a complete clinical visualization system.
- The classification experiment is an academic evaluation and is not a clinically validated diagnostic model.
- Clinical validation with medical professionals and prospective patient data remains necessary before any real-world clinical deployment.

---

## Future Work

Potential future directions include:

- Adaptive and data-driven symbolic discretization.
- More advanced temporal modelling techniques.
- Larger longitudinal MRI datasets.
- More clinically grounded progression labels.
- Stronger temporal learning architectures.
- More comprehensive clinical validation.
- Improved multimodal longitudinal analysis.
- More detailed visualization of tumor evolution over time.
- Extension of Sequential Pattern Mining to richer temporal representations.

---

## Research Contribution

The central contribution of this work is the investigation of a hybrid framework that combines deep spatial feature extraction with symbolic and sequential analysis.

The framework can be summarized as:

CNN Feature Extraction
+
Symbolic Representation
+
Sequential Pattern Mining
+
Pattern-Based Classification
+
Longitudinal Progression Visualization

The CNN component captures high-level spatial representations from MRI data.

The symbolic component converts numerical representations into interpretable Low, Medium, and High states.

The Sequential Pattern Mining component identifies recurring symbolic configurations.

The classification component evaluates the usefulness of the resulting representations.

The longitudinal visualization component provides an additional perspective for examining tumor behaviour across time.

Together, these components provide a research framework for connecting deep feature representations with interpretable sequential analysis.

---

## Thesis

This repository contains the implementation and derived experimental results associated with the thesis:

**Sequential Mining Approach for Tumor Progression Analysis Using MRI Sequences**

The complete thesis document is maintained separately from this repository.

---

## Authors

- **Afroza Akter Naznin**
- **Sagufta Jannat**
- **Shahanaj Akter**

---

## Citation

If you use this repository or build upon this research, please cite the associated work.

Citation metadata is provided in:

`CITATION.cff`

---

## License

This repository is released under the MIT License.

See `LICENSE` for the complete license text.

The MIT License applies to the original repository materials. Third-party datasets are not covered by this repository license and remain subject to their respective terms and conditions.

---

## Disclaimer

This repository is an academic research project.

The models, symbolic patterns, progression analyses, and reported experimental results are provided for research and educational purposes. They should not be interpreted as a clinically validated diagnostic or treatment system.
