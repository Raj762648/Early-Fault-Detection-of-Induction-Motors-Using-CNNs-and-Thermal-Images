# Early Fault Detection of Induction Motors Using CNNs and Thermal Images

## Project Overview
This project focuses on **thermal image–based condition monitoring of induction motors** using **Convolutional Neural Networks (CNNs)**.  
The goal is to enable **early fault detection** and support **predictive maintenance** by identifying abnormal thermal patterns before severe motor failure occurs.

Thermal imaging is a non-contact and effective method for monitoring motor health, and CNNs are well-suited for extracting spatial features from such images.

---

## Objectives
- Detect early-stage faults in induction motors using thermal images  
- Classify motor conditions into predefined health states  
- Support predictive maintenance and reduce unexpected downtime  
- Apply deep learning techniques for automated fault detection  

---

## Model Approach
- Input: Thermal images of induction motors  
- Model: Convolutional Neural Network (CNN)  
- Output: Motor condition class  
- Training Strategy:
  - Image preprocessing and normalization
  - CNN-based feature extraction
  - Multi-class classification

---

## Dataset Description
The dataset consists of **thermal images of induction motors** captured under different operating conditions.

---

## Sample Thermal Images

### 🔹 Class 1: Healthy
![**Healthy**](images/Healthy.bmp)
---

### 🔹 Class 2: Warning
![**Warning**](images/Warning.bmp)
---

### 🔹 Class 3: Critical
![**Critical**](images/Critical.bmp)
---

> Each class represents a different thermal behavior of the motor.