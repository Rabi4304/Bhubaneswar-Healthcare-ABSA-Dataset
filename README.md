# Bhubaneswar Healthcare ABSA Dataset

This repository hosts the hyper-localized, anonymized text corpus containing independent patient reviews systematically collected across multi-tier hospital facilities in the Bhubaneswar municipal region. This dataset accompanies the under-review research paper tracking transparent, fine-grained patient sentiment processing.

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
└── Final_Hospitals_Reviewes_Dataset (1).xlsx
```

📜 Data Availability & Terms of Use: 
This dataset is openly archived under the MIT License solely for replication, validation, and nonprofit academic research purposes. All Personally Identifiable Information (PII), diagnostic registration indices, and localized metadata have been scrubbed to enforce absolute subject anonymity.

ℹ️ Document and Metadata Attribution: 
This work is currently associated with an under-review academic manuscript exploring multi-family hybrid neural networks and post-hoc self-attention architectures. For inquiries regarding citation keys, metadata attributes, or programmatic collaborations prior to formal publication, please contact the repository administrator directly via GitHub Issues.
