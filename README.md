# 🌊 Bangladesh Flood Risk Checker

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Gradio](https://img.shields.io/badge/Gradio-Live-orange)
![Hugging Face](https://img.shields.io/badge/HuggingFace-Deployed-yellow)
![Districts](https://img.shields.io/badge/Districts-64-green)
![Status](https://img.shields.io/badge/Status-Live-brightgreen)

## 📌 Overview

A live AI-powered web app that predicts flood risk for all
64 districts of Bangladesh using real satellite data.

**Live Demo:** [Try the Flood Risk Checker App](https://huggingface.co/spaces/abusufian-dev/bangladesh-flood-risk-checker)

---

## 🔬 How It Works

1. User selects a district from dropdown
2. App checks pre-processed satellite data
3. Risk score (0-100) is calculated
4. Report shows risk level + advice

---

## 📊 Risk Categories

| Level | Score | Meaning |
|---|---|---|
| 🔴 HIGH RISK | 70-100 | Immediate precaution needed |
| 🟡 MEDIUM RISK | 40-69 | Stay alert and monitor |
| 🟢 LOW RISK | 0-39 | Relatively safe zone |

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Google Earth Engine | Sentinel-1 SAR + SRTM data |
| Python 3.12 | Data processing |
| Gradio | Web app interface |
| Hugging Face Spaces | Free deployment |
| scikit-learn | Risk scoring model |

---

## 📂 Project Structure
```
bangladesh-flood-risk-checker/
│
├── app.py                    # Main Gradio app
├── requirements.txt          # Dependencies
└── README.md
```

## 🚀 Run Locally
```bash
pip install gradio pandas
python app.py
```

---

## 👨‍🔬 Researcher

**Abu Sufian**
Class 11 | Tongi Govt. College, Gazipur, Bangladesh
Focus: AI Engineering & Environmental Research
GitHub: [@abusufian-dev](https://github.com/abusufian-dev)
HuggingFace: [@abusufian-dev](https://huggingface.co/abusufian-dev)

---

## 🎯 Research Portfolio

| # | Project | Status |
|---|---|---|
| 1 | Water Quality ML | ✅ Done |
| 2 | Remote Sensing & AI | ✅ Done |
| 3 | Flood-Prone Zone Prediction | ✅ Done |
| 4 | Flood Risk Checker (This) | ✅ Live |
| 5 | Kaggle Competition | 🔜 Next |
