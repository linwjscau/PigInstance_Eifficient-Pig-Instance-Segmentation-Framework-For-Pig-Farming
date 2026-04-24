# PigInstance: An Efficient Pig Instance Segmentation Framework for Intelligent Pig Farming

[![Paper](https://img.shields.io/badge/Paper-Computers_and_Electronics_in_Agriculture-blue)](https://doi.org/10.1016/j.compag.2026.111661)
[![License](https://img.shields.io/badge/Dataset_License-Restricted-red)](#-dataset-access--license-agreement)

This is the official repository for the paper **"PigInstance: An efficient Pig Instance segmentation framework for intelligent pig farming"**, published in *Computers and Electronics in Agriculture*.

---

## 📸 Framework Overview

<img src="pipeline.png" alt="Framework Overview" style="width: 90%; display: block; margin: 0 auto;">

**PigInstance** is a novel, training-efficient framework designed to adapt large-scale foundation models (e.g., SAM) for specialized amodal instance segmentation in dense pig farming environments. 

### ✨ Highlights
- Investigates the adaptation of foundation vision models for Precision Livestock Farming.
- We propose **PigInstance**, an efficient framework for pig instance segmentation.
- Integrates a lightweight adapter and a post-processing step to achieve state-of-the-art pig instance segmentation performance.

---

## 📊 PigInstance Dataset

The PigInstance dataset is a multi-source benchmark for pig instance segmentation. It covers diverse growth stages, varying densities, and challenging real-world conditions (e.g., severe overlaps and occlusions).

In addition to our custom-collected data, we have annotated instance segmentation masks for subsets of two highly valuable open-source datasets. With the generous permission of the original authors, we are co-releasing these annotations alongside our data in this repository. We sincerely thank the original teams for their significant contributions to Precision Livestock Farming (PLF).

**⚠️ Important:** If your research utilizes the relevant portions of these public datasets, you are strictly required to cite their original works listed below:

#### 1. Edinburgh Pig Behaviour Video Dataset
*   **Original Project Page**: [Edinburgh Pig Data Homepage](https://homepages.inf.ed.ac.uk/rbf/PIGDATA/)
*   **Citation**: 
    > Bergamini, L., Pini, S., Simoni, A., Vezzani, R., Calderara, S., D’Eath, R., Fisher, R., 2021. **Extracting accurate long-term behavior changes from a large pig dataset.** In: *Proceedings of the International Conference on Computer Vision Theory and Applications (VISIGRAPP)*. pp. 1–12. [DOI: 10.5220/0010288405240533](http://dx.doi.org/10.5220/0010288405240533)

#### 2. Futterkamp Dataset
*   **Citation**:
    > Wutke, M., Heinrich, F., Das, P., Lange, A., Gentz, M., Traulsen, I., Warns, F., Schmitt, A., Gültas, M., 2021. **Detecting Animal Contacts—A Deep Learning-Based Pig Detection and Tracking Approach for the Quantification of Social Contacts.** *Sensors* 21 (22), 7512. [DOI: 10.3390/s21227512](http://dx.doi.org/10.3390/s21227512)

### 🔓 Dataset Access & License Agreement

To protect individual research rights and ensure ethical data use, the dataset link is password-protected. Please follow these steps to obtain access:

1. **Download the Agreement**: Download the [PigInstance Dataset License Agreement](./PIGINSTANCE_DATASET_AGREEMENT.pdf)  from this repository.
2. **Sign & Email**: Print and sign the agreement, then email a scanned copy (PDF or image) to **wekalin@163.com**.
3. **Receive Access**: Once verified, we will reply with the dataset download link and the required access password.


---


## ✒️ Citation

If you find our framework or dataset useful for your research, please cite our paper:

**Standard Citation:**
> Weijia Lin, Xinyuan He, Ziwei Li, Enli Lyu, Yanhua Liu, Zhixiong Zeng, Junduan Huang. "**PigInstance: An efficient Pig Instance segmentation framework for intelligent pig farming**". *Computers and Electronics in Agriculture*, Volume 247, June 2026, 111661. [https://doi.org/10.1016/j.compag.2026.111661](https://doi.org/10.1016/j.compag.2026.111661)

**BibTeX:**
```bibtex
@article{LIN2026111661,
  title = {PigInstance: An efficient Pig Instance segmentation framework for intelligent pig farming},
  journal = {Computers and Electronics in Agriculture},
  volume = {247},
  pages = {111661},
  year = {2026},
  issn = {0168-1699},
  doi = {https://doi.org/10.1016/j.compag.2026.111661},
  author = {Weijia Lin, Xinyuan He, Ziwei Li, Enli Lyu, Yanhua Liu,  Zhixiong Zeng and Junduan Huang}
}
