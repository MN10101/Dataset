# Diseases and Symptoms Dataset

A large-scale symptom–disease dataset designed for machine learning, predictive modeling, and educational use in medical AI research.

## Author
**Mahmoud Najmeh**  
<img src="https://avatars.githubusercontent.com/u/78208459?u=c3f9c7d6b49fc9726c5ea8bce260656bcb9654b3&v=4" width="200px" style="border-radius: 50%;">

## Overview

- **File**: `Diseases_and_Symptoms.csv`
- **Samples**: ~50,001 rows (diseases)
- **Features**: 377 binary symptom indicators
- **Labels**: 50,001 disease classes
- **Format**: CSV (tabular)

Each row represents a disease, while each column corresponds to a symptom. The values are binary (`0` = symptom absent, `1` = symptom present).

Example diseases include **Malaria**, **Zika Virus**, **Mumps**, and **Chickenpox**.

---

## Applications

- Disease prediction systems  
- Symptom checkers and diagnostic support tools  
- Educational tools in health informatics  
- Training machine learning models (classification, clustering, neural networks)  

---

## Limitations

- **Research and educational use only**: Not suitable for clinical decision-making without medical validation.  
- **Symptom overlap**: Many diseases share symptoms, which can reduce diagnostic specificity.  
- **No patient-specific context**: Dataset does not include demographic or environmental factors.  

---

## Getting Started

Clone the repository:

```bash
git clone https://github.com/MN10101/Dataset
cd Dataset
