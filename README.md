# AI-Portfolio — Rai Reyes
### Post Graduate Diploma in AI and ML (Graduating Student this July 2026)

---

## Projects

### 🔒 1. AI in Cybersecurity — Intrusion Detection System
**File:** `ai_cybersecurity_ids.py`

An AI-powered Network Intrusion Detection System (NIDS) that classifies network traffic as normal or malicious using machine learning.

**Techniques used:**
- Random Forest ensemble classifier with class balancing
- Synthetic NSL-KDD-style dataset generation (DoS, Probe, R2L, U2R attacks)
- Cross-validation, feature importance ranking, ROC-AUC evaluation
- `ThreatClassifier` inference wrapper with severity scoring and SOC recommendations

**Run it:**
```bash
pip install numpy pandas scikit-learn
python ai_cybersecurity_ids.py
```

---

### 🎬 2. Recommendation System — Hybrid Movie Recommender
**File:** `recommendation_system.py`

A hybrid recommendation engine combining collaborative filtering and content-based filtering to personalise movie recommendations.

**Techniques used:**
- SVD matrix factorisation (collaborative filtering)
- TF-IDF cosine similarity (content-based filtering)
- Weighted hybrid score fusion with MinMax normalisation
- Cold-start handling and explainability layer
- RMSE evaluation on held-out ratings

**Run it:**
```bash
pip install numpy pandas scikit-learn
python recommendation_system.py
```

---

### 📚 3. AI Course Builder — Adaptive Syllabus Generator
**File:** `ai_course_builder.py`

An adaptive course builder that takes a natural-language learning goal and generates a personalised, sequenced syllabus with phase clustering.

**Techniques used:**
- TF-IDF goal parsing and module retrieval
- Topological sort for prerequisite dependency resolution
- KMeans clustering to group modules into learning phases
- Skill-level filtering (beginner / intermediate / advanced)
- Time estimation and difficulty progression

**Run it:**
```bash
pip install numpy pandas scikit-learn
python ai_course_builder.py
```

---

## Tech Stack
`Python` `scikit-learn` `NumPy` `Pandas` `TF-IDF` `Random Forest` `SVD` `KMeans` `NLP`

## About
Portfolio projects demonstrating applied AI and machine learning across three domains: cybersecurity, recommendation systems, and adaptive education. All projects run fully offline with no external APIs or datasets required.
