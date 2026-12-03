# 📊 SPPU B.E. (AI & DS) — Information Retrieval (417524 B) Question Paper Analysis

> **Subject Code:** `417524 B` (Elective – IV) | **Pattern:** 2019 (Semester VII) | **Max Marks:** 70  
> **Papers Analyzed:** **4 Papers** — `Nov/Dec 2023`, `May/Jun 2024`, `Nov/Dec 2024`, and `Nov/Dec 2025` (**86 sub-questions total**, 100% mapped)  
> **Source Basis:** [syllabus.txt](../syllabus/syllabus.txt) & PYQs ([Nov_Dec_2023.pdf](../pyqs/Nov_Dec_2023.pdf), [May_Jun_2024.pdf](../pyqs/May_Jun_2024.pdf), [Nov_Dec_2024.pdf](../pyqs/Nov_Dec_2024.pdf), [Nov_Dec_2025.pdf](../pyqs/Nov_Dec_2025.pdf))  
> *(Note: No reference textbooks/notes subfolder was present inside `h:\endsem\IR`, so subtopics are mapped directly to `h:\endsem\IR\syllabus\syllabus.txt` and standard IR textbook conventions such as Manning, Raghavan & Schütze.)*

---

## 1. Unit-Wise Question & Marks Distribution

Each paper contains **4 mandatory OR pairs** (`Q1/Q2`, `Q3/Q4`, `Q5/Q6`, `Q7/Q8`), corresponding directly to **Units III–VI**:

| Unit | Syllabus Unit Name | Paper Questions | Marks per Choice (`2023 / May24 / 2024 / 2025`) | Sub-questions Mapped (Across All 4 Papers) |
| :--- | :--- | :---: | :---: | :---: |
| **Unit III** | Probabilistic Retrieval and Language Modelling related methods | `Q1` / `Q2` | `18 / 16* / 18 / 18` | **24** (6 per paper) |
| **Unit IV** | Text classification & Text clustering | `Q3` / `Q4` | `17 / 18 / 17 / 17` | **23** (5–6 per paper) |
| **Unit V** | Web Retrieval and Web Crawling | `Q5` / `Q6` | `17 / 18 / 17 / 17` | **23** (5–6 per paper) |
| **Unit VI** | IR applications | `Q7` / `Q8` | `18 / 18 / 18 / 18` | **16** (4 per paper) |
| **Total** | **All End-Sem Units (III–VI)** | **Q1–Q8** | **70 Marks Examined** | **86 Sub-questions** |

*\*Exam-paper mark quirk observed directly in `May_Jun_2024.pdf`: Q1 (`4+6+6=16`) and Q2 (`6+4+6=16`) totaled 16 marks each instead of 18, while Q3–Q8 carried 18 marks each.*

### Key Observations Before Studying
1. **Extremely High Repeat Rate (>80% verbatim reuse):** `Nov/Dec 2023`, `Nov/Dec 2024`, and `Nov/Dec 2025` share nearly identical question banks, down to exact slot positions (`Q1a`, `Q3a`, `Q3b`, `Q3c`, `Q6b`, `Q6c`, `Q7b`, `Q8b`).
2. **Unit III `Q2` Syllabus-Boundary Caveat:** In `May/Jun 2024`, `Nov/Dec 2024`, and `Nov/Dec 2025`, the `Q2` slot regularly asks **Levels of NLP**, **Challenges in NLP**, and **N-gram problems** alongside Language Models and Bayesian Networks. Even though *"Levels of NLP"* and *"Challenges in NLP"* are not explicitly named in lines 1–10 of `syllabus.txt`, they are repeatedly examined inside **Unit III (`Q2`)** and MUST be prepared!
3. **Numerical Surprise in `May/Jun 2024`:** `May_Jun_2024.pdf` swapped several theory questions for numerical/algorithmic ones — notably **Calculate PageRank (`A <-> B <-> C`, damping factor `0.7`)**, **Write partitioning algorithm**, and **Steps to build a recommender system**.

---

## 2. Complete Subtopic-Wise Mapped Questions (Exact Requested Format)

---

### 🔵 Unit III: Probabilistic Retrieval and Language Modelling related methods

**Unit III: Probabilistic Retrieval and Language Modelling related methods**  
**Subtopic:** Probabilistic Retrieval (General Definition & Framework)  
**Question:** “Define and explain Probabilistic Retrieval.”  
**Frequency:** 4 times  
**Years asked:** Nov/Dec 2023 (`Q1a`, 6m), May/Jun 2024 (`Q1a`, 4m), Nov/Dec 2024 (`Q1a`, 6m), Nov/Dec 2025 (`Q1a`, 6m)  

**Unit III: Probabilistic Retrieval and Language Modelling related methods**  
**Subtopic:** The Probability Ranking Principle (PRP)  
**Question:** “What is the probability ranking principle for interactive information retrieval?”  
**Frequency:** 1 time  
**Years asked:** Nov/Dec 2023 (`Q1b`, 6m)  

**Unit III: Probabilistic Retrieval and Language Modelling related methods**  
**Subtopic:** The Binary Independence Model (BIM)  
**Question:** “What is the binary independent retrieval model?”  
**Frequency:** 4 times  
**Years asked:** Nov/Dec 2023 (`Q1c`, 6m), May/Jun 2024 (`Q1c`, 6m), Nov/Dec 2024 (`Q1b`, 6m), Nov/Dec 2025 (`Q1b`, 6m)  

**Unit III: Probabilistic Retrieval and Language Modelling related methods**  
**Subtopic:** Term Frequency (and Core IR Weighting / VSM Concepts)  
**Question:** “Define the following with respect to Information Retrieval: i) Vector Space Model ii) Term Frequency iii) Inverse Document Frequency”  
**Frequency:** 1 time  
**Years asked:** May/Jun 2024 (`Q1b`, 6m)  

**Unit III: Probabilistic Retrieval and Language Modelling related methods**  
**Subtopic:** Bayesian Network Approaches to IR  
**Question:** “State and explain different types of Bayesian networks?”  
**Frequency:** 3 times  
**Years asked:** Nov/Dec 2023 (`Q2b`, 6m), Nov/Dec 2024 (`Q2b`, 6m), Nov/Dec 2025 (`Q2b`, 6m)  

**Unit III: Probabilistic Retrieval and Language Modelling related methods**  
**Subtopic:** Language Models for Information Retrieval (Types, Approaches & N-grams) — *5 total occurrences across 4 papers*  
- **Question:** “Explain types of language models?” / “Explain types of language models.”  
  **Frequency:** 2 times  
  **Years asked:** Nov/Dec 2024 (`Q1c`, 6m), Nov/Dec 2025 (`Q1c`, 6m)  
- **Question:** “What is language modeling approach to information retrieval?”  
  **Frequency:** 1 time  
  **Years asked:** Nov/Dec 2023 (`Q2a`, 6m)  
- **Question:** “Explain language models?”  
  **Frequency:** 1 time  
  **Years asked:** Nov/Dec 2023 (`Q2c`, 6m)  
- **Question:** “List the problems associated with n-gram. Explain how these problems are handled.” *(N-gram language modeling variation)*  
  **Frequency:** 1 time  
  **Years asked:** May/Jun 2024 (`Q2a`, 6m)  

**Unit III: Probabilistic Retrieval and Language Modelling related methods**  
**Subtopic:** Natural Language Processing & Language Understanding Context *(Examined inside `Q2` Unit III slot)*  
- **Question:** “List and explain the challenges in Natural language processing.” / “List and explain the challenges in Natural language processing”  
  **Frequency:** 3 times  
  **Years asked:** May/Jun 2024 (`Q2b`, 4m), Nov/Dec 2024 (`Q2a`, 6m), Nov/Dec 2025 (`Q2a`, 6m)  
- **Question:** “Explain with suitable example different levels of NLP.” / “Explain with suitable example different levels of NLP”  
  **Frequency:** 3 times  
  **Years asked:** May/Jun 2024 (`Q2c`, 6m), Nov/Dec 2024 (`Q2c`, 6m), Nov/Dec 2025 (`Q2c`, 6m)  

> **Unit III Syllabus Gap Topics (0 appearances so far):** Okapi BM25 & BM25F (Field Weights), Relevance Feedback, PRP 1/0 loss & retrieval costs derivation, Tree-structured term dependencies, Finite automata & Language Models, Multinomial distributions, Divergence from Randomness (DFR), Passage Retrieval & Ranking.

---

### 🟢 Unit IV: Text classification & Text clustering

**Unit IV: Text classification & Text clustering**  
**Subtopic:** Clustering vs Classification  
**Question:** “What is the difference between clustering and classification? Can clustering be used for classification purposes?” / “What is the difference between clustering and classification? Can clustering be used for classification purposes.”  
**Frequency:** 4 times  
**Years asked:** Nov/Dec 2023 (`Q3a`, 6m), May/Jun 2024 (`Q3a`, 6m), Nov/Dec 2024 (`Q3a`, 6m), Nov/Dec 2025 (`Q3a`, 6m)  

**Unit IV: Text classification & Text clustering**  
**Subtopic:** Naive Bayes Model — *4 total occurrences across all 4 papers*  
- **Question:** “Explain in detail about naïve Bayes algorithm and its application in text classification.” / “Explain in detail about naïve Bayes algorithm and its application in text classification”  
  **Frequency:** 3 times  
  **Years asked:** May/Jun 2024 (`Q3c`, 6m), Nov/Dec 2024 (`Q3c`, 6m), Nov/Dec 2025 (`Q3c`, 6m)  
- **Question:** “What are the applications of naive Bayes classifier?”  
  **Frequency:** 1 time  
  **Years asked:** Nov/Dec 2023 (`Q3c`, 6m)  

**Unit IV: Text classification & Text clustering**  
**Subtopic:** K Nearest Neighbor (k-NN)  
**Question:** “What is K nearest neighbor classifier with an illustration in information retrieval?”  
**Frequency:** 3 times  
**Years asked:** Nov/Dec 2023 (`Q4a`, 6m), Nov/Dec 2024 (`Q4a`, 6m), Nov/Dec 2025 (`Q4a`, 6m)  

**Unit IV: Text classification & Text clustering**  
**Subtopic:** Vector Space Classification Using Hyperplanes  
**Question:** “What is the hypothesis used in the vector space model for classification?” *(Contiguity hypothesis)*  
**Frequency:** 1 time  
**Years asked:** Nov/Dec 2023 (`Q4c`, 6m)  

**Unit IV: Text classification & Text clustering**  
**Subtopic:** Clustering Algorithms & Partitioning Methods — *5 total occurrences across all 4 papers*  
- **Question:** “What are different types of clustering algorithm? Explain any one of them.”  
  **Frequency:** 4 times  
  **Years asked:** Nov/Dec 2023 (`Q3b`, 5m), May/Jun 2024 (`Q3b`, 6m), Nov/Dec 2024 (`Q3b`, 5m), Nov/Dec 2025 (`Q3b`, 5m)  
- **Question:** “Write partitioning algorithm for clustering.”  
  **Frequency:** 1 time  
  **Years asked:** May/Jun 2024 (`Q4a`, 10m)  

**Unit IV: Text classification & Text clustering**  
**Subtopic:** Agglomerative Hierarchical Clustering — *4 total occurrences across all 4 papers*  
- **Question:** “Solve Agglomerative hierarchical clustering for single link with example.”  
  **Frequency:** 3 times  
  **Years asked:** May/Jun 2024 (`Q4b`, 8m), Nov/Dec 2024 (`Q4c`, 6m), Nov/Dec 2025 (`Q4c`, 6m)  
- **Question:** “What are the different types of agglomerative clustering?”  
  **Frequency:** 1 time  
  **Years asked:** Nov/Dec 2023 (`Q4b`, 5m)  

**Unit IV: Text classification & Text clustering**  
**Subtopic:** Mixture of Gaussians Model  
**Question:** “Explain Mixture of Gaussians Model.” / “Explain Mixture of GaussiansModel.”  
**Frequency:** 2 times  
**Years asked:** Nov/Dec 2024 (`Q4b`, 5m), Nov/Dec 2025 (`Q4b`, 5m)  

> **Unit IV Syllabus Gap Topics (0 appearances so far):** Spam Filtering, Support Vector Machine (SVM) Classifier, Kernel Function, Standalone K-means numerical, Standalone Expectation Maximization (EM) derivation.

---

### 🟡 Unit V: Web Retrieval and Web Crawling

**Unit V: Web Retrieval and Web Crawling**  
**Subtopic:** Parallel Information Retrieval (Parallel Query Processing & MapReduce) — *2 occurrences*  
- **Question:** “What is parallelism in query processing?”  
  **Frequency:** 1 time  
  **Years asked:** Nov/Dec 2023 (`Q5c`, 6m)  
- **Question:** “Describe MapReduce with example.”  
  **Frequency:** 1 time  
  **Years asked:** Nov/Dec 2025 (`Q5a`, 6m)  

**Unit V: Web Retrieval and Web Crawling**  
**Subtopic:** Page Ranking Algorithm & Search Engine Challenges — *6 total occurrences across all 4 papers*  
- **Question:** “Discuss the factors that influence a webpage’s PageRank score. Discuss the challenges involve in web search engine.” / “Discuss the factors that influence a webpages PageRank score. Discuss the challenges involve in web search engine.”  
  **Frequency:** 3 times  
  **Years asked:** May/Jun 2024 (`Q5a`, 8m), Nov/Dec 2024 (`Q5b`, 5m), Nov/Dec 2025 (`Q5b`, 5m)  
- **Question:** “Factors that influence a webpage’s PageRank score.” / “Factors that influence a webpage’s PageRank score”  
  **Frequency:** 2 times  
  **Years asked:** Nov/Dec 2023 (`Q5a`, 6m), Nov/Dec 2024 (`Q5a`, 6m)  
- **Question:** “What is page ranking? Calculate page rank of following web pages. Assume damping factor 0.7.” *(Diagram shows 3 nodes connected bi-directionally: `A <-> B <-> C`)*  
  **Frequency:** 1 time  
  **Years asked:** May/Jun 2024 (`Q5b`, 10m)  

**Unit V: Web Retrieval and Web Crawling**  
**Subtopic:** Search Engine Ranking & Simple Ranking Functions — *2 total occurrences*  
- **Question:** “Explain search engine ranking function?”  
  **Frequency:** 1 time  
  **Years asked:** Nov/Dec 2023 (`Q5b`, 5m)  
- **Question:** “Explain Simple Ranking Functions in detail.”  
  **Frequency:** 1 time  
  **Years asked:** Nov/Dec 2025 (`Q6a`, 6m)  

**Unit V: Web Retrieval and Web Crawling**  
**Subtopic:** Web Retrieval Challenges (Challenges Posed by Web)  
**Question:** “What are the Main challenges posed by Web?” / “What are the main challenges posed by Web?”  
**Frequency:** 4 times  
**Years asked:** Nov/Dec 2023 (`Q6b`, 5m), May/Jun 2024 (`Q6b`, 6m), Nov/Dec 2024 (`Q6b`, 5m), Nov/Dec 2025 (`Q6b`, 5m)  

**Unit V: Web Retrieval and Web Crawling**  
**Subtopic:** Web Crawler Libraries (Python — Scrapy, BeautifulSoup)  
**Question:** “Define Python library is used for web crawling?” / “Define Python library is used for web crawling.”  
**Frequency:** 5 occurrences across 4 papers *(100% of papers; asked in BOTH `Q5c` and `Q6a` in Nov/Dec 2024!)*  
**Years asked:** Nov/Dec 2023 (`Q6a`, 6m), May/Jun 2024 (`Q6a`, 6m), Nov/Dec 2024 (`Q5c`, 6m **and** `Q6a`, 6m), Nov/Dec 2025 (`Q5c`, 6m)  

**Unit V: Web Retrieval and Web Crawling**  
**Subtopic:** Web Crawler Structure (Components of Focused Web Crawlers)  
**Question:** “Explain the components of focused web crawlers?” / “Explain the components of focused web crawlers.”  
**Frequency:** 4 times  
**Years asked:** Nov/Dec 2023 (`Q6c`, 6m), May/Jun 2024 (`Q6c`, 6m), Nov/Dec 2024 (`Q6c`, 6m), Nov/Dec 2025 (`Q6c`, 6m)  

> **Unit V Syllabus Gap Topics (0 appearances so far):** Search Engine Architectures, Cluster-based Architecture, Distributed Architectures, Link-based Ranking (HITS Hub/Authority scores), Ranking Evaluations, Scrapy vs BeautifulSoup comparison, Web Crawler Applications.

---

### 🟣 Unit VI: IR applications

**Unit VI: IR applications**  
**Subtopic:** Multimedia Information Retrieval (Models & Overview) — *5 total occurrences across all 4 papers*  
- **Question:** “Explain multimedia IR models?” / “Explain multimedia IR models.”  
  **Frequency:** 3 times  
  **Years asked:** Nov/Dec 2023 (`Q7a`, 9m), Nov/Dec 2024 (`Q7a`, 9m), Nov/Dec 2025 (`Q7a`, 9m)  
- **Question:** “Multimedia Information Retrieval.” / “Mulitimedia Information Retrieval.”  
  **Frequency:** 2 times  
  **Years asked:** Nov/Dec 2023 (`Q8a`, 9m), May/Jun 2024 (`Q8a`, 8m)  

**Unit VI: IR applications**  
**Subtopic:** Recommender System (Phases & Building Steps) — *5 total occurrences across all 4 papers*  
- **Question:** “What are the four phases of recommender system?” / “What are the four phases of recommeder system?”  
  **Frequency:** 4 times  
  **Years asked:** Nov/Dec 2023 (`Q7b`, 9m), May/Jun 2024 (`Q7b`, 8m), Nov/Dec 2024 (`Q7b`, 9m), Nov/Dec 2025 (`Q7b`, 9m)  
- **Question:** “Outline the steps to build a recommender system with an example.”  
  **Frequency:** 1 time  
  **Years asked:** May/Jun 2024 (`Q7a`, 10m)  

**Unit VI: IR applications**  
**Subtopic:** Recommender System (Evaluation Metrics)  
**Question:** “What are the different evaluation metric for Recommender system.”  
**Frequency:** 3 times  
**Years asked:** May/Jun 2024 (`Q8b`, 10m), Nov/Dec 2024 (`Q8a`, 9m), Nov/Dec 2025 (`Q8a`, 9m)  

**Unit VI: IR applications**  
**Subtopic:** Information Retrieval vs Recommender System  
**Question:** “What is the difference between information retrieval and recommender system?”  
**Frequency:** 3 times  
**Years asked:** Nov/Dec 2023 (`Q8b`, 9m), Nov/Dec 2024 (`Q8b`, 9m), Nov/Dec 2025 (`Q8b`, 9m)  

> **Unit VI Syllabus Gap Topics (0 appearances so far):** Spoken Language Audio Retrieval, Non-Speech Audio Retrieval, Graph Retrieval, Imagery Retrieval, Video Retrieval individual sub-types; Collaborative Filtering vs Content-Based vs Knowledge-Based Recommendation; Information Extraction & Integration (Extracting Data from Text, Semantic Web, Collecting & Integrating Specialized Information on the Web).

---

## 3. Subtopic-Wise Frequency Heatmap

| Unit | Subtopic | Exact / Grouped Count | Papers Appeared | Priority |
| :---: | :--- | :---: | :--- | :---: |
| **III** | **Probabilistic Retrieval** | **4 / 4** | Nov 23, May 24, Nov 24, Nov 25 | 🔴 **100% GUARANTEED** |
| **III** | **Binary Independence Model (BIM)** | **4 / 4** | Nov 23, May 24, Nov 24, Nov 25 | 🔴 **100% GUARANTEED** |
| **III** | **Language Models (+ N-grams)** | **5 hits / 4 papers** | Nov 23 (×2), May 24, Nov 24, Nov 25 | 🔴 **100% GUARANTEED** |
| **III** | **Bayesian Networks in IR** | **3 / 4** | Nov 23, Nov 24, Nov 25 | 🔴 **VERY HIGH (75%)** |
| **III** | **NLP Challenges & Levels of NLP (`Q2` slot)** | **3 / 4 each** | May 24, Nov 24, Nov 25 | 🔴 **VERY HIGH (75%)** |
| **IV** | **Clustering vs Classification** | **4 / 4** | Nov 23, May 24, Nov 24, Nov 25 | 🔴 **100% GUARANTEED** |
| **IV** | **Naive Bayes Text Classification** | **4 / 4** | Nov 23, May 24, Nov 24, Nov 25 | 🔴 **100% GUARANTEED** |
| **IV** | **Clustering Algorithms & Partitioning** | **5 hits / 4 papers** | Nov 23, May 24 (×2), Nov 24, Nov 25 | 🔴 **100% GUARANTEED** |
| **IV** | **Agglomerative Clustering (Single Link)** | **4 / 4** | Nov 23, May 24, Nov 24, Nov 25 | 🔴 **100% GUARANTEED** |
| **IV** | **K-Nearest Neighbor (k-NN) Classifier** | **3 / 4** | Nov 23, Nov 24, Nov 25 | 🔴 **VERY HIGH (75%)** |
| **IV** | **Mixture of Gaussians Model** | **2 / 4** | Nov 24, Nov 25 | 🟡 **HIGH (50%)** |
| **V** | **PageRank Factors, Challenges & Numeric** | **6 hits / 4 papers** | Nov 23, May 24 (×2), Nov 24 (×2), Nov 25 | 🔴 **100% GUARANTEED** |
| **V** | **Python Web Crawling Libraries** | **5 hits / 4 papers** | Nov 23, May 24, Nov 24 (×2), Nov 25 | 🔴 **100% GUARANTEED** |
| **V** | **Main Challenges Posed by Web** | **4 / 4** | Nov 23, May 24, Nov 24, Nov 25 | 🔴 **100% GUARANTEED** |
| **V** | **Components of Focused Web Crawlers** | **4 / 4** | Nov 23, May 24, Nov 24, Nov 25 | 🔴 **100% GUARANTEED** |
| **V** | **Ranking Functions & Parallelism / MapReduce** | **2 hits each** | Nov 23, Nov 25 | 🟡 **HIGH (50%)** |
| **VI** | **Multimedia IR & Multimedia IR Models** | **5 hits / 4 papers** | Nov 23 (×2), May 24, Nov 24, Nov 25 | 🔴 **100% GUARANTEED** |
| **VI** | **Four Phases of Recommender System** | **4 / 4** | Nov 23, May 24, Nov 24, Nov 25 | 🔴 **100% GUARANTEED** |
| **VI** | **Evaluation Metrics for Recommender System** | **3 / 4** | May 24, Nov 24, Nov 25 | 🔴 **VERY HIGH (75%)** |
| **VI** | **IR vs Recommender System** | **3 / 4** | Nov 23, Nov 24, Nov 25 | 🔴 **VERY HIGH (75%)** |

---

## 4. Top Priority Important / Repeated Questions for IR End-Sem Preparation

If you master these **16 Tier-1 + Tier-2 questions first**, you cover nearly **all 70 marks** seen in recent Nov/Dec papers:

### Tier 1 — Appeared in 4 out of 4 Papers (100% Must Prepare)
1. **Unit III:** *"Define and explain Probabilistic Retrieval."* (**4/4**, 4–6m)
2. **Unit III:** *"What is the binary independent retrieval model?"* (**4/4**, 6m)
3. **Unit IV:** *"What is the difference between clustering and classification? Can clustering be used for classification purposes?"* (**4/4**, 6m)
4. **Unit IV:** *"What are different types of clustering algorithm? Explain any one of them."* (**4/4**, 5–6m)
5. **Unit IV:** *"Explain in detail about naïve Bayes algorithm and its application in text classification."* (+ applications) (**4/4**, 6m)
6. **Unit IV:** *"Solve Agglomerative hierarchical clustering for single link with example."* (+ types) (**4/4**, 5–8m)
7. **Unit V:** *"Factors that influence a webpage’s PageRank score (+ challenges involve in web search engine)."* (+ PageRank calculation `d=0.7`) (**4/4**, 5–10m)
8. **Unit V:** *"Define Python library is used for web crawling?"* (`Scrapy`, `BeautifulSoup`) (**4/4**, 6m)
9. **Unit V:** *"What are the Main challenges posed by Web?"* (**4/4**, 5–6m)
10. **Unit V:** *"Explain the components of focused web crawlers?"* (**4/4**, 6m)
11. **Unit VI:** *"Explain multimedia IR models."* (+ Multimedia IR overview) (**4/4**, 8–9m)
12. **Unit VI:** *"What are the four phases of recommender system?"* (**4/4**, 8–9m)

### Tier 2 — Appeared in 3 out of 4 Papers (75% Recurring)
13. **Unit III:** *"State and explain different types of Bayesian networks?"* (**3/4**, 6m)
14. **Unit III:** *"List and explain the challenges in Natural language processing."* & *"Explain with suitable example different levels of NLP."* (**3/4 each**, 4–6m)
15. **Unit IV:** *"What is K nearest neighbor classifier with an illustration in information retrieval?"* (**3/4**, 6m)
16. **Unit VI:** *"What are the different evaluation metric for Recommender system."* (**3/4**, 9–10m) & *"What is the difference between information retrieval and recommender system?"* (**3/4**, 9m)

### Tier 3 — 50% / Rising & Important Syllabus Gap Topics
- **Asked 2/4 times:** *"Explain types of language models?"* (2024, 2025 — plus LM questions in 2023), *"Explain Mixture of Gaussians Model."* (2024, 2025), *"Simple Ranking Functions / Search Engine Ranking Function"* (2023, 2025), *"MapReduce / Parallelism in Query Processing"* (2023, 2025).
- **High-Probability Unasked Syllabus Gaps:** **Okapi BM25 / BM25F**, **SVM & Kernel Text Classification / Spam Filtering**, **Collaborative vs Content-Based vs Knowledge-Based Filtering**, and **Semantic Web / Information Extraction**.
