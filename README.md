# **Comparing Linear Regression Model _vs._ Multi-Layer Perceptron Neural Network when predicting Babies' Birth Weights.** 
Course: Wheaton College, Massachusetts COMP 255 (Artificial Intelligence) - Final Project

Dataset: The Child Health and Development Studies from 1960-1967 among women in the Kaiser Foundation Health in the San Fransisco East Bay Area (`babydata_output.csv`)

Programmer: Kathleen de la Pena

## **File Overview**
(`babydata_output.csv`) - CSV file containing 1236 observations of pregnancies among women in the San Fransisco East Bay Area from 1960-1967. Contains 8 columns, with 'case' being used to specify specific observation

(`BabyWeightmodels.ipynb`) - Jupyter Notebook going over how each model was built, and how comparison was conducted

## **Overview of Project**
I originally used this dataset in a different class (MAT251 - Methods of Data Analysis) for a project using RStudio and the R programming language to identify a best-fit linear regression model from scratch. It contains **1,236 observations** with **8 columns** (case, bwt, gestation, parity, age, weight, height and smoke) This project applies multiple Python libraries such as **Pandas, PyTorch, and SciKit-Learn** to build a Linear Regression Model and Multi-Layer Perceptron Neural Network Model to ultimately compare which is the best at predicting babies' birth weight. 

## **How to Run**
* Ensure every cell in `BabyWeightmodels.ipynb` is ran, especially the cell listed under Step 0. This includes all imports necessary to run later steps. Every cell needs to be ran in order it appears (i.e. Step 0 must be run before Step 1, and so on), so that the training/testing groups from Step 2 are created.
