# 🎯 IR Unit VI: Complete Exam-Ready Guide (Simple & Full-Length)
### IR Applications — Multimedia IR, Recommender Systems, Information Extraction & Semantic Web
*(SPPU B.E. AI & DS — Information Retrieval `417524 B` | Q7 / Q8 = 18 Marks)*

> [!TIP]
> **Critical Exam Note for Unit VI (`Q7 / Q8`):** Unlike earlier sections (`5–6M` per part), every Unit VI sub-question carries **8, 9, or 10 MARKS**! Each answer below is written specifically to give you **complete, full-length 8–10 mark SPPU exam content** while staying **100% simple plain English** (`20-second intuition -> inspected visual diagram -> Definition -> Architecture/Steps -> Formulas & Symbols -> Worked Example -> Pros/Cons & Comparison Tables`).

---

## Step 0: 60-Second Decoder (8 Key Words in Plain English)

| Core Unit VI Term | Simple Plain-English Meaning | Everyday Real-Life Analogy |
| :--- | :--- | :--- |
| **Multimedia IR (MMIR)** | Searching inside **audio, music, images, video, and graphs** instead of only plain text | Google Reverse Image Search, Shazam humming recognition, YouTube search |
| **Semantic Gap (MMIR)** | Computer only sees raw numbers (`RGB pixels`, `440Hz sound`); humans think in concepts | Computer sees orange/blue pixels; you mean *"peaceful beach sunset"* |
| **CBIR (Content-Based Image)** | Matches photos directly by **color, texture, shape & neural vectors**, not filenames | Uploading a shoe photo to find visually identical shoes |
| **4 Phases of RecSys** | **Collect** user actions $\to$ **Learn** profile $\to$ **Recommend** Top-$N$ $\to$ **Log feedback loop** | Netflix tracking your watch time, learning your taste, updating your home row |
| **CF vs CBF vs KB** | **CF** = friends/crowd taste; **CBF** = item feature tags; **KB** = explicit buyer rules | **CF:** *"People who bought X bought Y"* / **CBF:** more Nolan sci-fi / **KB:** car `<10L` & `5-seater` |
| **IR vs Recommender** | **IR** = User **PULLS** results with a query; **RecSys** = System **PUSHES** items proactively | **IR** = typing on Google Search; **RecSys** = opening Instagram/Netflix Home feed |
| **Information Extraction (IE)** | Pulling **structured table rows/JSON** (`Name, Org, Date`) out of messy raw sentences | Automatically turning email invoice text into `(Vendor, Amount, Date)` |
| **Semantic Web & RDF** | Giving web facts exact **machine-readable Graph Triples `<Subject, Predicate, Object>`** | `<Google> --(CEO)--> <Sundar_Pichai>` so machines answer facts directly |

---

## Step 1: One-Page Memory Map & SPPU Exam Weightage

Notice how predictable **Unit VI (`Q7 / Q8`)** is across `Nov 2023`, `May 2024`, `Nov 2024`, and `Nov 2025`: **Multimedia IR Models** (`3/4`), **Four Phases of Recommender System** (`4/4`), **Evaluation Metrics** (`3/4`), and **IR vs Recommender System** (`3/4`) dominate nearly every single exam!

![IR Unit VI Zero-Confusion One-Page Memory Map](diagrams/u6_ir_easy_cheat_sheet.png)

| Question / Subtopic | Papers Asked | Exam Marks | Key Diagrams & Examples to Include in Exam |
| :--- | :---: | :---: | :--- |
| **Q1. Multimedia Information Retrieval & All 5 Modalities** | `Nov 23 Q8a`, `May 24 Q8a` + Syllabus | 8M – 9M | MMIR feature pipeline + Audio/Image/Video/Graph breakdown |
| **Q2. Multimedia IR Models** | **3 / 4 Papers** (`Q7a`) | 9M | 6 MMIR models (Metadata, Vector CBIR, MULTOS/MPEG-7, Graph, Bayesian, CLIP) |
| **Q3. Recommender 4 Phases & Build Steps with Example** | **4 / 4 Papers** + `May 24 Q7a` | 8M – 10M | 4-Phase loop + `3x4` Movie Matrix + Cosine CF worked numerical |
| **Q4. Recommender Types (`CF`, `CBF`, `KB`, `Hybrid`)** | Syllabus Core | 8M – 9M | User vs Item CF + Cold-Start/Filter-Bubble comparison table |
| **Q5. Difference Between IR & Recommender System** | **3 / 4 Papers** (`Q8b`) | 9M | Pull vs Push paradigm + 10-row detailed comparison table |
| **Q6. Evaluation Metrics for Recommender Systems** | **3 / 4 Papers** (`May 24 Q8b`, `Q8a`) | 9M – 10M | MAE/RMSE + Precision/Recall + NDCG + Coverage/Serendipity + solved example |
| **Q7. Info Extraction, Semantic Web & Web Data Integration** | Syllabus Core (All 3 Gaps) | 8M – 9M | Text $\to$ NER $\to$ RDF `<S,P,O>` $\to$ OWL/SPARQL + Wrapper/Fusion |

---

## Step 2: 6 Easy 30-Second Pen-and-Paper Exam Diagrams

Draw any of these clean box-and-arrow diagrams beside your 8–10 mark answers to lock top structure marks instantly!

![6 Easy 30-Second Pen-and-Paper Exam Diagrams for IR Unit VI](diagrams/u6_ir_easy_exam_sketches.png)

---

## Q1. "Multimedia Information Retrieval." & All 5 Modalities — `[ASKED IN NOV 23 Q8a & MAY 24 Q8a — 8–9 Marks]`

### Understand in 20 Seconds
Classic search engines only match **words inside text files**. But today's Internet is filled with **voice recordings, songs, photos, YouTube videos, and knowledge graphs**! A computer cannot read a photo or song with `Ctrl+F` unless it first runs **Feature Extraction** to turn images into **color/shape numbers**, audio into **sound wave patterns**, and video into **keyframe shots**, then compares your query against that feature index!

![Multimedia Information Retrieval and All 5 Syllabus Modalities](diagrams/u6_ir_multimedia_overview.png)

### Complete Exam-Ready Answer (8–9 Marks)

1. **Definition of Multimedia Information Retrieval (MMIR):**
   **Multimedia Information Retrieval (MMIR)** is the branch of Information Retrieval dedicated to indexing, searching, and retrieving **non-textual and mixed-media data**—including spoken audio, music/sound effects, images, videos, and structural graphs—based on either descriptive metadata or the actual perceptual content stored inside the media files.

2. **Why MMIR Is Much Harder Than Text IR (The Core Challenge — Semantic Gap):**
   - Text already consists of discrete meaningful symbols (words).
   - Multimedia files are stored as **raw low-level numerical arrays** (RGB pixels or audio waveforms). Bridging the divide between low-level pixels/frequencies and high-level human concepts (*"happy birthday party"*) is famously known as **The Semantic Gap**.

3. **General MMIR System Architecture (Two Pipelines):**
   - **Offline Indexing Pipeline:** Raw Media Collection $\to$ **Media Pre-processing** (noise removal / keyframe selection) $\to$ **Feature Extraction** (Color Histograms, MFCC audio descriptors, SIFT/CNN vectors) $\to$ **Multidimensional Index** (R-Tree / KD-Tree / Inverted Index).
   - **Online Retrieval Pipeline:** User Query (`Text`, `Sample Photo`, `Hummed Tune`, or `Sketch`) $\to$ Extract Query Feature Vector $\to$ Similarity Computation (Euclidean / Cosine / Edit Distance) $\to$ Rank Top-$K$ Results + **Relevance Feedback** refinement!

4. **Detailed Breakdown of All 5 MMIR Modalities (Syllabus Topics):**

   - **1. Spoken Language Audio Retrieval (Spoken Document Retrieval — SDR):**
     - **What It Retrieves:** Recorded university lectures, radio broadcasts, podcasts, voice messages, and customer-care call archives.
     - **How It Works:** Runs **Automatic Speech Recognition (ASR)** to convert spoken audio waveforms into text transcripts or sub-word **phoneme lattices**, then applies standard IR indexing (BM25 / TF-IDF).
     - **Key Challenge & Solution:** Background noise, accents, and **Out-of-Vocabulary (OOV)** names cause ASR errors; phonetic N-gram matching allows partial phonetic hits even when exact word spelling fails!

   - **2. Non-Speech Audio Retrieval (Music & Sound Effects):**
     - **What It Retrieves:** Songs, instrumental melodies, bird calls, sirens, and environmental sounds where speech transcription is useless.
     - **How It Works:** Extracts acoustic spectral features such as **MFCC (Mel-Frequency Cepstral Coefficients)**, **Pitch Contours**, **Zero-Crossing Rate**, and **Tempo/Beat**.
     - **Two Real-World Methods:** **Audio Fingerprinting** (*Shazam* matches exact spectrogram peak hashes cleanly despite bar noise) and **Query-by-Humming (QBH)** (extracts relative pitch interval notes `Up-Up-Down` from a hummed tune to search song databases).

   - **3. Imagery Retrieval (`TBIR` vs `CBIR`):**
     - **Text-Based Image Retrieval (TBIR):** Relies strictly on filenames, HTML `<alt>` attributes, surrounding webpage text, and manual tags (`fast, fails when photos have no captions`).
     - **Content-Based Image Retrieval (CBIR — *"Query by Visual Content"*):** Directly analyzes image pixels to extract numeric feature signatures:
       - *Global/Local Color:* **Color Histograms** & Color Moments.
       - *Texture:* Tamura features, Gabor filters, Gray-Level Co-occurrence Matrix (**GLCM**).
       - *Shape & Keypoints:* Edge histograms, Fourier descriptors, **SIFT**, or deep **CNN feature embeddings**.
     - Supports **Query-by-Example** (upload an image to find visually similar images) and **Query-by-Sketch**.

   - **4. Video Information Retrieval:**
     - **Why Complex:** Video combines **spatial frames + temporal motion + spoken speech + background music + on-screen captions**.
     - **4-Step Processing Pipeline:**
       1. **Shot Boundary Detection:** Automatically detects camera cuts, fades, and dissolves to slice long video into distinct **shots**.
       2. **Keyframe Extraction:** Picks 1–3 representative still frames (**keyframes**) from each shot so storage shrinks 100$\times$.
       3. **Multimodal Feature Extraction:** Combines CBIR visual vectors + Optical Flow motion vectors + ASR audio transcript + OCR on-screen captions.
       4. **Query & Browse:** Matches text queries or sample clips directly to the exact jumping timestamp inside the video!

   - **5. Graph Retrieval:**
     - **What It Retrieves:** Graph-structured objects where relationships matter—such as chemical molecular structures (drug discovery), social networks, citation graphs, circuit diagrams, or XML/RDF documents.
     - **How It Works:** Represents entities as vertices $V$ and interactions as edges $E$, matching queries via **Exact Subgraph Isomorphism** or **Graph Edit Distance (GED)** using fast *Filter-then-Verify* path/subtree indexes to avoid slow NP-complete graph comparisons.

5. **Advantages & Limitations of MMIR:**
   - **Advantages:** Breaks language barriers (`image/music search needs no English keywords`), searches untagged raw archives automatically, enables medical diagnosis (`X-ray CBIR`), copyright detection, and video surveillance indexing.
   - **Limitations:** Semantic gap misclassifications (`red apple vs red ball`), very large feature vector storage (`Curse of Dimensionality`), and high computational extraction cost.

---

## Q2. "Explain multimedia IR models?" — `[ASKED IN NOV 23, NOV 24, NOV 25 Q7a — 9 Marks]`

*(Appeared in **3 out of 4 papers** verbatim for **9 Marks**!)*

### Understand in 20 Seconds
Wait—what is the difference between **Multimedia IR (Q1)** and **Multimedia IR Models (Q2)**?
- **Q1** asks *what media types exist and how the pipeline works*.
- **Q2 ("Multimedia IR Models")** specifically asks: **"How do we mathematically represent and organize a photo/video/audio object inside an IR engine so queries can score and rank it?"** Think of **6 complementary models**: from simple text labels (`Metadata`), classic `MULTOS/MPEG-7` document frameworks, geometric `Feature Vectors (CBIR)`, spatial `Object Graphs`, `Bayesian Fusion Networks`, all the way to modern `Deep Cross-Modal Embeddings (CLIP)`!

![Multimedia Information Retrieval Models](diagrams/u6_ir_multimedia_models.png)

### Complete Exam-Ready Answer (9 Marks)

1. **Definition:**
   A **Multimedia Information Retrieval Model** defines the **formal data representation, indexing structure, and similarity/matching mechanism** used to transform complex audio, visual, or mixed-media objects alongside user queries into comparable mathematical forms for ranked retrieval.

2. **Six Core Multimedia IR Models (Write All 6 Cleanly for Full 9/9 Marks!):**

   - **Model 1 — Textual Annotation / Metadata-Based Model:**
     - **How It Represents Media:** Associates every multimedia item with structured textual metadata fields (`Title, Creator, Date, Resolution, Genre, Format`) standardized via **Dublin Core** or free-text captions/tags.
     - **Query & Matching:** Executes standard SQL exact-match queries alongside classic **BM25 / TF-IDF keyword ranking** over captions and alt-text.
     - **Strengths & Weakness:** Captures abstract human meaning cleanly (`"Independence Day celebration"`), **but** manual tagging is expensive, incomplete, and subjective across annotators.

   - **Model 2 — Feature-Based Vector Space Model (CBIR Metric Model):**
     - **How It Represents Media:** Automatically computes an $d$-dimensional numerical descriptor vector $\vec{f}(M) = [f_1, f_2, \dots, f_d]$ capturing **Color histograms, Texture matrices, Shape contours, or MFCC audio coefficients**.
     - **Similarity Formula:** Uses **Euclidean ($L_2$) Distance** or **Cosine Similarity** between query feature vector $\vec{f}(Q)$ and stored media vector $\vec{f}(M)$:
       $$\text{Dist}(Q, M) = \sqrt{\sum_{i=1}^{d} \big(f_i(Q) - f_i(M)\big)^2}$$
       Accelerated via spatial access trees (**R-Trees**, **KD-Trees**, or **Locality-Sensitive Hashing — LSH**).
     - **Classic Example:** **IBM QBIC** (Query By Image Content).

   - **Model 3 — Structured Document Framework Model (`MULTOS` & `MPEG-7`):**
     - **MULTOS (Multimedia Office Server Data Model):** Uses an **object-oriented hierarchical representation** separating every multimedia document into three coupled layers:
       1. *Logical Structure* (Chapters, Sections, Title),
       2. *Layout Structure* (Pages, Boxes, Resolution), and
       3. *Conceptual Structure* (Domain objects linked to raw image/audio content attributes).
     - **MPEG-7 Standard (Multimedia Content Description Interface):** An XML-Schema-based global ISO standard specifying unified **Descriptors ($D$)** and **Description Schemes ($DS$)** so multimedia audio-visual search works uniformly across platforms.

   - **Model 4 — Graph & Semantic Object-Relation Model:**
     - **How It Represents Media:** Goes beyond global color averages by decomposing scenes into **detected objects (nodes)** connected by **spatial or temporal edges** (`"Person" --[RIDING]--> "Bicycle"`, `"Car" --[LEFT_OF]--> "Tree"`).
     - **Matching:** Evaluates structural queries via **Attributed Relational Graph (ARG)** matching and subgraph similarity—allowing complex spatial searches (`"Find frames showing a goal post right of the goalkeeper"`).

   - **Model 5 — Probabilistic & Bayesian Inference Model:**
     - **How It Represents Media:** Models retrieval under multimodal uncertainty using **Bayesian Networks (DAGs)**. Combines heterogeneous weak clues—surrounding HTML keywords, ASR speech transcript probabilities, and visual feature clusters—into a unified relevance posterior $P(R = 1 \mid \text{Text, Visual, Audio, } Q)$.
     - **Strength:** Naturally fuses multiple noisy media channels and updates beliefs cleanly via **Relevance Feedback**.

   - **Model 6 — Deep Cross-Modal Embedding Model (`CNN / BERT / CLIP`):**
     - **How It Represents Media:** Modern neural architectures train dual encoders (e.g., Vision Transformer + Text Transformer) that map **images, audio clips, and natural-language queries directly into one shared semantic vector space**.
     - **Breakthrough Advantage:** Completely bridges the **Semantic Gap**—typing `"golden retriever catching red frisbee on beach"` returns exact photos directly via Cosine Similarity with zero manual tags!

3. **Comparison Table of Multimedia IR Models:**

| Model Name | Data Representation | Supports Semantic Query? | Indexing Speed & Automation |
| :--- | :--- | :---: | :--- |
| **Metadata / Annotation** | Text tags, SQL/Dublin Core fields | High (if tagged well) | Fast search; **slow manual tagging** |
| **Feature Vector Space (CBIR)** | Color/Texture/Shape/MFCC arrays | Low (low-level pixels) | **100% automatic**; fast R-Tree search |
| **MULTOS / MPEG-7** | Object-oriented schema + XML descriptors | Medium–High | Standardized cross-system exchange |
| **Graph / Object-Relation** | Scene Object Nodes + Spatial Edges | High (structural) | Slower graph matching cost |
| **Probabilistic / Bayesian** | DAG Conditional Probability Tables | High (multi-signal) | Flexible multimodal score fusion |
| **Deep Multimodal (CLIP)** | Shared neural dense vectors ($\mathbb{R}^{512}$) | **Highest** (bridges gap) | **100% automatic**; heavy GPU training |

---

## Q3. "What are the four phases of recommender system?" & "Outline the steps to build a recommender system with an example." — `[ASKED IN 4/4 PAPERS + MAY 24 Q7a — 8–10 Marks]`

*(**"Four phases"** appeared in **4 out of 4 papers** [`Nov 23 Q7b`, `May 24 Q7b`, `Nov 24 Q7b`, `Nov 25 Q7b`]; **"Steps to build a recommender system with an example"** appeared in **May 24 Q7a [10 Marks]**!)*

### Understand in 20 Seconds
Think of how **Netflix or Spotify** actually runs every day as a **4-step continuous circle**:
1. **Information Collection:** Quietly watch what users love (`explicit 5-star ratings`, `implicit clicks, skips, watch duration`).
2. **Learning Phase:** Crunch those numbers with ML/similarity math to learn every user's taste profile.
3. **Prediction / Recommendation:** Fill in missing `"?"` scores for unseen movies and show the Top-5 picks!
4. **Feedback Loop:** Watch what the user clicks or ignores on those picks—and feed that right back into Phase 1 so tomorrow's list is even smarter!

![Recommender System 4 Phases and Worked 3x4 Movie Example](diagrams/u6_ir_recommender_phases_build.png)

### Complete Exam-Ready Answer — Part A: Four Phases of a Recommender System (`4/4 Papers`, 8–9M)

A **Recommender System** is a personalized information filtering engine that predicts user preferences and proactively suggests relevant items (movies, products, articles, songs). It operates across **four iterative lifecycle phases**:

1. **Phase 1 — Information Collection Phase (Feedback Gathering):**
   Collects raw preference signals to construct user profiles before predictions begin, capturing **three types of feedback**:
   - **Explicit Feedback:** Direct, intentional input provided by users—such as `1–5 star` ratings, thumbs up/down, product reviews, and onboarding topic selections. *(High accuracy, but sparse because few users bother rating everything!)*
   - **Implicit Feedback:** Behavior passively logged without interrupting the user—clicks, video watch time (`watched 95% vs closed at 5 sec`), purchase history, search queries, cart additions, and page scroll dwell time. *(Abundant and automatic, though noisier!)*
   - **Hybrid Feedback:** Combines sparse explicit ratings with abundant implicit behavioral logs for rich coverage.

2. **Phase 2 — Learning Phase (Model Building & Pattern Extraction):**
   Applies statistical or machine learning algorithms to raw data from Phase 1 to extract hidden taste patterns and user/item representations:
   - Computes **User–User or Item–Item similarity matrices** (Cosine / Pearson Correlation in Collaborative Filtering),
   - Trains **Latent Factor models** (Matrix Factorization / SVD) uncovering hidden preferences, or
   - Constructs **TF-IDF item content profiles** / Deep Neural Embeddings.

3. **Phase 3 — Prediction / Recommendation Phase (Ranking & Filtering):**
   Uses the trained Phase 2 model to estimate missing scores $\hat{r}_{u, i}$ for items user $u$ has **not yet seen**, then generates an ordered **Top-$N$ Recommendation List**:
   - Applies post-filtering business rules: remove already-purchased/watched items, enforce category **diversity** (don't recommend 10 identical sequels), and filter out-of-stock products.

4. **Phase 4 — Feedback / Updating & Monitoring Phase (Continuous Loop):**
   Logs how the user responds to Phase 3 suggestions (`Clicked? Purchased? Ignored? Rated poorly?`) and feeds those fresh signals back into **Phase 1**. This closes the adaptive loop, countering **concept drift** as user tastes change over weeks or seasons!

---

### Complete Exam-Ready Answer — Part B: Steps to Build a Recommender System with Worked Example (`May 2024 Q7a — 10 Marks`)

Let us outline the **6 practical engineering steps** to build a **Movie Recommender System** using User-Based Collaborative Filtering and solve it step-by-step on a small example:

- **Step 1 — Define Business Goal & Data Schema:**
  Identify target items (Movies), prediction goal (predict unseen `1–5` star ratings to suggest best next watch), and collect user-item interaction logs.
- **Step 2 — Construct & Clean the User–Item Rating Matrix ($R$):**
  Suppose we have **3 Users** (`Alice, Bob, Charlie`) and **4 Movies** (`M1: Action, M2: Sci-Fi, M3: Romance, M4: Space Adventure`):

| User \ Movie | $M_1$ (Action) | $M_2$ (Sci-Fi) | $M_3$ (Romance) | $M_4$ (Space) |
| :--- | :---: | :---: | :---: | :---: |
| **Alice** | `5` | `4` | `1` | **`?` (Predict!)** |
| **Bob** | `5` | `5` | `1` | `5` |
| **Charlie** | `1` | `1` | `5` | `1` |

- **Step 3 — Split Data & Handle Missing Sparsity:**
  Partition known ratings into Train (`80%`) and Test (`20%`) sets; normalize ratings or identify common co-rated items `(M1, M2, M3)` between pairs of users.
- **Step 4 — Select Algorithm & Compute Similarity (Training Phase):**
  Compute **Cosine Similarity** between target user **Alice** and every other user across co-rated items `[M1, M2, M3]`:
  $$\text{Sim}(u, v) = \frac{\vec{r}_u \cdot \vec{r}_v}{\lVert \vec{r}_u \rVert \, \lVert \vec{r}_v \rVert}$$
  - **Alice vs Bob** (`[5, 4, 1]` vs `[5, 5, 1]`):
    $$\text{Sim}(\text{Alice, Bob}) = \frac{5(5) + 4(5) + 1(1)}{\sqrt{5^2+4^2+1^2} \cdot \sqrt{5^2+5^2+1^2}} = \frac{25 + 20 + 1}{\sqrt{42} \cdot \sqrt{51}} = \frac{46}{46.28} = \mathbf{0.994}$$
    *(Bob is almost an exact taste twin of Alice!)*
  - **Alice vs Charlie** (`[5, 4, 1]` vs `[1, 1, 5]`):
    $$\text{Sim}(\text{Alice, Charlie}) = \frac{5(1) + 4(1) + 1(5)}{\sqrt{42} \cdot \sqrt{1^2+1^2+5^2}} = \frac{14}{6.48 \times 5.20} = \frac{14}{33.70} = \mathbf{0.415}$$
- **Step 5 — Predict Missing Rating & Generate Top-$N$ Recommendation:**
  Use similarity-weighted average of neighbors' ratings for unseen movie **$M_4$ (`Space Adventure`)**:
  $$\hat{r}_{\text{Alice}, M_4} = \frac{\text{Sim}(\text{A, B}) \cdot r_{\text{Bob}, M_4} + \text{Sim}(\text{A, C}) \cdot r_{\text{Charlie}, M_4}}{\text{Sim}(\text{A, B}) + \text{Sim}(\text{A, C})}$$
  $$\hat{r}_{\text{Alice}, M_4} = \frac{0.994(5) + 0.415(1)}{0.994 + 0.415} = \frac{4.970 + 0.415}{1.409} = \frac{5.385}{1.409} = \mathbf{3.82} \text{ stars}$$
  Since predicted score $3.82 > 3.5$ (and Alice hasn't seen $M_4$), the system **recommends `M4 (Space Adventure)` at Rank #1**!
- **Step 6 — Evaluate, Deploy & Monitor Feedback:**
  Validate offline error using **RMSE / Precision@K**, launch via **Online A/B Testing** monitoring click-through rate (CTR), and continuously update the matrix as Alice watches and rates `M4`!

---

## Q4. Core Recommender Types: Collaborative Filtering vs Content-Based vs Knowledge-Based & Hybrid — `[SYLLABUS CORE — 8–9 Marks]`

### Understand in 20 Seconds
Three completely different brains can recommend items to you:
1. **Collaborative Filtering (`CF`):** Looks at **what similar humans liked** (*"Users who bought this laptop also bought this mouse!"*) — doesn't even read what the item is!
2. **Content-Based Filtering (`CBF`):** Looks at **item tags/DNA** you liked before (*"You gave 5 stars to 4 Christopher Nolan Sci-Fi movies $\to$ watch Interstellar!"*) — ignores everyone else!
3. **Knowledge-Based (`KB`):** Asks **explicit specs & rules** (*"Show me cars under 10 Lakhs with 5 seats and automatic transmission"*) — awesome for rare big purchases where you have zero past rating history!

![Recommender Approaches Collaborative vs Content-Based vs Knowledge-Based and Hybrid](diagrams/u6_ir_rec_types.png)

### Complete Exam-Ready Answer (8–9 Marks)

1. **Collaborative Filtering (`CF` — "Wisdom of the Crowd"):**
   - **Core Principle:** Recommends items solely from historical **user–item interactions** (ratings/clicks) without inspecting item attributes, assuming users who agreed in the past will agree in the future.
   - **Two Major Approaches:**
     - **Memory-Based (`User-Based CF` & `Item-Based CF`):** Uses Cosine or Pearson correlation across users (find neighbor users) or items (*Item-to-Item CF*, pioneered by Amazon—faster and more stable because item counts grow slower than user counts!).
     - **Model-Based (`Matrix Factorization / SVD`):** Decomposes sparse rating matrix $R \approx U \times V^T$ into compact latent taste vectors for speed and accuracy.
   - **Pros:** Discovers unexpected cross-genre hits (**Serendipity**); needs zero content descriptions.
   - **Cons:** **Cold-Start Problem** (fails completely on brand-new users or brand-new items with 0 ratings) and **Data Sparsity** (99% of matrix cells are empty).

2. **Content-Based Recommendation (`CBF` — "Item DNA Matching"):**
   - **Core Principle:** Recommends new items whose **descriptive content attributes** (movie genre, actors, keywords, TF-IDF vector, price band) closely match the user's learned preference profile $\vec{p}_u$ built from past liked items:
     $$\text{Score}(u, i) = \cos(\vec{p}_u, \vec{v}_i)$$
   - **Pros:** **Zero Item Cold-Start** (a brand-new movie released today can be recommended immediately using its tags!); user independence (even niche users get accurate matches); naturally transparent explanations (*"Recommended because you watched Sci-Fi"*).
   - **Cons:** **Overspecialization / Filter Bubble** (keeps recommending identical clones and never surprises users with a brand-new genre); needs rich metadata tags.

3. **Knowledge-Based Recommendation (`KBR` — "Explicit Domain Rules"):**
   - **Core Principle:** Uses **explicit domain knowledge, product specifications, and interactive user requirements** rather than past star ratings. Ideal for rare, high-value, complex purchases (**Cars, Real Estate Houses, Laptops, Financial Loans**) that people buy once every few years!
   - **Two Variants:**
     - **Constraint-Based:** User sets strict rules (`Budget <= 60,000 AND RAM >= 16GB AND Weight <= 1.5kg`); system queries a constraint solver and explains relaxations if zero matches exist.
     - **Case-Based:** Recommends items matching an ideal example case (*"Show cars similar to Honda City, except cheaper!"*).
   - **Pros & Cons:** Completely avoids Cold-Start; handles detailed technical constraints accurately; **limitation** is requiring domain experts to author knowledge rules/ontologies upfront.

4. **Hybrid Recommender Systems (`Netflix / Amazon / YouTube`):**
   Combines CF + CBF + KBR via **Weighted Blending**, **Switching** (use CBF/KBR for new users until 10 ratings arrive, then switch to CF!), **Cascade**, or **Feature Augmentation**—solving CF's Cold-Start AND CBF's Filter Bubble simultaneously!

5. **Comprehensive Comparison Table:**

| Criterion | Collaborative Filtering (`CF`) | Content-Based (`CBF`) | Knowledge-Based (`KBR`) |
| :--- | :--- | :--- | :--- |
| **Primary Data Used** | User ratings / click history | Item tags/features + User likes | **Explicit user rules + domain specs** |
| **New User Cold-Start?** | Yes (severe) | Yes (until 1–2 likes) | **No!** (starts immediately via constraints) |
| **New Item Cold-Start?** | **Yes** (cannot suggest 0-rating item) | **No** (matches features on Day 1) | **No** (matches specs on Day 1) |
| **Serendipity / Discovery** | **High** (cross-topic surprises) | Low (Filter Bubble risk) | Medium (guided by domain rules) |
| **Best Real-World Use** | Netflix movies, Spotify playlists | News feeds, blog articles | Cars, Houses, Laptops, Insurance |

---

## Q5. "What is the difference between information retrieval and recommender system?" — `[ASKED IN NOV 23, NOV 24, NOV 25 Q8b — 9 Marks]`

*(Appeared identically in **3 out of 4 papers** for **9 Marks**!)*

### Understand in 20 Seconds
- **Information Retrieval (`Google Search` / `PubMed`)** is a **PULL** system: *YOU* walk into a library with an **explicit question typed into a search box** (`"best laptop under 50k"`), and the engine pulls objective factual matches!
- **Recommender System (`Netflix` / `Spotify Discover`)** is a **PUSH** system: You type **NO query at all**! Just by opening the app, the system reads your past watches, skips, and ratings to **push surprise items tailored personally to your unique taste**!

![Information Retrieval vs Recommender System Pull vs Push Diagram](diagrams/u6_ir_vs_rec.png)

### Complete Exam-Ready Answer (9 Marks)

1. **Overview & Paradigm Shift:**
   While both **Information Retrieval (IR)** systems and **Recommender Systems (RecSys)** solve the modern **information overload problem** by filtering millions of items down to a small ranked shortlist, they operate from opposite directions: **IR is reactive and query-driven (`Pull Model`)**, whereas a **Recommender System is proactive and preference-driven (`Push Model`)**.

2. **Detailed 10-Point Comparison Table:**

| Feature / Dimension | Information Retrieval (`IR`) | Recommender System (`RecSys`) |
| :--- | :--- | :--- |
| **1. Delivery Mode** | **Pull Model** (user actively requests information) | **Push Model** (system proactively suggests items) |
| **2. Primary Input Trigger** | **Explicit user query** (keywords, voice, image sample) | **Implicit/Explicit User Profile** (no typed query required!) |
| **3. Nature of User Need** | Immediate, short-term, specific **information goal** | Long-term **personal tastes, habits & discovery** |
| **4. Relevance Criteria** | **Objective topical match** against the typed query | **Subjective predicted utility / rating** (`1–5` stars) |
| **5. Personalization Level** | Low to Moderate (two users typing `"BFS algo"` want similar facts) | **Extremely High / 1-to-1** (every home feed is unique!) |
| **6. Discovery / Serendipity** | Low (finds what the user already knew to ask for) | **High** (introduces pleasant surprises user never knew existed) |
| **7. Core Algorithms Used** | Inverted Index, **TF-IDF**, **Okapi BM25**, **PageRank**, Language Models | **Collaborative Filtering**, **Matrix Factorization (SVD)**, **Content/Hybrid** |
| **8. Cold-Start Problem** | Minor (any new text page is searchable right after indexing) | **Severe** (new users/items with 0 history lack taste links) |
| **9. Evaluation Metrics** | Precision, Recall, MRR, **MAP**, Query Latency | **MAE**, **RMSE**, **NDCG@K**, Coverage, Novelty, Serendipity, CTR |
| **10. Real Examples** | Google Search, Bing, PubMed, Elasticsearch | Netflix, Spotify Weekly, Amazon *"Recommended for You"*, TikTok |

3. **How Both Technologies Converge in Modern Applications (Important Synthesis Paragraph for 9/9 Marks!):**
   - Today's largest platforms combine **IR + RecSys** seamlessly inside a unified loop called **Personalized Information Retrieval**:
     - On **Amazon or YouTube**, typing `"wireless headphones"` activates an **IR engine** (BM25 + query matching) to retrieve all matching headphones, and then a **Recommender layer** re-ranks those candidates using your past price preferences, brand history, and similar buyers' clicks!

---

## Q6. "What are the different evaluation metric for Recommender system." — `[ASKED IN MAY 24 Q8b [10M], NOV 24 Q8a [9M], NOV 25 Q8a [9M] — 9–10 Marks]`

### Understand in 20 Seconds
How do Netflix and Amazon test if their AI recommender actually got smarter before launching it to 200 million users? They measure **4 totally different report cards**:
1. **Did it guess the right star rating?** (`MAE`, `RMSE`)
2. **How many items in the Top-10 box did the user actually love?** (`Precision@K`, `Recall@K`, `F1-Score`)
3. **Did it put the best hits right at #1 instead of hiding them at #9?** (`MRR`, `MAP`, `NDCG@K`)
4. **Is the feed fresh, diverse, and making money in the real world?** (`Coverage`, `Diversity`, `Novelty`, `Serendipity`, and `Online A/B CTR`)!

![Recommender System Evaluation Metrics and Quick Solved Example](diagrams/u6_ir_rec_eval.png)

### Complete Exam-Ready Answer (9–10 Marks)

Evaluation metrics for Recommender Systems are grouped into **four major families**, covering offline prediction accuracy, Top-$N$ classification, ranked ordering, and real-world user experience:

1. **Family 1 — Rating Prediction Accuracy Metrics (Continuous Stars):**
   Used when systems predict explicit numeric ratings $\hat{r}_{u,i}$ compared against actual held-out ratings $r_{u,i}$ across $N$ test cases (`lower error = better model`):
   - **Mean Absolute Error (MAE):** Computes average absolute star difference, weighting every error equally:
     $$\text{MAE} = \frac{1}{N} \sum_{(u,i)} \lvert r_{u,i} - \hat{r}_{u,i} \rvert$$
   - **Root Mean Squared Error (RMSE):** Squares errors before averaging and taking square root—**heavily penalizing large prediction blunders** (used as the benchmark metric in the Netflix Prize competition!):
     $$\text{RMSE} = \sqrt{\frac{1}{N} \sum_{(u,i)} (r_{u,i} - \hat{r}_{u,i})^2}$$

2. **Family 2 — Classification / Top-$K$ Decision Support Metrics:**
   Real users don't care about `3.82` stars—they care whether items shown in the **Top-$K$ box** are genuinely relevant (`Good = rating >= 4`):
   - **Precision@K:** Fraction of the $K$ recommended items that the user actually liked:
     $$\text{Precision@K} = \frac{\text{Number of Relevant Items in Top } K}{K} = \frac{TP}{TP + FP}$$
   - **Recall@K:** Fraction of *all* items the user likes in the test set that were successfully captured inside the Top-$K$ box:
     $$\text{Recall@K} = \frac{\text{Number of Relevant Items in Top } K}{\text{Total Relevant Items Liked by User}} = \frac{TP}{TP + FN}$$
   - **$F_1$-Score:** Harmonic mean balancing Precision and Recall:
     $$F_1 = \frac{2 \cdot \text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}$$
   - **ROC Curve & AUC:** Plots True Positive Rate vs False Positive Rate across all score thresholds (`AUC = 1.0` perfect, `0.5` random guess).

3. **Family 3 — Rank-Aware Ordering Metrics (Position Sensitivity):**
   Putting a hit at **Rank #1** is vastly more valuable than putting it at Rank #10!
   - **Mean Reciprocal Rank (MRR):** Measures how close the **first relevant recommendation** sits to Rank #1 (`MRR = 1/pos_first`, averaged across users).
   - **Mean Average Precision (MAP@K):** Computes Precision at each rank where a relevant hit occurs, strongly rewarding lists packed with hits near the top.
   - **NDCG@K (Normalized Discounted Cumulative Gain):** Supports **graded relevance** (`0, 1, 2, ...` or exact star values $rel_i$) and discounts lower positions logarithmically so putting your #1 favorite movie at Rank 1 maximizes score (`0.0 to 1.0`):
     $$\text{DCG@K} = \sum_{i=1}^{K} \frac{rel_i}{\log_2(i + 1)}, \qquad \text{NDCG@K} = \frac{\text{DCG@K}}{\text{IDCG@K}}$$
     *(where $\text{IDCG@K}$ is the ideal maximum possible DCG sorting true top items first).*

4. **Family 4 — Beyond-Accuracy User Experience & Online Business Metrics:**
   High offline accuracy alone can feel boring (*recommending only popular hits or 10 Avengers sequels!*), so real systems track:
   - **Catalog Coverage:** Percentage of total store catalog items ever recommended to users (avoids starving "long-tail" items).
   - **Diversity:** How varied the items inside a single Top-$N$ list are (measured via pairwise content dissimilarity).
   - **Novelty:** Measures recommending non-obvious, less-mainstream items the user wasn't already aware of.
   - **Serendipity:** Measures unexpected, surprising items that the user genuinely **enjoys** (`Novelty + Relevance!`).
   - **Online Evaluation (A/B Testing):** Splitting live users into Group A (old engine) vs Group B (new engine) to measure real **Click-Through Rate (CTR)**, Watch Time, Session Retention, and Revenue Conversion!

5. **Quick Worked Numerical Example (Copy-Ready for 10/10 Marks!):**
   Suppose a recommender predicts star ratings for 3 movies:
   - **Actual ratings:** `[4, 5, 3]`
   - **Predicted ratings:** `[4, 3, 2]`
   - Absolute errors $|r - \hat{r}|$: `|4-4| = 0`, `|5-3| = 2`, `|3-2| = 1`.
   - **$\text{MAE} = \frac{0 + 2 + 1}{3} = \frac{3}{3} = \mathbf{1.00}$ star**
   - **$\text{RMSE} = \sqrt{\frac{0^2 + 2^2 + 1^2}{3}} = \sqrt{\frac{5}{3}} = \sqrt{1.667} \approx \mathbf{1.29}$ stars** *(notice RMSE > MAE because the 2-star miss gets squared!)*
   - Suppose Top-3 list contains **2 liked items** out of **4 total liked items** in the test pool:
     **$\text{Precision@3} = \frac{2}{3} = \mathbf{66.7\%}$**, $\quad$ **$\text{Recall@3} = \frac{2}{4} = \mathbf{50.0\%}$**, $\quad$ **$F_1 = \frac{2(0.667)(0.5)}{0.667+0.5} = \mathbf{57.1\%}$**.

---

## Q7. Information Extraction & Integration: Extracting Data from Text, Semantic Web & Specialized Web Integration — `[SYLLABUS CORE — 8–9 Marks]`

### Understand in 20 Seconds
Web search returns links to pages—**Information Extraction & Semantic Web** go one giant step deeper to turn messy paragraphs across the Internet into **clean database tables and direct factual Knowledge Graphs**!
1. **Extracting Data from Text (IE):** Reads `"Sundar Pichai became CEO of Google in 2015"` and extracts clean table slots: `Person=Sundar Pichai`, `Role=CEO`, `Org=Google`, `Year=2015`.
2. **Semantic Web:** Publishes those facts globally as machine-readable graph triples **`<Google> --(CEO)--> <Sundar_Pichai>`** using **URI, RDF, OWL ontologies, and SPARQL** so AI and search engines understand *meaning*, not just strings!
3. **Collecting & Integrating Specialized Info:** Uses **Focused Crawlers + HTML Wrappers** to pull structured records from Amazon, Flipkart, and company sites, aligns mismatched column names (**Schema Mapping**), merges duplicates (**Entity Resolution**), and resolves conflicting values (**Data Fusion**)!

![Information Extraction Semantic Web and Web Data Integration Diagram](diagrams/u6_ir_ie_semantic_web.png)

### Complete Exam-Ready Answer (8–9 Marks)

#### Part A: Extracting Data from Text — Information Extraction (`IE`)
1. **Definition:**
   **Information Extraction (IE)** automatically identifies and pulls **structured entities, relationships, attributes, and events** out of unstructured natural-language documents (news articles, medical reports, emails, web pages) to populate relational databases or knowledge bases.
2. **Standard 5-Stage IE Pipeline (with Worked Example):**
   Trace sentence: **`"Sundar Pichai became CEO of Google in 2015 in USA."`**
   - **Step 1 — Tokenization & POS Tagging:** Splits sentences into tokens and tags nouns, verbs, dates.
   - **Step 2 — Named Entity Recognition (NER):** Detects real-world proper names and tags types:
     - `Sundar Pichai` $\to$ **`[PERSON]`**, $\;$ `Google` $\to$ **`[ORG]`**, $\;$ `2015` $\to$ **`[DATE]`**, $\;$ `USA` $\to$ **`[LOCATION]`**.
   - **Step 3 — Coreference Resolution:** Links pronouns and aliases across sentences to the same entity (`"He"` in sentence 2 $\to$ `Sundar Pichai`).
   - **Step 4 — Relation Extraction:** Identifies semantic predicate links connecting entity pairs: `ExecutiveRole(Sundar Pichai, CEO, Google)` and `HeadquarteredIn(Google, USA)`.
   - **Step 5 — Event / Template Slot Filling:** Inserts extracted fields neatly into a structured JSON or SQL table row!
3. **Rule-Based vs Statistical/Neural IE Approaches:**
   - **Rule / Pattern-Based (Regex & Gazettes):** Manually written linguistic rules (high precision on predictable formats like dates/emails, brittle on messy phrasing).
   - **Machine Learning / Deep NLP (`HMM`, `CRF`, `BERT/Transformers`):** Learns patterns automatically from labeled text corpora (handles diverse real-world prose robustly).

---

#### Part B: The Semantic Web (Tim Berners-Lee's "Web of Data")
1. **Definition:**
   Traditional HTML creates a **Web of Documents** built strictly for human eyeballs. The **Semantic Web** (proposed by Tim Berners-Lee, W3C) extends the Web into a structured **Web of Linked Data**, attaching formal machine-understandable **meaning (semantics)** so software agents and search engines can reason automatically across facts!
2. **Core Semantic Web Technology Stack (Bottom to Top):**
   - **1. URI / IRI & XML:** Gives every real-world concept a globally unique web identifier (`dbpedia:Google`) instead of ambiguous plain text words (`"Apple"`), serialized cleanly using XML/JSON-LD.
   - **2. RDF (Resource Description Framework):** The foundational data model expressing knowledge as directed **3-part Graph Triples** (`<Subject, Predicate, Object>`):
     - *Example Triple:* **`<Sundar_Pichai> --(ceoOf)--> <Google>`**
   - **3. RDFS & OWL (Web Ontology Language):** Defines formal domain vocabularies (**Ontologies**)—classes, sub-classes, domain/range types, and logical rules (e.g., `CEO subClassOf Executive`, `inverseOf(employer, employee)`). Enables **automated inference** (`knowing A is CEO of Google automatically infers A works at Google`!).
   - **4. SPARQL Query Language:** SQL-style graph query language that matches triple patterns directly against massive RDF Knowledge Graphs (such as **Wikidata**, **DBpedia**, and **Google Knowledge Graph**).
3. **Impact on IR:** Enables direct **Question Answering** (*Info Cards on Google*) and **Entity-Centric Semantic Search** resolving ambiguities cleanly (`"Apple stock"` = tech company vs `"Apple pie"` = fruit).

---

#### Part C: Collecting and Integrating Specialized Information on the Web
Price comparison portals (`Google Shopping`), job aggregators (`Indeed`), and academic portals (`Google Scholar`) must gather and fuse specialized data scattered across thousands of independent websites via **4 Core Steps**:

1. **Focused Crawling & Wrapper Induction (Data Collection):**
   - Targets only domain-relevant sources or **Deep Web** search forms.
   - **Web Wrappers** (XPath, CSS selectors, regex, or DOM-tree wrapper induction algorithms) extract repetitive semi-structured records cleanly from HTML product/job templates (Price, Brand, Rating, Specs).
2. **Schema Mapping (Heterogeneity Resolution):**
   - Different sites label identical attributes differently: Site A writes **`MRP`**, Site B writes **`Sale Price`**, Site C writes **`Cost`**. **Schema Matching** maps all source fields cleanly into one unified **Mediated Global Schema** (`product.price`).
3. **Entity Resolution / Record Linkage (Deduplication):**
   - Detects when multiple noisy listings across websites actually describe the **exact same real-world object** (e.g., `"Apple iPhone 15 (128GB, Black)"` on Amazon vs `"iPhone15-BLK-128G"` on Flipkart) using string edit similarity and attribute matching.
4. **Data Fusion & Truth Discovery (Conflict Resolution):**
   - Combines merged records cleanly while resolving conflicting values across sources (choosing fresher timestamps, majority voting, or higher source reliability scores) into one unified, searchable specialized portal!

---

## ⚡ Step 3: Last-Night 2-Minute Unit VI Revision Pocket Card

| Question in Exam | 3-Second Hook | Must-Write Key Points & Formula |
| :--- | :--- | :--- |
| **Multimedia IR** `[2/4, 8-9M]` | Audio/Image/Video/Graph search + **Semantic Gap** | **5 Modalities:** Spoken Audio (ASR), Non-Speech (MFCC/QBH), CBIR, Video (Shots+Keyframes), Graph |
| **Multimedia IR Models** `[3/4, 9M]` | 6 ways to model & score raw media | Metadata, **Feature Vector (CBIR)**, **MULTOS / MPEG-7**, Spatial Graph, Bayesian, **Deep CLIP** |
| **RecSys 4 Phases** `[4/4, 8-9M]` | Collect $\to$ Learn $\to$ Predict $\to$ Feedback loop | Explicit (`stars`) + Implicit (`clicks/watch`), Learn model, Top-$N$ rank, update continually |
| **Build Steps + Example** `[May 24, 10M]` | `3x4` Movie Matrix + Cosine neighbor vote | `Alice~Bob (0.994)`, `Alice~Charlie (0.415)` $\implies \hat{r}(\text{Alice}, M_4) = \mathbf{3.82}$ |
| **CF vs CBF vs KB** `[Syllabus]` | Crowd taste vs Item tags vs Domain rules | **CF:** Cold-start; **CBF:** Filter bubble; **KB:** Constraints, **zero cold-start**! |
| **IR vs Recommender** `[3/4, 9M]` | **PULL** explicit query vs **PUSH** personal taste | Compare Trigger, Intent, Personalization, Algos (`BM25/PageRank` vs `CF/SVD`), Metrics |
| **RecSys Eval Metrics** `[3/4, 9-10M]` | Stars + Top-K + Rank order + Business UX | **MAE / RMSE** (`1.00 / 1.29`), **Precision/Recall/$F_1$**, **MRR / MAP / NDCG**, **Coverage / Serendipity / A-B** |
| **IE + Semantic Web** `[Syllabus]` | Unstructured text $\to$ NER $\to$ **RDF `<S,P,O>`** | NER + Relation $\to$ **URI, RDF, RDFS/OWL, SPARQL**; Wrappers + Schema Map + Entity Res + Fusion |
