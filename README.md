---
title: Fake Job Detector
emoji: 🕵️
colorFrom: blue
colorTo: red
sdk: gradio
sdk_version: 5.0.0
app_file: app.py
pinned: false
---

# Explainable Fake Job Detector

A DistilBERT-based classifier that flags fraudulent job postings, with LIME
word-level explanations for each prediction.

Paste a job description into the textbox to get a Real/Fake prediction with
a confidence score and a visualization of which words influenced the result.

## Links

- **Repo:** [github.com/geekskand/mymlscrapbook](https://github.com/geekskand/mymlscrapbook)
- **Training notebook (Colab):** [fake_job_detection_final.ipynb](https://colab.research.google.com/github/geekskand/mymlscrapbook/blob/main/fake_job_detection_final.ipynb)
