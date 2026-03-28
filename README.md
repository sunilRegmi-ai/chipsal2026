# CHiPSAL 2026: Multimodal Hate and Sentiment Understanding in Low-Resource Memes

This repository contains the system for our submission to the **CHiPSAL 2026 Shared Task on Multimodal Hate and Sentiment Understanding in Low-Resource Memes**.

## 📌 Overview

The increased sharing of memes on social media creates serious challenges for automated moderation, especially in low-resource and code-mixed languages such as Nepali. This project presents a multimodal approach to tackle these challenges by effectively combining visual and linguistic information extracted from memes.

Our system was developed as part of a shared task under strict evaluation constraints where test labels were not publicly available.

## 🏗️ Architecture

We propose a **late-fusion hybrid architecture** designed to capture both visual and text characteristics. The system combines:
- **Vision:** OpenAI's Vision Transformer (CLIP ViT-B/32)
- **Text:** A domain-specific Nepali language model (NepBERTa)

## 📊 Data Strategy & Optimization

To address inherent data scarcity in low-resource contexts, our framework introduces:
- A cross-task label mapping and data augmentation strategy bridging the hate speech and sentiment datasets.
- Controlled hyperparameter settings and balanced loss optimization to enhance system robustness.

## 🏆 Results

Our framework achieved the following scores on the official CodaBench evaluation, demonstrating the effectiveness of the proposed multimodal approach:

| Task | Description | Macro F1 Score |
| :--- | :--- | :--- |
| **Subtask A** | Hate Speech Detection | **0.8052** |
| **Subtask B** | Sentiment Analysis | **0.6881** |

## 🚀 Code and Models

> **Note:** The source code, evaluation scripts, and pre-trained models will be published in this repository immediately following our paper's publication.

Stay tuned for updates!
