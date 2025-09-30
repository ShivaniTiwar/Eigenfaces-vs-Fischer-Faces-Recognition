Eigenfaces vs Fisherfaces Recognition
Abstract

This project implements face recognition algorithms using two classic approaches: Eigenfaces (PCA) and Fisherfaces (LDA/FLD). The goal is to analyze performance under challenging conditions such as lighting variation and facial expression changes.

Eigenfaces reduce dimensionality by capturing directions of maximum variance, but they often preserve unwanted variations due to illumination. Fisherfaces, on the other hand, maximize the between-class variance while minimizing within-class variance, making them more robust for classification.

Experimental results show that Fisherfaces consistently outperform Eigenfaces, achieving ~5% higher recognition accuracy on test datasets (Yale & Harvard Face Databases).

Tech Stack

Languages: Python

Libraries/Frameworks: NumPy, OpenCV, scikit-learn, Matplotlib

Concepts: PCA (Principal Component Analysis), LDA/FLD (Linear Discriminant Analysis), Dimensionality Reduction, Pattern Recognition

Key Features

Implementation of Eigenfaces (PCA-based) face recognition

Implementation of Fisherfaces (FLD-based) face recognition

Comparison of recognition accuracy under lighting and expression variations

Visualization of eigenfaces and discriminant subspaces

Results

Eigenfaces: Fast, compact representation, but sensitive to lighting changes.

Fisherfaces: More computationally expensive but better discrimination, robust to illumination and expression.
