# Visualizing fMRI data: Schizophrenia

Author: Paula Eliza Cera

Date of completition: 19.12.2026

Imaging data acquired through: https://neurosynth.org/analyses/terms/schizophrenia/

# Abstract

This project entailed visualising data acquired through Neurosynth - an open-source platform for synthesising imaging data across studies. The main objective was to create a snapshot of brain activity of a distinct psychological concept (here, schizophrenia) and utilise novel Python tools to depict it. Additionally, data were extracted from the functional image and used to portray the relationship between Z-scores and voxel frequency in a histogram.

# Table of Contents
- README.md: a markdown file that entails the description of the project, sources and packages used
- mritaskcera.ipynb: a Jupiter Notebook where the task was executed. It entails the code and figures.
- fmri_image.png: the image file of the fMRI snapshot
- graph.png: the image file of the histogram
- anatomical.nii: a NIfTI file that entails the structural depiction of the brain, used as the background image
- schizophrenia.nii: a NIfTI file that entails the functional depiction of the snapshot of brain activity correspondent to schizphrenia

# Packages and package managers
- numpy
- pandas
- matplotlib.pyplot
- nilearn
- os
- glob
- nibabel
