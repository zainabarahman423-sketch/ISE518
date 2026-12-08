# Failure Prediction for Rolling Bearings in Machinery

Course project notebook that classifies the condition of a rolling bearing (**Normal**, **Inner race fault**, **Ball fault** or **Outer race fault**) from short vibration windows, using the CWRU Bearing Data Center data. It covers the problem statement, literature review, a P-diagram, data loading and quality checks, signal segmentation and feature extraction, exploratory data analysis, a Random Forest and a Support Vector Machine (SVM) with hyperparameter tuning, test evaluation, robustness checks (unseen motor load, fault diameter), a `diagnose()` function, discussion and recommendations.

## **Group 4**

## **Team members:** *(Sayed Ali, Wejdan Al-Waked, Zainab Ali)*

**Course:** ISE 518

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zainabarahman423-sketch/ISE518/blob/main/ISE_518_Final_Project.ipynb)

---

## Repository structure

```
.
├── ISE_518_Final_Project.ipynb   # the full project notebook
├── cwru_windows_clean.csv        # cleaned feature table (one row per 0.1 s window)
└── README.md                     # this file
```

## Data

No setup is needed. The notebook downloads the raw recordings straight from the public CWRU website. It does not use Google Drive, file uploads or any login.

- **Original data:** 40 MATLAB `.mat` recordings (48 kHz, drive-end and fan-end accelerometers) from the [CWRU Bearing Data Center](https://engineering.case.edu/bearingdatacenter). Each file is read from:

  ```python
  BASE_URL = "https://engineering.case.edu/sites/default/files/{}.mat"
  ```

  The loader retries interrupted downloads and keeps a local copy in `cwru_data/`, so re-running the notebook does not download the files again.

- **Cleaned data:** [`cwru_windows_clean.csv`](cwru_windows_clean.csv), 3,473 windows of 0.1 s with the recording, window index, condition, fault diameter, load, speed and ten vibration features (RMS, peak, crest factor, kurtosis and skewness for each sensor). Section 3.3.7 of the notebook produces this file and Section 4.1 (modelling) reloads it, falling back to the public copy below if the local file is not there. The raw file is also available at:

  ```
  https://raw.githubusercontent.com/zainabarahman423-sketch/ISE518/main/cwru_windows_clean.csv
  ```

## How to run

1. Open the notebook in Google Colab, either with the badge above or via *File → Open notebook → GitHub*.
2. *Runtime → Run all*. A standard CPU runtime is enough; no GPU is needed.

The notebook uses `numpy`, `pandas`, `scipy`, `matplotlib`, `seaborn` and `scikit-learn`. They are all preinstalled on Colab, so nothing needs to be installed.

**Runtime:** most of the time goes to downloading the 40 recordings from the CWRU website on the first run; after that the analysis and model training take a few minutes on a standard Colab CPU. If the CWRU site is slow, the loader retries each file automatically.

**Reproducibility:** a fixed random seed (`RANDOM_SEED = 42`) is used for the models and the tuning. The data split is deterministic (time order within each recording). scikit-learn versions can differ slightly between Colab updates, so the last decimal of some results may change between runs.

## Notebook outline

| Section | Content |
|---|---|
| Abstract | Summary of the problem, methods and results |
| 1 | Introduction: rolling bearings, failure modes and vibration monitoring |
| 2 | Literature review: failure mechanisms, vibration-based diagnosis, deep learning, ML classifiers, research gap |
| 3.1 | Research methodology design and P-diagram |
| 3.2 | Data sources and dataset description |
| 3.3 | Data preparation and EDA: loading, cleaning and quality checks, segmentation and feature extraction, univariate and multivariate analysis, visualisation, final processed dataset |
| 3.4–3.6 | Random Forest, SVM and evaluation metrics |
| 4.1–4.2 | Python implementation and experimental set-up: 70 / 10 / 20 time-ordered split, hyperparameter grids, baselines |
| 4.3 | Results: overall performance, per-condition scores, confusion matrices, error analysis, permutation importance, unseen motor load, fault diameter |
| 4.4 | Bearing fault diagnosis with `diagnose()` |
| 5 | Discussion and contribution |
| 6 | Conclusion and recommendations |
| 7 | The use of AI |
| References | Cited sources |

## Main results

On the 640 test windows of the within-recording test, the **Random Forest** reached **95.0 % accuracy** (macro F1 0.958) and the **SVM** 93.3 % (macro F1 0.942), far above the two baselines. Most errors are confusions between ball and outer race faults. When a whole motor load is held out, macro F1 falls to 0.790 (Random Forest) and 0.748 (SVM). See Sections 4.2–4.3 for the caveats of the split.

## Data source and attribution

- Case Western Reserve University, *Bearing Data Center*, https://engineering.case.edu/bearingdatacenter
- W. A. Smith and R. B. Randall, "Rolling element bearing diagnostics using the Case Western Reserve University data: A benchmark study," *Mechanical Systems and Signal Processing*, vol. 64–65, pp. 100–131, 2015.

The data is public experimental data. No private or employer data is used.

## AI use

Generative AI (Claude, Anthropic) was used during this project to help write code, analyse and debug the data, and revise the notebook text. Section 7 of the notebook describes in detail where it was used and how its output was checked. The group reviewed the material and is responsible for the final content and results.
