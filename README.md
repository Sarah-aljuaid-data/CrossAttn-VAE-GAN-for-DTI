# CrossAttn-VAE-GAN: Cross-Modal Learning for Generalizable and Interpretable Drug–Target Interaction Prediction

This repository contains the implementation of CrossAttn-VAE-GAN, a multimodal deep learning framework for Drug-Target Interaction (DTI) prediction.

### Overview

The proposed framework integrates:

* ChemBERTa for drug representation learning from SMILES sequences.
* ESM-2 and GraphBERT for protein representation learning.
* Cross-Attention mechanism for multimodal feature fusion.
* Variational Autoencoder (VAE) for latent representation learning.
* Generative Adversarial Network (GAN) for adversarial regularisation of fused drug–protein representations.
*Cosine-based classifier for binary DTI prediction.

### Datasets

Experiments were conducted on:

* BIOSNAP
* DAVIS
* BindingDB

### Repository Structure

* biosnap_py.py : BIOSNAP experiment.
* davis_py.py : DAVIS experiment.
* bindingdb_py.py : BindingDB experiment.
  
*Additional Experiments and Analyses: Contains the additional DAVIS experiments, component ablations, fusion comparisons, threshold evaluation, BindingDB interpretability analysis, shared utilities, and experimental results.
### Requirements

Python 3.10+

Main libraries:

* PyTorch
* Transformers
* Scikit-learn
* NumPy
* Pandas

### Results
*The framework was evaluated on BIOSNAP, DAVIS, and BindingDB. Cold-start evaluations covered unseen drugs and unseen proteins on BIOSNAP, with additional DAVIS experiments that also held out both drugs and proteins.
### Author

Sara Aljuaid and Ohood Althobaiti (IEEE member)
### Citation

If you use this repository, please cite the corresponding thesis or publication.
