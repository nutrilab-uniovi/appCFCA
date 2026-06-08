# eCFCA
## Overview

**eCFCA** is an open-source web application designed to administer a structured food frequency 
questionnaire in epidemiological research settings. It captures dietary intake over the 
**preceding seven days** across food groups, portion sizes, and preparation methods, and stores 
responses in a structured format ready for downstream nutritional analysis.

The questionnaire is based on the PANCAKE methodology (Ocké et al., 2012)<sup>1</sup> and adapted 
for use in adult European populations in the context of diet–cancer research.

> <sup>1</sup> Ocké M, de Boer E, Brants H, van der Laan J, Niekerk M, van Rossum C, Temme L, et al. 
> PANCAKE – Pilot study for the Assessment of Nutrient intake and food Consumption Among Kids 
> in Europe. *EFSA Supporting Publications* 2012; 9(9):EN-339.

---

## Objective

**eCFCA** aims to provide a lightweight, deployable tool for standardized dietary data 
collection in epidemiological studies. Specifically, the application is designed to:

- **Standardize** the administration of the adapted PANCAKE questionnaire through a consistent 
web-based interface
- **Capture** dietary intake over the last seven days, including food preparation methods 
relevant to the formation of cooking-derived compounds
- **Automate** the structured storage of raw responses, eliminating manual data entry and 
transcription errors
- **Produce** analysis-ready datasets compatible with standard nutritional analysis workflows

---

## What eCFCA collects

- **Sociodemographic variables**: age, sex, weight, height, BMI (auto-calculated), educational 
level, physical activity
- **Dietary intake**: consumption frequency and portion size over the **last 7 days** for food 
items organized into categories (dairy, cereals, fruits, vegetables, meat, fish, legumes, fats, 
beverages, snacks)
- **Cooking methods**: preparation techniques associated with the formation of heat-induced 
dietary compounds
- **Frequency scale**: 7-point scale ranging from never to ≥2 times/day
- **Portion size**: standardized reference portions per food item

---

## How it works

Data submission follows a two-step process:

1. The participant completes the questionnaire through the web interface
2. On submission, responses are sent to a Google Apps Script endpoint, which appends a 
structured row to a Google Sheets spreadsheet using a fixed-header column mapping

---

## Access

The application is publicly available at: https://appffq-o83y.vercel.app/

---

## Technology

| Component | Stack |
|---|---|
| Frontend | React 18 |
| Data storage | Google Sheets |
| Backend integration | Google Apps Script (Web App endpoint) |
| Deployment | Vercel |

---

## License

eCFCA is distributed under a **Creative Commons Attribution-NonCommercial 4.0 International 
License (CC BY-NC 4.0)**. Reproduction in whole or in part without express authorization is 
prohibited.

[![CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

Full license text: [CC BY-NC 4.0 Legal Code](https://creativecommons.org/licenses/by-nc/4.0/legalcode)

---

## Citation

If you use eCFCA in your research, please cite:

> Zapico A, Gil-Matos M, González S. (Universidad de Oviedo - Grupo DIMISA-ISPA).
> *eCFCA — Web-based food frequency questionnaire application*.
> Available at: https://github.com/nutrilab-uniovi

---

## Contact

Sonia González Solares
soniagsolares@uniovi.es

[https://github.com/nutrilab-uniovi](https://github.com/nutrilab-uniovi)
