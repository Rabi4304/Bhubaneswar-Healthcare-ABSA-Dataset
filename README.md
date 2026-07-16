# Bhubaneswar Healthcare ABSA Dataset

This repository hosts the hyper-localized, anonymized text corpus containing **30,774 independent patient reviews** systematically collected across **76 multi-tier hospital facilities** in the Bhubaneswar municipal region. This dataset accompanies the manuscript: 

> **Deconstructing the Clinical Black-Box: A Triple-Layered Explainable Multi-Family Hybrid and Transformer Architecture for Post-Hoc Aspect-Level Patient Sentiment Intelligence in Bhubaneswar Healthcare Systems**

## 📊 Dataset Specifications
* **Total Records:** 30,774 reviews
* **Source Scope:** 76 active hospital networks in Bhubaneswar, India (Tier-I Government, Tier-II Private Multi-Specialty, Tier-III Academic Medical Colleges)
* **Linguistic Profile:** Highly dense "Code-Mixed" text arrays tracking fluid colloquial transitions across Odia, Hindi, and English written in standard Romanized script.
* **Distribution Geometry:** Strict 50/50 stratified document-level balancing applied across extreme sentiment polarities to safeguard downstream gradient networks against minority class dominance.

## 🗂️ Taxonomic Framework
The reviews are programmatically mapped onto a localized six-aspect healthcare taxonomy mapped directly to the compliance audit criteria of the **National Accreditation Board for Hospitals & Healthcare Providers (NABH)**:
1. **Staff Competence and Behavior** (Linked to NABH HRM & COP Chapters)
2. **Facility and Infrastructure** (Linked to NABH FMS Chapter)
3. **Cost and Affordability** (Linked to NABH PRE & IMS Chapters)
4. **Waiting Times and Timeliness** (Linked to NABH COP & AAC Chapters)
5. **Communication and Information** (Linked to NABH PRE Chapter)
6. **Treatment Outcome** (Linked to NABH COP Chapter)

## 📁 Repository Structure
```text
├── LICENSE
├── README.md
├── .gitignore
└── data/
    ├── bhubaneswar_healthcare_reviews_balanced.csv
    └── taxonomy_regex_keyword_mappings.json

## 📜 Data Availability & Terms of Use
This dataset is openly archived under the MIT License solely for replication, validation, and nonprofit academic research purposes. All Personally Identifiable Information (PII), diagnostic registration indices, and localized metadata have been scrubbed to enforce absolute subject anonymity.
