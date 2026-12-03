# 🎯 IR Unit III: Complete Exam-Ready Guide (Simple & Full-Length)
### Probabilistic Retrieval, Language Models & Natural Language Processing (SPPU B.E. AI & DS — `417524 B` | Q1 / Q2 = 17–18 Marks)

> [!TIP]
> **Full 6-to-10-mark SPPU university answer depth written in clean, simple English!** Keep every answer crystal clear without scary Greek derivation walls: each question gives you a quick **20-second everyday story**, a crisp **visual diagram**, and a complete **Definition $\to$ Need/Principle $\to$ Detailed Steps/Types $\to$ Formulas with Symbol Meanings $\to$ Worked Example $\to$ Advantages & Limitations** structured cleanly so you can write 1.5–2 full exam pages per question!

---

## Step 0: 60-Second Decoder (Read These 6 Core Terms Before Anything Else!)

| Scary IR Term | Simple Plain-English Meaning | Everyday Real-Life Analogy |
| :--- | :--- | :--- |
| **Probabilistic Retrieval** | Rank results by **estimated chance (0% to 100%)** that a page answers your need | Weather forecast: `85% chance of relevance` beats `20%` |
| **PRP (Ranking Principle)** | Always sort documents from **highest probability of relevance to lowest** | Putting the most helpful Google answer at Rank `#1`, not `#9` |
| **Binary Independence (BIM)** | Checklist model: word present = **`1`**, absent = **`0`**; sum word importance weights | `"quantum"` (`+2`) + `"search"` (`+1`) $\implies$ score **`3`** |
| **Bayesian Network** | **One-way arrow cause-effect map** (DAG) showing how word clues predict relevance | `Docs` $\to$ `Terms Found` $\to$ `Matches User Need` |
| **Language Model ($M_D$)** | Think of each document as a **word-typing robot** guessing query probabilities | *"Which document's robot is most likely to type your exact query?"* |
| **Smoothing (Add-One / J-M)** | Give missing words a **tiny non-zero probability** instead of `0` | Prevents one missing query word from crashing a doc's whole score to `0`! |

---

## Step 1: One-Page Memory Map & What to Focus On First

Unit III is heavily repeatable across SPPU papers: **4 out of 4 papers** asked *Probabilistic Retrieval*, *BIM*, and *Language Models*, while **3 out of 4 papers** asked *Bayesian Networks*, *NLP Challenges*, and *Levels of NLP*!

![IR Unit III Zero-Confusion One-Page Memory Map](diagrams/u3_ir_easy_cheat_sheet.png)

---

## Step 2: 6 Easy 30-Second Pen-and-Paper Exam Diagrams

Draw any of these clean box/arrow pictures beside your exam answers — each takes under **30 seconds** and instantly clarifies structure for the examiner!

![6 Easy 30-Second Pen-and-Paper Exam Diagrams for IR Unit III](diagrams/u3_ir_easy_exam_sketches.png)

---

## Q1. "Define and explain Probabilistic Retrieval." — `[ASKED IN 4/4 PAPERS! — 6 Marks]`

### Understand in 20 Seconds (The Weather-Forecast Trick)
When you search `"best laptop under 50k"`, simple Yes/No Boolean keyword matching fails because a brilliant review might say `"top notebook at 48,000"` without matching every keyword identically! **Probabilistic Retrieval** solves this uncertainty cleanly by estimating a percentage chance—**Probability of Relevance $P(R = 1 \mid d, q)$**—that each document $d$ truly satisfies the user's query $q$, then ranks documents from highest probability down to lowest.

![Probabilistic Retrieval Simple Flowchart](diagrams/u3_ir_probabilistic_retrieval.png)

### Complete Exam-Ready Answer (6 Marks)

1. **Definition:**
   **Probabilistic Retrieval** (pioneered by Maron & Kuhns and formalized by Robertson & Sparck Jones) is an Information Retrieval framework grounded in probability theory that models the **uncertainty of whether a document satisfies a user's information need**. Rather than declaring a binary match/non-match, it computes the conditional probability **$P(R = 1 \mid d, q)$** for every document $d$ given query $q$ and ranks documents in descending order of relevance odds.

2. **Why Probabilistic Retrieval Is Needed (Limitations of Boolean Search):**
   - **Short, Ambiguous User Queries:** Users type brief keyword fragments (2–3 words) that only partially reflect their true intent.
   - **Synonymy & Paraphrasing:** Relevant documents often express the same concept with different vocabulary (`"laptop"` vs `"notebook"`), making strict Boolean `AND` matching brittle.
   - **Ranked Output Requirement:** Returning 10,000 unsorted matches is useless; users want the best answers strictly at Ranks `#1–#5`.

3. **Core Mathematical Law (Bayes' Theorem & Odds Ranking):**
   Instead of sorting directly by $P(R = 1 \mid d, q)$, probabilistic IR ranks equivalently using the **Odds of Relevance** via Bayes' Theorem:
   $$\frac{P(R = 1 \mid d, q)}{P(R = 0 \mid d, q)} = \frac{P(d \mid R = 1, q) \cdot P(R = 1 \mid q)}{P(d \mid R = 0, q) \cdot P(R = 0 \mid q)}$$
   - **$R = 1$ / $R = 0$:** Binary relevance variable (`1 = relevant`, `0 = non-relevant`).
   - **$P(R = 1 \mid q)$:** Prior probability that a random document is relevant to query $q$ (stays constant across all docs for one query, so ranking simplifies to comparing the log-likelihood ratio!).
   - **$P(d \mid R = 1, q)$:** Likelihood of observing document $d$'s words inside a relevant document.

4. **Step-by-Step Retrieval Workflow (4 Clear Phases):**
   - **Step 1 — Initial Guess / Index Extraction:** Take query $q$ and identify query words inside every candidate document $d$.
   - **Step 2 — Parameter Estimation:** Estimate how frequently each query term appears in relevant documents ($p_t$) versus non-relevant documents ($u_t$)—initially approximated from Inverse Document Frequency (IDF).
   - **Step 3 — Score Aggregation (Retrieval Status Value):** Sum word log-odds weights across matching terms to calculate a clean numeric score $\text{RSV}_d$ for every document.
   - **Step 4 — Rank & Learn via Relevance Feedback:** Display sorted documents (`D2 [0.88] > D4 [0.64] > D1 [0.31]`), observe user clicks/feedback, and refine probabilities dynamically!

5. **Advantages & Limitations:**
   - **Advantages:** Sound mathematical ranking foundation; naturally handles partial keyword matches; improves continuously through **Relevance Feedback**; directly powers **BIM** and **Okapi BM25**.
   - **Limitations:** Requires estimating initial word relevance probabilities before user clicks exist; classical variants often assume terms appear independently.

---

## Q2. "What is the probability ranking principle for interactive information retrieval?" — `[NOV 2023 — 6 Marks]`

### Understand in 20 Seconds (Don't Show 10 Copies of the Same Page!)
- **Static PRP (1977):** Assumes a user calmly stares down one frozen list from `#1` to `#10`, so sorting strictly by $P(R=1 \mid d, q)$ is optimal.
- **Real Interactive Search (iPRP):** Real users click links, scan summaries, get bored reading duplicates, and refine queries! Showing 5 nearly identical articles about the exact same Cricket match wastes user effort! So **Interactive PRP (Norbert Fuhr)** optimizes **Expected Perceived Utility**: *"Which choice shown NEXT gives maximum new usefulness minus the effort required to read/click it?"*

![Probability Ranking Principle and Interactive PRP](diagrams/u3_ir_prp_interactive.png)

### Complete Exam-Ready Answer (6 Marks)

1. **Classical Probability Ranking Principle (Robertson, 1977):**
   - **Statement:** *"If a reference retrieval system's response to each request is a ranking of the documents in the collection in order of **decreasing probability of relevance** to the user who submitted the request, where the probabilities are estimated as accurately as possible on the basis of whatever data have been made available to the system for this purpose, the overall effectiveness of the system to its user will be the **best that is obtainable** on the basis of those data."*
   - **Cost-Based Decision Rule (1/0 Loss):** Let $C_1$ = cost of missing a relevant document, and $C_0$ = cost of retrieving a non-relevant document. A document should be retrieved whenever:
     $$P(R = 1 \mid d, q) > \frac{C_0}{C_0 + C_1}$$
     For equal costs ($C_0 = C_1$), retrieve whenever $P > 0.5$.

2. **Three Assumptions Where Classical PRP Fails in Interactive Search:**
   - **Independence of Document Usefulness:** Classical PRP ignores **redundancy**—once a user reads `Doc 1`, an almost duplicate `Doc 2` adds zero new information!
   - **Static Information Need:** Interactive searchers constantly learn from snippets and reformulate queries mid-session.
   - **Zero/Uniform Effort Assumption:** Reading a 2-sentence snippet, scanning a cluster category, or waiting for a slow PDF take totally different **interaction costs**.

3. **Probability Ranking Principle for Interactive IR (iPRP — Norbert Fuhr, 2008):**
   Instead of ranking whole static documents at once, **iPRP** treats search as a **sequence of interactive decisions** presenting the user with **choices** (snippets, topic clusters, query refinement hints) inside an interactive situation $s$:
   - Ranks candidate choices by **Expected Utility** ($U = \text{Benefit} - \text{Cost}$):
     - **$P(A_i \mid s)$:** Probability the user accepts/clicks choice $i$ in current state $s$.
     - **$b_i$ (Benefit):** Information gain if relevant (penalized for already-seen duplicates via conditional relevance!).
     - **$e_i$ (Effort / Cost):** Time & cognitive effort to inspect choice $i$ even if rejected.
   - **iPRP Sequential Rule:** Present options in decreasing order of expected net utility, updating state $s$ dynamically after every user click or query edit!

4. **Comparison: Classical PRP vs Interactive PRP:**

| Feature | Classical Static PRP | Interactive PRP (iPRP) |
| :--- | :--- | :--- |
| **Ranked Unit** | Static full documents | User **choices** (snippets, facets, docs) |
| **Redundancy Handling** | Assumes independent utility | Models **conditional relevance** (novelty!) |
| **Interaction Effort** | Ignored (zero browsing cost) | Explicitly subtracts **reading/clicking effort** |
| **Session Model** | Single one-shot query/result list | Adaptive multi-step search dialogue |

---

## Q3. "What is the binary independent retrieval model?" — `[ASKED IN 4/4 PAPERS! — 6 Marks]`

### Understand in 20 Seconds (The Word Checklist + Simple Addition!)
Despite its formal name, **BIM is just a two-rule word checklist**:
1. **Binary:** Each word gets **`1`** (present in doc) or **`0`** (absent)—it doesn't count whether the word appears 1 time or 20 times!
2. **Independent:** Words score weight points independently (like unrelated coin tosses).
To score any document, just **add up the pre-computed word weight $c_t$** for every query word checked **`1`**!

![Binary Independence Model Simple Checklist Picture](diagrams/u3_ir_easy_bim.png)

### Complete Exam-Ready Answer (6 Marks)

1. **Definition:**
   The **Binary Independence Model (BIM)** (introduced by Robertson & Sparck Jones, 1976) is the foundational probabilistic IR model that represents both documents and user queries as **binary vectors ($\mathbf{x} \in \{0, 1\}^V$)** and scores documents using word **log-odds weights**.

2. **Two Core Simplifying Assumptions:**
   - **Binary Representation Assumption:** Only term **presence (`1`) or absence (`0`)** inside a document matters; raw term repetition counts (`TF`) and total document length are ignored.
   - **Term Independence Assumption:** Words occur statistically independently inside both the set of relevant documents ($R=1$) and non-relevant documents ($R=0$).

3. **Probabilistic Derivation & Scoring Equations:**
   For every vocabulary term $t$, define two probabilities given query $q$:
   - **$p_t = P(x_t = 1 \mid R = 1, q)$:** Probability term $t$ appears inside a **relevant** document.
   - **$u_t = P(x_t = 1 \mid R = 0, q)$:** Probability term $t$ appears inside a **non-relevant** document.

   Taking the log-odds ratio from Bayes' Rule and separating terms present in both $d$ and $q$ yields the word importance weight **$c_t$** and total document score (**RSV** — *Retrieval Status Value*):
   $$c_t = \log \frac{p_t(1 - u_t)}{u_t(1 - p_t)}, \qquad \text{RSV}_d = \sum_{t:\; x_t = 1 \text{ and } q_t = 1} c_t$$
   *(Important Practical Note: Before any user relevance feedback is available, assuming constant $p_t \approx 0.5$ simplifies $c_t$ cleanly to the classic **IDF weight**: $c_t \approx \log\frac{N - df_t}{df_t} \approx \log\frac{N}{df_t}$!)*

4. **Step-by-Step Worked BIM Example:**
   Suppose User Query $Q = \text{"quantum search"}$, with learned word weights $c_{\text{quantum}} = 2.0$ and $c_{\text{search}} = 1.0$:
   - **Doc 1** contains `"quantum"` and `"search"` $\to$ binary vector `(1, 1)` $\implies \text{RSV}(D_1) = 2.0 + 1.0 = \mathbf{3.0}$ (**Rank #1**)
   - **Doc 2** contains only `"quantum"` $\to$ binary vector `(1, 0)` $\implies \text{RSV}(D_2) = 2.0 + 0 = \mathbf{2.0}$ (**Rank #2**)
   - **Doc 3** contains only `"search"` $\to$ binary vector `(0, 1)` $\implies \text{RSV}(D_3) = 0 + 1.0 = \mathbf{1.0}$ (**Rank #3**)

5. **Advantages & Limitations:**
   - **Advantages:** Fast linear scoring ($O(|Q|)$ additions); mathematically justified relevance feedback weights (Robertson–Sparck Jones formula); bridges probability theory and IDF weighting cleanly.
   - **Limitations:** Ignores **Term Frequency (`TF`)** (a page mentioning `"quantum"` once scores the same as a page focused deeply on it), ignores **Document Length**, and assumes words never correlate (`"New"` + `"York"`). *(Fixed later by **Okapi BM25**!)*

---

## Q4. "Define: i) Vector Space Model ii) Term Frequency iii) Inverse Document Frequency" — `[MAY 2024 Q1b — 6 Marks]`

### Understand in 20 Seconds (Direction Arrows + Obsession $\times$ Rarity)
Turn every document and search query into an **arrow** pointing inside a giant multi-word space. Two documents pointing in nearly the same direction (**small angle $\theta$**, **$\cos(\theta) \approx 1$**) talk about the exact same topic! And how long do we draw each arrow along word `"quantum"`? Simply **$\text{TF} \times \text{IDF}$**: how obsessed *this document* is with `"quantum"` multiplied by how *rare* `"quantum"` is across the whole library!

![Vector Space Model TF and IDF Easy Picture](diagrams/u3_ir_vsm_tfidf.png)

### Complete Exam-Ready Answer (6 Marks)

1. **i) Vector Space Model (VSM — Gerard Salton, 1975):**
   - **Definition:** VSM is an algebraic IR model that represents every document $d$ and user query $q$ as numerical weight vectors ($\vec{d}, \vec{q}$) inside an $n$-dimensional Euclidean space, where each coordinate axis corresponds to a unique index vocabulary term.
   - **Ranking by Cosine Similarity:** Instead of measuring raw Euclidean vector length (which unfairly favors giant documents), VSM measures the **cosine of the angle $\theta$** between document vector $\vec{d}$ and query vector $\vec{q}$:
     $$\text{Sim}(d, q) = \cos(\theta) = \frac{\vec{d} \cdot \vec{q}}{\lVert\vec{d}\rVert \, \lVert\vec{q}\rVert} = \frac{\sum_{t=1}^{n} w_{t,d} \cdot w_{t,q}}{\sqrt{\sum_{t=1}^{n} w_{t,d}^2} \cdot \sqrt{\sum_{t=1}^{n} w_{t,q}^2}}$$
   - **Interpretation:** Score ranges from **`0.0`** (orthogonal, zero shared words) to **`1.0`** (identical topic direction). Supports **partial matching** and **continuous relevance ranking**.

2. **ii) Term Frequency ($\text{TF}$):**
   - **Definition:** Term Frequency $tf_{t,d}$ measures **how often term $t$ occurs inside document $d$**, reflecting the local prominence of that concept within the specific document.
   - **Sublinear Log Normalization:** Because a document repeating a word 100 times is not 100$\times$ more relevant than one repeating it 10 times, IR systems typically dampen raw counts via log-TF weighting:
     $$W_{\text{TF}}(t, d) = \begin{cases} 1 + \log_{10}(tf_{t,d}) & \text{if } tf_{t,d} > 0 \\ 0 & \text{otherwise} \end{cases}$$

3. **iii) Inverse Document Frequency ($\text{IDF}$):**
   - **Definition:** Inverse Document Frequency measures **how rare, specific, or informative term $t$ is across the entire collection** of $N$ documents. Common filler words appearing everywhere (`"the"`, `"is"`, `"and"`) receive near-zero weight, while rare domain keywords (`"eigenvalue"`, `"quantum"`) receive high weights!
   - **Formula:** Let $df_t$ be the number of documents in the collection containing term $t$:
     $$\text{IDF}_t = \log_{10}\left(\frac{N}{df_t}\right)$$
   - **Combined $\text{TF-IDF}$ Score & Example:**
     $$\text{TF-IDF}(t, d) = \text{TF}(t, d) \times \text{IDF}_t$$
     *Worked Example ($N = 1000$ documents):* Word `"the"` appears in $df = 1000$ docs $\implies \text{IDF} = \log_{10}(1000/1000) = \mathbf{0}$. Word `"quantum"` appears in only $df = 10$ docs $\implies \text{IDF} = \log_{10}(1000/10) = \mathbf{2.0}$. Thus a doc mentioning `"quantum"` 10 times gets $\text{TF-IDF} = (1 + \log_{10} 10) \times 2.0 = 2 \times 2.0 = \mathbf{4.0}$!

---

## Q5. Syllabus Topics: BIM Upgrades — Okapi BM25, BM25F, Tree-Structured Dependencies & Relevance Feedback — `[SYLLABUS GAPS — 5–6 Marks]`

### Understand in 20 Seconds
Classic BIM was brilliant, but it ignored **word repetition**, **document size**, **HTML titles**, and **paired words**. Real modern search engines (like Elasticsearch and Apache Lucene!) still use **BM25 / BM25F** every millisecond thanks to **4 clean upgrades**:

![Four Simple Probabilistic Upgrades BM25 BM25F Tree Dependencies Feedback](diagrams/u3_ir_easy_extensions.png)

### Complete Exam-Ready Notes (6 Marks)

1. **Okapi BM25 (Best Matching 25 — Robertson et al.):**
   - **Why Developed:** Upgrades BIM cleanly by fixing its two biggest gaps: ignoring Term Frequency (`TF`) and ignoring Document Length (`|d|`).
   - **Core Formula:**
     $$\text{BM25}(q, d) = \sum_{t \in q} \text{IDF}_t \cdot \frac{tf_{t,d} \cdot (k_1 + 1)}{tf_{t,d} + k_1 \left(1 - b + b \cdot \frac{|d|}{\text{avgdl}}\right)}$$
   - **Meaning of Tunable Parameters:**
     - **$k_1 \in [1.2, 2.0]$ (TF Saturation Parameter):** Controls diminishing returns—once `"laptop"` appears 5–10 times, spamming it 500 times gives almost no extra boost!
     - **$b \in [0, 1]$ (Document Length Normalization, typically $b = 0.75$):** Penalizes overly long encyclopedic pages relative to average document length (`avgdl`) so concise pages compete fairly.
2. **BM25F (Field-Weighted BM25):**
   - Web pages have structured fields (`<title>`, `<h1>`, `<anchor>`, `<body>`). **BM25F** assigns a separate boost weight $w_f$ to each field before non-linear TF saturation, ensuring a keyword hit in the **Title (`5x`)** easily outranks stray body mentions!
3. **Tree-Structured Term Dependencies (van Rijsbergen):**
   - Relaxes BIM's strict independence shortcut by organizing strongly correlated vocabulary terms into a **Maximum Spanning Tree** over mutual information edges (e.g., `"New"` $\to$ `"York"`, `"machine"` $\to$ `"learning"`), boosting scores when linked pairs appear together.
4. **Relevance Feedback (Explicit & Pseudo/Blind):**
   - Runs initial query $\to$ collects relevant document samples marked by the user (Explicit) or top-$K$ initial results (Pseudo-Relevance Feedback) $\to$ updates word odds weights $p_t, u_t$ and adds related query terms $\to$ executes an improved second pass!

---

## Q6. "State and explain different types of Bayesian networks?" — `[ASKED IN 3/4 PAPERS! — 6 Marks]`

### Understand in 20 Seconds (Cause-Effect Arrow Map!)
A **Bayesian Network** is a clean **cause-and-effect flowchart of circles and one-way arrows (never loops!)** showing which variables influence which outcomes (`Docs` $\to$ `Words Found` $\to$ `Query Terms` $\to$ `User Info Need`), paired with simple probability lookup tables (**CPTs**).

![Bayesian Networks Types and Inference Network DAG in IR](diagrams/u3_ir_bayesian_networks.png)

### Complete Exam-Ready Answer (6 Marks)

1. **Definition:**
   A **Bayesian Network** (Belief Network) is a **probabilistic graphical model** represented as a **Directed Acyclic Graph (DAG)**.
   - **Nodes** represent random variables (documents, index terms, queries, or events).
   - **Directed Edges (Arrows)** represent conditional probabilistic dependencies between parent and child nodes.
   - Each node stores a **Conditional Probability Table (CPT)** quantifying $P(\text{Node} \mid \text{Parents})$. By the chain rule, the joint probability simplifies to $\prod_i P(X_i \mid \text{Parents}(X_i))$.

2. **Four Primary Types of Bayesian Networks:**
   - **1. Naive Bayesian Network (Simple Classifier Network):**
     - **Structure:** Star-like 2-layer tree where one single parent node (the Category/Class $C$) points to multiple child feature nodes ($w_1, w_2, \dots, w_n$), assuming children are conditionally independent given the parent.
     - **IR Use:** Ultra-fast **text classification, spam filtering, and sentiment analysis**.
   - **2. Dynamic Bayesian Network (DBN — Temporal Network):**
     - **Structure:** Chains copies of static Bayesian networks across discrete **time slices** ($t_1 \to t_2 \to t_3$) with transition arrows modeling how beliefs evolve over time.
     - **IR Use:** Modeling multi-query search sessions, user click behavior sequences, and speech recognition.
   - **3. Causal Bayesian Network:**
     - **Structure:** Directed edges strictly enforce true **real-world cause-and-effect** semantics ($X \to Y$ means $X$ physically causes $Y$, not mere correlation), allowing "What-if" interventional reasoning (`do-calculus`).
     - **IR Use:** Diagnosing why user satisfaction dropped (`Slow Load -> Bounce Rate`) and counterfactual ranking debiasing.
   - **4. Influence Diagram (Decision Network):**
     - **Structure:** Extends a standard Bayesian Network by adding **Decision Nodes (rectangles)** and **Utility/Payoff Nodes (diamonds)** alongside chance circles.
     - **IR Use:** Deciding the optimal action under uncertainty—such as whether to show an ad block, spell-correction suggestion, or direct answer card.

3. **Bayesian Networks Specifically in IR — Turtle & Croft's Inference Network (1991):**
   - Represents retrieval as evidential inference over a **4-layer DAG**:
     **Document Network** (static collection: $D_1 \dots D_n \to$ Concept/Term Nodes $t_1 \dots t_m$) $\implies$ **Query Network** (dynamic user query operators $\to$ final **Information Need Node $I$**).
   - Evaluates how strongly observing a specific document $d_i$ instantiates belief in the information need $P(I \mid d_i)$, seamlessly blending free-text keywords, phrase structure, citations, and user profiles!

---

## Q7. "What is language modeling approach to IR? Explain language models & types." — `[ASKED IN 4/4 PAPERS! — 6 Marks]`

### Understand in 20 Seconds (The Word-Typing Robot Game!)
Forget keyword checklists for a moment! Imagine turning **every document $D$ into a tiny word-typing robot ($M_D$)** loaded with that document's word percentages (for instance, `Doc 1` has `40% "search"`, `10% "frog"`). When you type the query **`"search frog"`**, Google checks all document robots and asks: **"Which document's robot would have the highest chance of randomly typing your exact query?"**
That backward-looking trick is the **Query Likelihood Language Model ($P(Q \mid M_D)$)**!

![Language Models for IR Finite Automaton Types Query Likelihood](diagrams/u3_ir_language_models.png)

### Complete Exam-Ready Answer (6 Marks)

1. **What Is the Language Modeling Approach to IR? (Ponte & Croft, 1998):**
   Instead of directly guessing a vague binary probability of relevance, the **Language Modeling (LM) approach** builds a separate **statistical generative model ($M_D$)**—conceptually a 1-state **Finite Automaton** emitting vocabulary words from a multinomial distribution—for every document $D$ in the collection. Documents are then ranked by **Query Likelihood**: the probability that document $D$'s language model would generate the user's exact query $Q$:
   $$P(Q \mid M_D) = \prod_{t \in Q} P(t \mid M_D)$$
   *(where raw Maximum Likelihood Estimate is $P_{\text{MLE}}(t \mid M_D) = \frac{tf_{t,D}}{|D|}$, later smoothed with corpus background frequencies!).*

2. **Four Main Types of Language Models:**
   - **1. Statistical N-Gram Language Models (Count-Based):**
     - **Unigram LM ($N = 1$):** Assumes every word appears independently: $P(w_1 w_2 \dots w_k) = \prod_{i=1}^k P(w_i)$ *(Standard workhorse in IR ranking!)*.
     - **Bigram LM ($N = 2$):** Word probability depends on the previous 1 word: $P(w_i \mid w_{i-1})$.
     - **Trigram LM ($N = 3$):** Depends on the previous 2 words: $P(w_i \mid w_{i-2}, w_{i-1})$.
   - **2. Retrieval Generative Language Models (Specific to IR):**
     - **Query Likelihood Model (Standard):** Estimates $M_D$ per doc and ranks by $P(Q \mid M_D)$.
     - **Document Likelihood Model:** Builds a query topic model $M_Q$ and checks $P(D \mid M_Q)$.
     - **KL-Divergence Model (Comparison):** Builds smoothed models for *both* query ($M_Q$) and document ($M_D$) and ranks by negative cross-entropy/KL divergence distance (easily supports relevance feedback!).
   - **3. Formal Grammar / Automaton Language Models:** Rule-based deterministic or probabilistic Finite-State Automata / Context-Free Grammars recognizing strictly valid domain syntax (used in command parsers and structured queries).
   - **4. Neural & Contextual Language Models:** Dense vector language models using LSTMs and **Transformers (BERT, GPT)** that capture full bidirectional context and synonyms cleanly.

3. **Why Smoothing Is Critical + Worked Example (Jelinek–Mercer Smoothing):**
   - **The Problem:** If Doc 1 misses just one query word (`"frog"`), raw MLE $P(\text{"frog"} \mid M_{D_1}) = 0$ turns the entire product $\prod P(t \mid M_{D_1}) = \mathbf{0}$ even if all other 4 query words match well!
   - **Jelinek–Mercer Solution:** Linearly blend document probability with corpus background probability $P(t \mid M_C)$ using weight $\lambda \in (0, 1)$:
     $$P(t \mid M_D) = (1 - \lambda) P_{\text{MLE}}(t \mid M_D) + \lambda P(t \mid M_C)$$
   - *Result:* Doc 1 keeps a smooth non-zero score (`0.0072`) and stays safely ranked ahead of weaker Doc 2 (`0.0007`).

4. **Syllabus Short Notes (Often Asked as 3–4 Mark Parts):**
   - **Divergence from Randomness (DFR):** Ranks documents high whenever a query term's observed frequency inside a document significantly exceeds what pure random term distribution across the collection would predict.
   - **Passage Retrieval:** Divides ultra-long PDFs or books into smaller overlapping paragraph windows (**passages**) and scores each document by its **single best-matching passage**, preventing relevant sections from drowning inside 200-page books.

---

## Q8. "List the problems associated with n-gram. Explain how these problems are handled." — `[MAY 2024 Q2a — 6 Marks]`

### Understand in 20 Seconds (Missing Pair = Zero Crash!)
An **N-gram** predicts the next word from a fixed lookup table of the last $N-1$ words. When you increase $N$ (Unigram $\to$ Bigram $\to$ Trigram), three disasters hit fast: (1) any **unseen valid pair** (`"eat salad"`) gets count `0`, crashing the whole sentence probability to **`0`**! (2) checking 3+ words creates **trillions of empty table slots ($V^N$)** in RAM! (3) it suffers amnesia beyond $N-1$ words!

![N-Gram Problems and Smoothing Fixes](diagrams/u3_ir_ngram_smoothing.png)

### Complete Exam-Ready Answer (6 Marks)

1. **What Is an N-Gram?**
   An **N-gram** is a contiguous sequence of $N$ words/tokens from a text corpus (e.g., Unigram $N=1$: `"web"`; Bigram $N=2$: `"web search"`; Trigram $N=3$: `"web search engine"`). An N-gram LM applies the **Markov Assumption**, approximating a word's probability using only its preceding $N-1$ words.

2. **Four Major Problems Associated with N-Grams:**
   - **1. Data Sparsity & Zero-Probability Crash:** Natural language obeys **Zipf's Law** (many valid word combinations never appear even in giant datasets). If just one test bigram has count `0`, multiplying probabilities produces $\prod P = 0$, failing completely!
   - **2. Exponential Vocabulary / Memory Explosion ($|V|^N$):** With a modest vocabulary $|V| = 50,000$, tracking bigrams needs $2.5 \times 10^9$ cells and trigrams require $1.25 \times 10^{14}$ combinations—mostly wasted zeros consuming massive RAM!
   - **3. Limited Context Window (No Long-Range Dependency):** A trigram only looks 2 words back, completely missing subjects or negations mentioned 15 words earlier in a sentence.
   - **4. Out-of-Vocabulary (OOV) Words:** Brand-new names, slang, or typos not seen in training cannot be assigned probabilities.

3. **How These Problems Are Handled (4 Standard Techniques):**
   - **1. Laplace (Add-One) Smoothing:**
     Add `+1` pseudo-count to every possible N-gram so zero probability is impossible:
     $$P_{\text{Laplace}}(w_i \mid w_{i-1}) = \frac{C(w_{i-1}, w_i) + 1}{C(w_{i-1}) + |V|}$$
     *Worked Example:* Suppose `"eat"` appeared $10$ times, `"eat salad"` appeared $0$ times, and $|V| = 1000$. Without smoothing, $P = 0/10 = 0$. With Add-One smoothing: $P = \frac{0+1}{10+1000} = \mathbf{0.00099}$ (safe non-zero score!). *(General variant: **Add-$k$ / Lidstone Smoothing** adds smaller $k < 1$.)*
   - **2. Good–Turing & Kneser–Ney Smoothing:**
     Steal small probability mass intelligently from seen events to fund unseen N-grams based on how many items appeared once (`N_1`) and how versatile continuation contexts are (**Kneser–Ney**—gold standard for N-grams!).
   - **3. Backoff & Linear Interpolation:**
     - **Backoff (Katz / Stupid Backoff):** Use trigram if available; if count is zero, **fall back** to bigram, then unigram.
     - **Interpolation:** Always take a **weighted sum** of trigram + bigram + unigram probabilities: $\lambda_3 P_3 + \lambda_2 P_2 + \lambda_1 P_1$.
   - **4. `<UNK>` Tokens & Neural Embeddings:** Replace rare training words below threshold count with special `<UNK>` token for OOVs, and upgrade count tables to dense **Neural / Transformer LMs** (Word2Vec, LSTM, BERT) to defeat $V^N$ memory explosion!

---

## Q9. "List and explain the challenges in Natural language processing." — `[ASKED IN 3/4 PAPERS! — 6 Marks]`

### Understand in 20 Seconds (Human Language Is Messy, Playful & Ambiguous!)
Computers love rigid code (`if x == 5`), while humans write messy, creative text packed with words having 5 meanings (`"bank"`), grammar puzzles (`"saw man with telescope"`), sarcasm (`"Oh great, my laptop crashed!"`), and mixed languages (`"best phone under 20k sasta wala"`).

![Six Challenges in Natural Language Processing](diagrams/u3_ir_nlp_challenges.png)

### Complete Exam-Ready Answer (6 Marks)

1. **Ambiguity at Multiple Levels (Primary NLP Challenge):**
   - **Lexical Ambiguity:** One word holds multiple distinct meanings (e.g., `"bank"` = river bank OR financial bank; `"bat"` = animal OR cricket bat).
   - **Syntactic (Structural) Ambiguity:** One sentence allows two completely valid parse trees (e.g., `"I saw the man with a telescope"`—did *I* look through the telescope, or was the *man* holding it?).
   - **Semantic & Referential Ambiguity:** Unclear pronoun resolution across sentences (e.g., `"Raj met Sam when he was tired"`—who is *he*?).
2. **Context Dependence, Tone & Sarcasm:**
   - Literal word meanings flip completely depending on pragmatic tone or setting. `"Could you open the window?"` is a polite request, not a Yes/No capability question; `"Awesome, my train got cancelled again!"` carries negative sentiment despite positive word `"Awesome"`.
3. **Linguistic Variability, Synonyms, Slang & Idioms:**
   - Humans express identical meanings in countless ways (`"heart attack"` vs `"myocardial infarction"`), insert spelling errors and SMS abbreviations (`"u r gr8"`), and use non-literal idioms (`"break a leg"`, `"kick the bucket"`).
4. **Multilingualism & Code-Mixing:**
   - Real global IR systems handle thousands of languages with vastly different morphology (agglutinative vs inflected scripts) plus **code-mixed queries** blending scripts and grammar inside one search (`"best laptop sasta wala"`).
5. **Data Sparsity & Domain Shift:**
   - Supervised NLP parsers trained cleanly on Wikipedia articles lose accuracy dramatically on noisy medical clinical notes, legal contracts, or messy social-media tweets, and low-resource regional languages lack annotated corpora.
6. **Common-Sense & Real-World Knowledge:**
   - Disambiguating pairs like `"The trophy didn't fit inside the brown suitcase because it was too big"` versus `"...too small"` (**Winograd Schema**) requires physical real-world knowledge that statistical word counts lack.

---

## Q10. "Explain with suitable example different levels of NLP." — `[ASKED IN 3/4 PAPERS! — 6 Marks]`

### Understand in 20 Seconds (7-Step Ladder + 1 Easy Mnemonic!)
Remember all 7 levels in exact bottom-to-top order with **one unforgettable sentence**:
> **"Please Make Little Sentences Speak Deeply & Practically"**
1. **P**honological $\to$ 2. **M**orphological $\to$ 3. **L**exical $\to$ 4. **S**yntactic $\to$ 5. **S**emantic $\to$ 6. **D**iscourse $\to$ 7. **P**ragmatic!

![Seven Levels of NLP with Simple Running Example](diagrams/u3_ir_nlp_levels.png)

### Complete Exam-Ready Answer (6 Marks)

Natural Language Processing analyzes language step by step across **7 hierarchical levels**, moving from raw physical sound waves up to real-world speaker intent. Let us trace ONE simple running example across every level:
> **Running Example:** **`"She bought an unhappy dog's toy. It barked loudly!"`**

1. **Level 1 — Phonological Level (Speech Sounds):**
   - **Role:** Deals with spoken speech waveforms, pronunciation patterns, and **phonemes** (smallest sound units) to convert audio speech into words or vice versa.
   - **Example:** Voice search hears the sound `/bɔːt/` and maps it accurately to the written word **`bought`** (not `"boat"`).
2. **Level 2 — Morphological Level (Word Structure & Pieces):**
   - **Role:** Analyzes internal structure of words by splitting them into root stems plus prefixes/suffixes (**morphemes**). Heavily used in IR for **Stemming and Lemmatization**!
   - **Example:** **`unhappy`** decomposes into prefix `un-` (*negation*) + root `happy`; **`dog's`** splits into `dog` + possessive `'s`.
3. **Level 3 — Lexical Level (Words & Part-of-Speech Tagging):**
   - **Role:** Interprets individual words using a lexicon/dictionary, assigns **Part-of-Speech (POS)** tags (`Noun, Verb, Pronoun`), and fixes spelling.
   - **Example:** `She` (`Pronoun`), `bought` (`Past Verb`), `unhappy` (`Adjective`), `dog` (`Noun`), `loudly` (`Adverb`).
4. **Level 4 — Syntactic Level (Grammar & Sentence Structure):**
   - **Role:** Checks valid grammatical arrangement of words and builds hierarchical **Parse Trees** showing Subject–Verb–Object relationships.
   - **Example:** Parses `[Subject: She] [Verb: bought] [Object Phrase: an unhappy dog's toy]`, confirming valid English grammar (rejecting scrambled `"toy dog unhappy bought she"`).
5. **Level 5 — Semantic Level (Literal Meaning of Words & Sentences):**
   - **Role:** Determines exact dictionary meanings of words (**Word Sense Disambiguation**) and combines them logically to understand the literal meaning of the sentence regardless of outside context.
   - **Example:** `bought` means *acquired by paying money*; `toy` means *play object* — literally telling us a female person purchased an item meant for a sad canine.
6. **Level 6 — Discourse Level (Connections Across Multiple Sentences):**
   - **Role:** Analyzes relationships spanning **more than one sentence**, resolving pronouns (**Anaphora Resolution**) and paragraph topic continuity.
   - **Example:** Reading Sentence 2 (`"It barked loudly!"`), discourse analysis resolves **`"It"`** backward to **`"the dog"`** rather than `"the toy"` because toys don't bark!
7. **Level 7 — Pragmatic Level (Real-World Intent & Situational Context):**
   - **Role:** Highest level—interprets what the speaker **actually means, implies, or wants** using real-world knowledge, emotion, and situational context.
   - **Example:** Recognizing whether `"iPhone screen black"` in a search box means the user wants *repair tutorials*, or understanding that `"It barked loudly!"` implies the dog grew excited/noisy despite the gift!

---

## ⚡ Last-Night 2-Minute Unit III Revision Pocket Card

| Exam Question | 3-Second Hook | Must-Write Formula / Key Points |
| :--- | :--- | :--- |
| **Probabilistic Retrieval** `[4/4]` | Rain-chance relevance ranking | Rank descending by $P(R=1 \mid d, q)$ via Bayes' rule odds ratio |
| **PRP & Interactive PRP** `[Nov 23]` | Highest first; iPRP adds novelty/effort | Static: $P > \frac{C_0}{C_0+C_1}$; Interactive: Max Benefit minus Interaction Cost |
| **BIM Model** `[4/4]` | `1/0` word checklist + log-odds sum | $\text{RSV}_d = \sum c_t, \quad c_t = \log\frac{p_t(1-u_t)}{u_t(1-p_t)}$ ($\approx \text{IDF}$ initially) |
| **VSM, TF, IDF** `[May 24]` | Angle cosine + local count $\times$ global rarity | $\cos\theta = \frac{\vec{d}\cdot\vec{q}}{\lVert\vec{d}\rVert\lVert\vec{q}\rVert}$, $\text{IDF}=\log(N/df_t)$ |
| **BM25 / BM25F / Extensions** | Fix BIM repeats, doc length & HTML zones | $k_1$ saturates TF; $b$ normalizes doc length; BM25F boosts Title/Anchor |
| **Bayesian Networks** `[3/4]` | DAG probability flowchart | **4 Types:** Naive Bayes, Dynamic (DBN), Causal, Influence Diagram + Inference Net |
| **Language Models** `[4/4]` | Word-typing doc robot ($P(Q \mid M_D)$) | Query Likelihood $\prod P(t \mid M_D)$ + Jelinek–Mercer Smoothing + DFR + Passages |
| **N-Gram Problems** `[May 24]` | Missing phrase = `0` crash + $V^N$ RAM | Fix via **Add-1** ($\frac{C+1}{N+\lvert V \rvert}$), Kneser–Ney, Backoff, Interpolation, `<UNK>` |
| **NLP Challenges** `[3/4]` | Messy human speech & text | Ambiguity (Lexical/Syntax/Ref), Context/Sarcasm, Variability, Code-Mix, World Knowledge |
| **7 Levels of NLP** `[3/4]` | `"Please Make Little Sentences..."` | Phonological $\to$ Morphological $\to$ Lexical $\to$ Syntactic $\to$ Semantic $\to$ Discourse $\to$ Pragmatic |
