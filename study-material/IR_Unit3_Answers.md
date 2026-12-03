# 📚 IR Unit III: Probabilistic Retrieval & Language Modelling — Complete Answers (Subtopic by Subtopic)

> **Subject:** Information Retrieval (`417524 B`, Elective – IV) — SPPU B.E. AI & DS (Sem VII)  
> **Unit III Syllabus Sequence ([syllabus.txt](../syllabus/syllabus.txt)):**
> 1. Basic Probability Theory & Probabilistic Retrieval *(Asked in ALL 4 papers!)*
> 2. The Probability Ranking Principle (PRP: 1/0 Loss, Retrieval Costs & Interactive IR) *(Asked in Nov 2023)*
> 3. The Binary Independence Model (BIM) *(Asked in ALL 4 papers!)*
> 4. Term Frequency, IDF & Vector Space Model *(Asked in May 2024)*
> 5. Appraisal & Extensions: Tree Dependencies, Okapi BM25, Relevance Feedback & BM25F
> 6. Bayesian Network Approaches to IR *(Asked in 3/4 papers!)*
> 7. Language Models for IR: Finite Automata, Types, Multinomial Ranking, DFR & Passage Retrieval *(5 hits / 4 papers!)*
> 8. Problems Associated with N-Gram Models & Smoothing *(Asked in May 2024 `Q2`)*
> 9. Challenges in Natural Language Processing *(Asked in 3/4 papers inside `Q2`)*
> 10. Different Levels of NLP with Examples *(Asked in 3/4 papers inside `Q2`)*

---

## Subtopic 1: Review of Basic Probability Theory & Probabilistic Retrieval

> **Frequency:** **4/4 papers** (`Nov/Dec 2023 Q1a`, `May/Jun 2024 Q1a`, `Nov/Dec 2024 Q1a`, `Nov/Dec 2025 Q1a`) — **100% GUARANTEED!**

### Q1. "Define and explain Probabilistic Retrieval." *(Nov 2023 [6m], May 2024 [4m], Nov 2024 [6m], Nov 2025 [6m])*

#### 💡 Simple Intuition
Exact Boolean search (`keyword1 AND keyword2`) acts like a strict bouncer: either a document matches identically or gets kicked out! Real human searches are **uncertain** — queries are short (2–3 words), users may mean synonyms, and partial matches can still be very helpful. **Probabilistic Retrieval** solves this by acting like a smart detective: for every document $d$, it calculates the **exact mathematical odds that $d$ is relevant to query $q$**, i.e., $P(R = 1 \mid d, q)$, and sorts results from highest probability to lowest!

![Probabilistic Retrieval and Probability Foundations](diagrams/u3_ir_probabilistic_retrieval.png)

#### 1. Definition
- **Probabilistic Information Retrieval** is a formal retrieval framework grounded in probability theory that models the **uncertainty inherent in matching user queries to documents**.
- Rather than computing deterministic Boolean truth values or geometric vector angles, it estimates the **posterior probability of relevance** $P(R = 1 \mid d, q)$ for each document $d$ given a query $q$, and ranks documents in decreasing order of that probability.

#### 2. Essential Probability Foundations (From Syllabus & Manning §11.1)
1. **Random Variables & Prior Probability:** Relevance is modeled as a binary random variable $R \in \{0, 1\}$, where $P(R = 1)$ is the prior probability a random document is relevant.
2. **Conditional Probability:** $P(A \mid B) = \frac{P(A \cap B)}{P(B)}$ measures the likelihood of observing event $A$ (e.g., document terms $\vec{x}$) given $B$ (relevance $R = 1$).
3. **Bayes' Theorem (The Engine of Probabilistic IR):**
   $$P(R = 1 \mid d, q) = \frac{P(d \mid R = 1, q) \, P(R = 1 \mid q)}{P(d \mid q)}$$
4. **Odds Ratio & Log-Odds Transformation:** Because computing document likelihood denominator $P(d \mid q)$ is hard (and identical across all documents for a fixed query $q$), IR models compute the **odds of relevance**:
   $$O(R \mid d, q) = \frac{P(R = 1 \mid d, q)}{P(R = 0 \mid d, q)} = \frac{P(R = 1 \mid q)}{P(R = 0 \mid q)} \cdot \frac{P(d \mid R = 1, q)}{P(d \mid R = 0, q)}$$
   Taking logarithms converts products into simple additive relevance scores!

#### 3. Why Probabilistic Models Are Needed (Sources of Uncertainty)
- **Short & Ambiguous Queries:** Users rarely list every relevant synonym (`"car"` vs `"automobile"`).
- **Noisy Document Representations:** Indexing terms only roughly approximate full human document meaning.
- **Gradual / Subjective Relevance:** Two users typing identical queries may judge different documents relevant.

#### 4. Step-by-Step Probabilistic Retrieval Process
1. Extract index terms from query $q$ and candidate documents $\{d_1, d_2, \dots, d_N\}$.
2. Estimate term occurrence probabilities in relevant ($p_t$) vs non-relevant ($u_t$) document sets (initially approximated using IDF heuristics or corpus statistics).
3. Compute each document's log-odds relevance score (**Retrieval Status Value / RSV**).
4. Rank documents descending by score and optionally refine $p_t, u_t$ via **Relevance Feedback**.

#### 5. Strengths & Limitations
- **Strengths:** Theoretically principled ranking optimal under the PRP; adapts naturally to user feedback (`Okapi BM25` evolved directly from it).
- **Limitations:** Estimating exact initial relevant-set probabilities without user feedback is difficult; classical models often assume terms are independent.

---

## Subtopic 2: The Probability Ranking Principle (PRP) & Interactive IR

> **Frequency:** **1/4 papers** (`Nov/Dec 2023 Q1b`) + Core Syllabus Theory

### Q2. "What is the probability ranking principle for interactive information retrieval?" *(Nov 2023 — 6 marks)*

#### 💡 Simple Intuition
Suppose a search engine estimates document $D_1$ is **85% likely relevant** and $D_2$ is **40% likely relevant**. Which one MUST appear at Rank #1? Obviously **$D_1$** — that's Robertson's classic **Probability Ranking Principle (PRP)**! *Wait:* what if a user is actively clicking around, refining queries, and reading snippets during a **live interactive session**? If $D_1$ and $D_2$ are exact duplicates, $D_2$'s *new* usefulness drops to almost 0 once you already read $D_1$! So **Interactive PRP (iPRP)** ranks choices by **Expected Utility minus Effort Cost** across the user's whole interaction history!

![Probability Ranking Principle and Interactive PRP](diagrams/u3_ir_prp_interactive.png)

#### 1. Classical Probability Ranking Principle (Robertson, 1977)
- **Statement:** *"If a reference retrieval system's response to each request is a ranking of the documents in the collection in order of decreasing probability of relevance to the user who submitted the request, where probabilities are estimated as accurately as possible, then the overall effectiveness of the system to its user will be the best obtainable."*
- **Decision-Theoretic Justification (1/0 Loss & Retrieval Costs — Manning §11.2):**
  Let $C_1$ be the cost of **missing a relevant document** (not retrieving when $R=1$) and $C_0$ be the cost of **retrieving a non-relevant document** ($R=0$). Let $P = P(R = 1 \mid d, q)$:
  - Expected loss of **showing** document $d$: $(1 - P) \cdot C_0$
  - Expected loss of **skipping** document $d$: $P \cdot C_1$
  - Under **Bayes Optimal Decision Rule**, retrieve $d$ iff $(1 - P)C_0 < P C_1$, i.e., $P > \frac{C_0}{C_0 + C_1}$. In the symmetric **1/0 loss case** ($C_0 = C_1 = 1$), retrieve iff **$P(R=1 \mid d, q) > 0.5$**, and ranking by decreasing $P$ minimizes total Bayes risk!

#### 2. Why Classical PRP Breaks Down in Interactive Information Retrieval (IIR)
Classical PRP makes three unrealistic static assumptions that fail during real interactive search:
1. **Document Independence Fails:** Relevance of document $d_2$ *depends conditionally* on what the user already read in $d_1$ (redundant documents have lower marginal value).
2. **Static Need Fails:** Users refine queries, click suggested facets, and clarify needs mid-session.
3. **Uniform Cost Fails:** Inspecting a short result snippet, opening a full PDF, or expanding query suggestions incur very different time and cognitive effort costs.

#### 3. Interactive Probability Ranking Principle (iPRP — Fuhr)
To handle multi-step interactive sessions cleanly, the **Interactive PRP (iPRP)** extends Robertson's theorem from ranking static documents to ranking **lists of user choices** (snippets, result cards, clusters, query refinements):
- **Expected Perceived Utility (EPU):** Each presented item is ordered by its **Expected Utility $\div$ Cost**, balancing relevance gain against the user's reading/clicking effort at that step.
- **History-Conditioned Value:** Marginal utility of choice $i$ is conditioned on all previously inspected items ($1 \dots i-1$), penalizing duplicates and encouraging diversity.
- **Session Optimization:** Optimizes user satisfaction over the entire dynamic sequence of search actions rather than a single static snapshot.

---

## Subtopic 3: The Binary Independence Model (BIM)

> **Frequency:** **4/4 papers** (`Nov/Dec 2023 Q1c`, `May/Jun 2024 Q1c`, `Nov/Dec 2024 Q1b`, `Nov/Dec 2025 Q1b`) — **100% GUARANTEED!**

### Q3. "What is the binary independent retrieval model?" *(Nov 2023 [6m], May 2024 [6m], Nov 2024 [6m], Nov 2025 [6m])*

#### 💡 Simple Intuition
How do we turn Robertson's Probability Ranking Principle into an actual scoring formula? The **Binary Independence Model (BIM)** makes two clean simplifying assumptions:
1. **Binary:** Each document is just a checklist of **`1` (word is present)** or **`0` (word is absent)** — ignore how many times the word repeats!
2. **Independence:** Inside relevant documents (and inside non-relevant documents), words occur **independently** like separate coin flips!
With those two tricks + Bayes' Theorem, every matching query word simply gets a **Log-Odds Weight $c_t$**, and you just **add them up** to score any document!

![Binary Independence Model RSV Derivation and Numerical Example](diagrams/u3_ir_bim_rsv.png)

#### 1. Core Assumptions & Notation (Manning §11.3)
- Document $d$ is modeled as a binary vector $\vec{x} = (x_1, x_2, \dots, x_M)$ where $x_t = 1$ if term $t \in d$, else $x_t = 0$.
- Query $q$ is similarly $\vec{q} = (q_1, q_2, \dots, q_M)$ with $q_t \in \{0, 1\}$.
- **Independence Assumption:** Terms are statistically independent conditioned on relevance ($R = 1$ or $R = 0$).
- Define per-term probabilities:
  - $p_t = P(x_t = 1 \mid R = 1, \vec{q})$ *(probability term $t$ appears in a **relevant** doc)*
  - $u_t = P(x_t = 1 \mid R = 0, \vec{q})$ *(probability term $t$ appears in a **non-relevant** doc)*

#### 2. Complete Step-by-Step Derivation of Retrieval Status Value ($\text{RSV}_d$)
1. **Rank by Odds using Bayes' Theorem:**
   $$O(R = 1 \mid \vec{x}, \vec{q}) = \frac{P(R = 1 \mid \vec{q})}{P(R = 0 \mid \vec{q})} \cdot \frac{P(\vec{x} \mid R = 1, \vec{q})}{P(\vec{x} \mid R = 0, \vec{q})}$$
   Drop prior odds $\frac{P(R=1 \mid \vec{q})}{P(R=0 \mid \vec{q})}$ because it is constant for all documents given query $\vec{q}$.
2. **Apply Term Independence Assumption:**
   $$\text{Score}(\vec{x}) = \prod_{t=1}^{M} \frac{p_t^{x_t}(1 - p_t)^{1 - x_t}}{u_t^{x_t}(1 - u_t)^{1 - x_t}}$$
3. **Take Logarithm & Separate Present ($x_t=1$) vs Absent ($x_t=0$) Terms:**
   $$\text{RSV}_d = \sum_{t: x_t = 1} \log \frac{p_t}{u_t} + \sum_{t: x_t = 0} \log \frac{1 - p_t}{1 - u_t}$$
4. **Restrict to Query Terms ($q_t = 1$, assuming $p_t = u_t$ when $q_t = 0$) & Normalize:**
   Adding and subtracting $\sum_{t: q_t = 1} \log \frac{1 - p_t}{1 - u_t}$ drops query-wide constants, yielding the classic **BIM Retrieval Status Value**:
   $$\text{RSV}_d = \sum_{t:\; x_t = 1 \text{ and } q_t = 1} c_t, \qquad \text{where } c_t = \log \frac{p_t(1 - u_t)}{u_t(1 - p_t)}$$
   Here **$c_t$** is the **log odds ratio weight** of term $t$!

#### 3. Estimating Parameters ($p_t, u_t$) Without & With Feedback
- Suppose out of $N$ total corpus documents, $S$ are known relevant ($s$ contain term $t$), and $df_t$ total documents contain term $t$:
  - Contingency smoothing (adds $0.5$ to avoid division by zero — Robertson–Sparck Jones weight):
    $$p_t = \frac{s + 0.5}{S + 1}, \qquad u_t = \frac{df_t - s + 0.5}{N - S + 1}$$
- **Zero Relevant Docs Known Initially ($S = 0$):** Assuming $p_t$ is constant (say $0.5$) and relevant docs are tiny relative to $N$:
  $$c_t \approx \log \frac{N - df_t}{df_t} \approx \log \frac{N}{df_t} = \text{IDF}_t$$
  Thus, **BIM mathematically recovers Inverse Document Frequency (IDF)**!

#### 4. Worked Numerical Example (Copy-Ready for Exam!)
Suppose a corpus has **$N = 100$ documents** with known feedback statistics **$S = 10$ relevant docs**, for query $q = \{\text{quantum}, \text{search}\}$:
- For term $t_1 = \text{quantum}$: appears in $s_1 = 7$ relevant docs and total $df_1 = 20$ docs.
  $$p_1 = \frac{7 + 0.5}{10 + 1} = 0.682, \quad u_1 = \frac{20 - 7 + 0.5}{90 + 1} = 0.148 \implies c_1 = \ln\frac{0.682(1-0.148)}{0.148(1-0.682)} \approx \mathbf{1.95}$$
- For term $t_2 = \text{search}$: appears in $s_2 = 5$ relevant docs and total $df_2 = 28$ docs $\implies c_2 \approx \mathbf{0.85}$.

Now rank three candidate documents:
- **$D_1$** (`"quantum search"` $\to x_1=1, x_2=1$): $\text{RSV}_{D_1} = 1.95 + 0.85 = \mathbf{2.80}$ *(Rank #1)*
- **$D_2$** (`"quantum physics"` $\to x_1=1, x_2=0$): $\text{RSV}_{D_2} = \mathbf{1.95}$ *(Rank #2)*
- **$D_3$** (`"web search"` $\to x_1=0, x_2=1$): $\text{RSV}_{D_3} = \mathbf{0.85}$ *(Rank #3)*

#### 5. Strengths & Limitations
- **Strengths:** Clean theoretical link between Bayes probability and IDF; supports seamless iterative relevance feedback.
- **Limitations:** Ignores **term frequency (TF)** (`1` count scores equal to `50` counts), ignores **document length**, and assumes strict **term independence**. *(All fixed by Okapi BM25!)*

---

## Subtopic 4: Term Frequency, Inverse Document Frequency & Vector Space Model

> **Frequency:** **1/4 papers** (`May/Jun 2024 Q1b`)

### Q4. "Define the following with respect to Information Retrieval: i) Vector Space Model ii) Term Frequency iii) Inverse Document Frequency" *(May 2024 — 6 marks)*

#### 💡 Simple Intuition
Instead of thinking in probabilities, the **Vector Space Model (VSM)** turns every document and query into an **arrow (vector)** in word-space! If a document arrow and your query arrow point in almost the **exact same direction** (small angle $\theta$, cosine close to `1.0`), it ranks #1! Each arrow's coordinate along a word axis uses two numbers: **TF** (how obsessed this document is with the word) $\times$ **IDF** (how rare and special the word is across the whole library!).

![Vector Space Model Term Frequency and Inverse Document Frequency](diagrams/u3_ir_vsm_tfidf.png)

#### i) Vector Space Model (VSM — Salton, 1975)
- **Definition:** An algebraic IR model that represents both documents and queries as **multi-dimensional vectors** in a vocabulary space $\mathbb{R}^{|V|}$, where each axis corresponds to a unique index term $t$.
- **Similarity Ranking (Cosine Similarity):** Documents are ranked by the cosine of the angle between document vector $\vec{d}$ and query vector $\vec{q}$ (naturally normalizing for document length):
  $$\text{Sim}(\vec{d}, \vec{q}) = \cos(\theta) = \frac{\vec{d} \cdot \vec{q}}{\lVert\vec{d}\rVert \, \lVert\vec{q}\rVert} = \frac{\sum_{t=1}^{|V|} w_{t,d} \, w_{t,q}}{\sqrt{\sum_{t} w_{t,d}^2} \, \sqrt{\sum_{t} w_{t,q}^2}}$$
- **Significance:** Enables partial matching, continuous relevance ranking, and geometric relevance feedback (Rocchio).

#### ii) Term Frequency ($\text{TF}$)
- **Definition:** The **local importance weight** measuring how frequently term $t$ occurs within a single document $d$, denoted $tf_{t,d}$.
- **Why Log-Sublinear Scaling Is Used:** A document mentioning `"quantum"` 100 times isn't $100\times$ more relevant than one mentioning it once. Log-normalized TF dampens repetitive term stuffing:
  $$w^{\text{TF}}_{t,d} = \begin{cases} 1 + \log_{10}(tf_{t,d}) & \text{if } tf_{t,d} > 0 \\ 0 & \text{otherwise} \end{cases}$$

#### iii) Inverse Document Frequency ($\text{IDF}$)
- **Definition:** The **global discriminative weight** measuring how rare or informative a term $t$ is across the entire collection of $N$ documents, based on its **Document Frequency ($df_t$)** (number of documents containing $t$):
  $$\text{IDF}_t = \log_{10}\left(\frac{N}{df_t}\right)$$
- **Intuition:** High-frequency stopwords (like `"the"`, `"is"`) appear in nearly every document ($df_t \approx N \implies \text{IDF}_t \approx 0$), receiving almost zero weight, whereas rare domain keywords (e.g., `"Okapi"`) appear in few docs ($df_t \ll N \implies$ huge $\text{IDF}_t$).
- **Combined TF-IDF Score:** $w_{t,d} = \text{TF}_{t,d} \times \text{IDF}_t$. *(Example: For $N=1000$, if `"quantum"` appears $10$ times in $D_1$ and in $df=10$ docs overall, $w = (1 + \log_{10} 10) \times \log_{10}(1000/10) = 2 \times 2 = \mathbf{4.0}$, while `"the"` gets $0.0$.)*

---

## Subtopic 5: Appraisal & Probabilistic Extensions — Tree Dependencies, Okapi BM25, BM25F & Relevance Feedback

> **Syllabus Coverage Topic** *(Unit III Syllabus lines 4–7 — Essential Gap Preparation & Foundation of Modern Search Engines!)*

### Expected / Syllabus Question: "Explain limitations of BIM and discuss probabilistic extensions: Tree-structured term dependencies, Okapi BM25, Relevance Feedback, and BM25F Field Weights." *(Expected 6–8 marks)*

#### 💡 Simple Intuition
While BIM proved probability works in IR, it was too simple for real websites (`1` occurrence = `50` occurrences, long books unpenalized, phrases like `"New York"` treated as unrelated!). Researchers fixed every gap cleanly: **Tree Dependencies** link co-occurring word pairs; **Okapi BM25** caps repeated words (`TF saturation`) and adjusts for document length; **BM25F** gives extra importance to words found in the **Title** vs Body; and **Relevance Feedback** learns from what the user actually clicks!

![Probabilistic Extensions Okapi BM25 BM25F Tree Dependencies and Feedback](diagrams/u3_ir_bm25_extensions.png)

#### 1. Appraisal of Classical Probabilistic Models
- Classical BIM captures term rarity nicely ($\log\frac{N-df_t}{df_t}$), **but** fails in real search because it ignores: (1) correlated phrases, (2) multiple word occurrences (**TF**), (3) varying document lengths (**Length Normalization**), and (4) structured HTML sections (title vs body).

#### 2. Key Extensions (From Manning §11.4 & SPPU Syllabus)
1. **Tree-Structured Dependencies Between Terms:**
   - Relaxes BIM's independence assumption using a **maximum spanning tree (Chow–Liu tree)** over terms, modeling conditional dependencies $P(x_t \mid x_{\text{parent}(t)}, R)$. Captures phrases (e.g., `"New"` $\to$ `"York"`), though parameter estimation on sparse data is tricky.
2. **Okapi BM25 (Best Match 25 — Non-Binary Probabilistic Model):**
   - Incorporates both **non-linear TF saturation** ($k_1$) and **document length normalization** ($b$):
     $$\text{Score}_{\text{BM25}}(d, q) = \sum_{t \in q} \text{IDF}_t \cdot \frac{tf_{t,d} \, (k_1 + 1)}{tf_{t,d} + k_1 \left((1 - b) + b \frac{L_d}{L_{\text{avg}}}\right)}$$
   - **$k_1 \in [1.2, 2.0]$:** Controls TF saturation (repeating `"car"` 50 times yields diminishing score boost!).
   - **$b \in [0, 1]$ (typically $0.75$):** Penalizes overly long rambling documents ($L_d > L_{\text{avg}}$) without hurting concise focused matches.
3. **Field Weights — BM25F:**
   - Designed for structured documents (web pages, emails) having separate weighted fields (e.g., `Title` weight $w_{\text{title}} = 5$, `Anchor` $w_{\text{anchor}} = 3$, `Body` $w_{\text{body}} = 1$).
   - **Key Detail:** BM25F combines normalized term frequencies across fields **into one pseudo-frequency FIRST**, and then applies the non-linear BM25 saturation function *once* (avoiding excessive saturation bias from short title fields).
4. **Probabilistic Relevance Feedback (Manual & Pseudo-Relevance Feedback):**
   - After showing top-ranked results, either the user marks relevant docs (**explicit feedback**) or the system assumes the top $K$ results are relevant (**pseudo-relevance feedback**). New counts ($S, s$) re-estimate $(p_t, u_t)$ via Robertson–Sparck Jones equations and pull in top expansion keywords for a sharper re-ranking!

---

## Subtopic 6: Bayesian Network Approaches to IR

> **Frequency:** **3/4 papers** (`Nov/Dec 2023 Q2b`, `Nov/Dec 2024 Q2b`, `Nov/Dec 2025 Q2b`) — **VERY HIGH PRIORITY!**

### Q5. "State and explain different types of Bayesian networks?" *(Nov 2023 [6m], Nov 2024 [6m], Nov 2025 [6m])*

#### 💡 Simple Intuition
A **Bayesian Network** is a visual arrow-map (**Directed Acyclic Graph / DAG**) showing **"what influences what"** along with probability tables! For example: in IR, **Documents** activate **Index Terms**, which satisfy **Query Conditions**, which satisfy the **User's Information Need** (`Docs -> Terms -> Queries -> Intent`). Instead of computing messy probabilities everywhere blindly, different Bayesian network variants let search engines handle simple fast classification (**Naive Bayes**), time-changing user sessions (**Dynamic Bayes Nets**), cause-effect links (**Causal Nets**), and utility-optimal rankings (**Influence Diagrams**)!

![Bayesian Networks Types and Inference Network DAG in IR](diagrams/u3_ir_bayesian_networks.png)

#### 1. What Is a Bayesian Network?
- A **Bayesian Network** (also called Belief Network or Bayes Net) is a probabilistic graphical model represented by a pair $(G, \Theta)$:
  - **$G = (V, E)$:** A **Directed Acyclic Graph (DAG)** whose nodes $V$ represent random variables and directed edges $E$ encode direct conditional dependencies (no cycles allowed).
  - **$\Theta$ (CPTs):** A **Conditional Probability Table (CPT)** at every node specifying $P(X_i \mid \text{Parents}(X_i))$, giving joint probability $P(X_1, \dots, X_n) = \prod_i P(X_i \mid \text{Parents}(X_i))$.

#### 2. Four Primary Types of Bayesian Networks
1. **Naive Bayesian Network (Naive Bayes):**
   - Star-shaped tree topology where a single parent node (e.g., class label or relevance) points independently to all child feature/term nodes ($X_i$ conditionally independent given $Y$). Ultra-fast for **text classification & spam filtering**.
2. **Dynamic Bayesian Network (DBN):**
   - Extends static DAGs across sequential time steps ($t - 1 \to t \to t + 1$). In IR, DBNs model **evolving user click behavior**, multi-turn search sessions, and temporal document relevance.
3. **Causal Bayesian Network:**
   - Directed edges $X \to Y$ strictly represent **true cause-and-effect relationships** rather than mere statistical correlation (enabling counterfactual reasoning like *"Would clicking rank #1 cause relevance?"*).
4. **Influence Diagram (Decision Network):**
   - Generalizes Bayesian networks by adding **Decision nodes** (rectangles) and **Utility/Payoff nodes** (diamonds) alongside chance nodes, choosing optimal retrieval or recommendation actions maximizing expected utility.

#### 3. Classical Bayesian Network Models Specific to IR
- **Turtle & Croft's Bayesian Inference Network Model (1991):**
  Four-layer DAG modeling retrieval as probabilistic inference: **Document Nodes ($d_i$) $\to$ Term/Concept Nodes ($t_j$) $\to$ Query Concept Nodes ($q_k$) $\to$ Information Need Node ($I$)**. Computing $P(I \mid d_i)$ unifies keyword matching, Boolean operators, anchor links, and citation signals cleanly!
- **Ribeiro-Neto & Muntz's Belief Network Model:**
  Uses a symmetric index-term concept space where both document nodes and query nodes depend conditionally on term nodes, avoiding asymmetric edge restrictions and cleanly subsuming Vector Space similarity.
- **Inference Modes:** **Exact Inference** (exact marginalization — infeasible at huge web scale) vs **Approximate Inference** (Monte Carlo / MCMC sampling for million-doc corpora).

---

## Subtopic 7: Language Models for Information Retrieval (Types, Finite Automata, Multinomial Ranking, DFR & Passage Retrieval)

> **Frequency:** **5 total hits across ALL 4 papers!**
> - *"What is language modeling approach to information retrieval?"* *(Nov/Dec 2023 Q2a — 6m)*
> - *"Explain language models?"* *(Nov/Dec 2023 Q2c — 6m)*
> - *"Explain types of language models?"* *(Nov/Dec 2024 Q1c — 6m, Nov/Dec 2025 Q1c — 6m)*

### Q6 & Q7. "What is the language modeling approach to IR? Explain language models and their types (with ranking, DFR & passage retrieval)."

#### 💡 Simple Intuition
Old IR asks: *"Does document $D$ contain my query words?"* **Language Modeling IR** flips the question upside down like an author game: imagine every document $D$ in your database is a little **word-spitting robot (Finite Automaton $M_D$)** loaded with the exact vocabulary mix of that document! When you type query **`"click frog"`**, the search engine checks every document's robot and asks: **"Which document's robot has the highest chance of accidentally typing out `"click frog"`?"** Whichever document is most likely to *generate* your query ranks #1 (**Query Likelihood Model**)!

![Language Models for IR Finite Automaton Types Query Likelihood DFR Passage](diagrams/u3_ir_language_models.png)

#### 1. What Is a Language Model & Finite Automaton Representation? (Manning §12.1–12.2)
- **Language Model ($M$):** A statistical probability distribution $P(s \mid M)$ over word sequences $s = w_1 w_2 \dots w_k$ representing how likely a piece of text is to occur in a language or document.
- **Probabilistic Finite-State Automaton (FSA):**
  - Each document $D$ is modeled as a **one-state probabilistic finite automaton $M_D$** (state $q_1$) with a self-loop over the vocabulary $V$ and an exit transition to `STOP`.
  - On each step, $M_D$ emits word $t$ drawn from a **multinomial distribution** over $V$ (parameterized by Maximum Likelihood Estimation $\hat{P}_{\text{MLE}}(t \mid M_D) = \frac{tf_{t,D}}{L_D}$).

#### 2. Types of Language Models *(Directly answers Nov 2024 Q1c & Nov 2025 Q1c!)*
1. **Statistical N-Gram Language Models (Word-Order Hierarchy):**
   - **Unigram Model ($N=1$):** Assumes word generation is independent ($\prod_i P(w_i)$) — most common in IR because search queries are short!
   - **Bigram ($N=2$) & Trigram ($N=3$) Models:** Predict each word conditioned on previous $N-1$ words ($P(w_i \mid w_{i-1})$ or $P(w_i \mid w_{i-2} w_{i-1})$) via Markov assumption.
2. **Retrieval Generative Directions (Manning §12.2):**
   - **Query Likelihood Model:** Ranks documents by $P(Q \mid M_D)$ (*probability that document $D$'s model generated query $Q$*) — baseline standard in LM-IR!
   - **Document Likelihood Model:** Treats the query/need as a generative model $M_Q$ and computes $P(D \mid M_Q)$.
   - **Model Comparison / KL-Divergence Model:** Builds *both* query language model $M_Q$ and document model $M_D$, ranking documents by smallest Kullback–Leibler divergence $D_{\text{KL}}(M_Q \parallel M_D)$ (naturally supporting pseudo-relevance feedback).
3. **Formal / Grammar Language Models:** Rule-based regular & context-free grammars modeled by finite automata.
4. **Neural / Contextual Language Models:** Dense embedding predictors (Word2Vec, RNN/LSTM, BERT/Transformers) learning continuous semantic contexts without manual $N$-gram tables.

#### 3. Ranking with Query Likelihood & Smoothing (With Worked Numerical Example!)
Using Bayes' rule with uniform prior $P(D)$: $\text{Rank} \propto P(Q \mid M_D) = \prod_{t \in Q} P(t \mid M_D)$.
- **Why Smoothing Is Mandatory:** If a single query word has count $0$ in $D$, MLE gives $0$ and crashes the entire product $\prod_t P(t \mid M_D) = 0$!
- **Jelinek–Mercer Linear Interpolation Smoothing:** Blends document probability with background corpus collection probability $P(t \mid M_C)$:
  $$\hat{P}(t \mid M_D) = \lambda \, \frac{tf_{t,D}}{L_D} + (1 - \lambda) \, \frac{cf_t}{L_C} \qquad (\lambda \in (0, 1))$$
  *(Dirichlet Prior Smoothing uses $\hat{P}(t \mid M_D) = \frac{tf_{t,D} + \mu P(t \mid M_C)}{L_D + \mu}$, naturally adjusting smoothing strength by document length!)*

- **Worked Numerical Calculation:**
  Query $Q = \text{"click frog"}$, smoothing $\lambda = 0.5$, collection probabilities $P(\text{click} \mid M_C) = 0.04, \; P(\text{frog} \mid M_C) = 0.02$:
  - **$D_1$** ($P_{\text{MLE}}(\text{click} \mid D_1)=0.20, \; P_{\text{MLE}}(\text{frog} \mid D_1)=0.10$):
    - $\hat{P}(\text{click} \mid D_1) = 0.5(0.20) + 0.5(0.04) = 0.12$, $\; \hat{P}(\text{frog} \mid D_1) = 0.5(0.10) + 0.5(0.02) = 0.06$
    - $P(Q \mid M_{D_1}) = 0.12 \times 0.06 = \mathbf{0.0072}$ *(Rank #1!)*
  - **$D_2$** ($P_{\text{MLE}}(\text{click} \mid D_2)=0.10$, `"frog"` missing $\implies 0.00$):
    - $\hat{P}(\text{click} \mid D_2) = 0.5(0.10) + 0.5(0.04) = 0.07$, $\; \hat{P}(\text{frog} \mid D_2) = 0.5(0) + 0.5(0.02) = 0.01$
    - $P(Q \mid M_{D_2}) = 0.07 \times 0.01 = \mathbf{0.0007}$ *(Saved from zero crash, Rank #2!)*

#### 4. Additional Unit III Syllabus Subtopics
- **Divergence from Randomness (DFR — Amati & van Rijsbergen):** Information-theoretic model scoring terms high when their occurrence frequency inside document $d$ **strongly diverges from a random collection baseline** (measured via Poisson/Bose–Einstein randomness models + information gain normalization).
- **Passage Retrieval & Ranking:** Because long documents (e.g., books or manuals) talk about many topics, their overall unigram scores dilute a small relevant section. **Passage Retrieval** splits documents into fixed or sliding passages (paragraphs/windows), scores each passage individually using LM or BM25, and ranks documents by their **highest-scoring passage** (crucial for Question Answering & RAG systems!).

---

## Subtopic 8: Problems Associated with N-Gram Models & How They Are Handled

> **Frequency:** **1/4 papers** (`May/Jun 2024 Q2a`)

### Q8. "List the problems associated with n-gram. Explain how these problems are handled." *(May 2024 — 6 marks)*

#### 💡 Simple Intuition
An **N-gram model** predicts the next word by only peeking at the last $N-1$ words using lookup count tables. It's like trying to finish someone's sentence using a tiny memory notepad: (1) if a valid word pair (`"eat salad"`) never showed up in training text, the table says **$0\%$ chance** and crashes the whole sentence! (2) peeking further back (e.g., 5 words back) explodes memory into **trillions of rows ($V^N$)**, and (3) a short window forgets who started the sentence 20 words ago!

![Problems Associated with N-Gram Models and Smoothing Solutions](diagrams/u3_ir_ngram_smoothing.png)

#### 1. Four Major Problems with N-Gram Models
1. **Zero Probability / Data Sparsity Problem:** Many grammatically valid word sequences never appear in finite training corpora ($C(w_{i-1}, w_i) = 0$). Since sentence likelihood multiplies probabilities ($\prod_i P(w_i \mid w_{i-N+1}^{i-1})$), a single unseen bigram collapses the entire sentence score to **$0$**!
2. **Exponential Memory & Storage Explosion ($O(V^N)$):** For vocabulary size $V = 50,000$, possible bigrams total $2.5 \times 10^9$ and trigrams reach **$1.25 \times 10^{14}$**, mostly containing zeros.
3. **Lack of Long-Range Dependencies:** An $N$-gram model uses a fixed short Markov window ($N-1$ words), missing subject-verb agreement or topic references separated by 10+ words.
4. **Out-of-Vocabulary (OOV) & Domain Sensitivity:** Novel words, typos, or new slang break lookup counts completely.

#### 2. How These Problems Are Handled (With Worked Numerical Proof!)
1. **Smoothing Techniques (Fixes Zero Probability / Sparsity):** Shaves tiny probability mass off frequent N-grams and redistributes it to unseen events:
   - **Laplace (Add-One) Smoothing:** Adds $1$ to every possible count:
     $$P_{\text{Laplace}}(w_i \mid w_{i-1}) = \frac{C(w_{i-1}, w_i) + 1}{C(w_{i-1}) + V}$$
     *Numerical Check:* Suppose `"eat"` occurs $10$ times, `"eat salad"` occurred $0$ times, and vocabulary $V = 1000$. Unsmoothed MLE $= 0/10 = \mathbf{0}$ (crash!), whereas Laplace gives $\frac{0+1}{10+1000} = \frac{1}{1010} \approx \mathbf{0.00099}$ (safe non-zero!). *(Add-$k$ / Lidstone uses $\alpha < 1$ to steal less mass from frequent words.)*
   - **Good–Turing Estimation:** Uses frequency-of-singletons ($N_1$, N-grams seen once) to accurately estimate probability mass for unseen events ($N_0$).
   - **Kneser–Ney Smoothing (Gold Standard):** Uses **absolute discounting** plus **continuation probability** (how diverse a word's preceding contexts are).
2. **Backoff & Linear Interpolation (Fixes Rare Contexts):**
   - **Katz Backoff:** Checks trigram first; if count $= 0$, falls back (with discounted weight) to bigram, then unigram.
   - **Linear Interpolation:** Always blends all orders together: $\hat{P} = \lambda_3 P_{\text{trigram}} + \lambda_2 P_{\text{bigram}} + \lambda_1 P_{\text{unigram}}$ ($\sum \lambda_i = 1$).
3. **`<UNK>` Mapping & Table Pruning (Fixes OOV & Memory):** Maps rare/new tokens to `<UNK>` and drops ultra-low-frequency N-grams before deployment.
4. **Neural Language Models & Subwords (Fixes Long-Range & $V^N$ Limits):** Replaces giant count tables with dense vector embeddings, RNNs/LSTMs, and **Transformer attention** (captures full document context directly).

---

## Subtopic 9: Challenges in Natural Language Processing (`Q2` Unit III Slot)

> **Frequency:** **3/4 papers** (`May/Jun 2024 Q2b`, `Nov/Dec 2024 Q2a`, `Nov/Dec 2025 Q2a`) — **VERY HIGH PRIORITY!**

### Q9. "List and explain the challenges in Natural language processing." *(May 2024 [4m], Nov 2024 [6m], Nov 2025 [6m])*

#### 💡 Simple Intuition
Computers love strict, unambiguous code like Python (`x = 5`). Human language is the exact opposite: one word (`"bank"`) means two totally different places, one sentence (`"I saw the man with a telescope"`) means two different scenes, and saying `"Oh great, another bug!"` means the exact opposite of `"great"`! Understanding human text in IR and NLP requires solving **ambiguity, context, slang, multiple languages, and common sense**!

![Challenges in Natural Language Processing](diagrams/u3_ir_nlp_challenges.png)

#### Six Key Challenges in NLP & IR (With Concrete Examples)
1. **Ambiguity (Lexical, Syntactic & Referential):**
   - *Lexical Ambiguity:* Same word has multiple senses (polysemy/homonymy) — e.g., `"bank"` (river bank vs financial bank) or `"apple"` (fruit vs tech company).
   - *Syntactic (Structural) Ambiguity:* One sentence allows multiple parse trees — e.g., *"The police shot the thief with a rifle"* (did the police use the rifle, or was the thief holding one?).
   - *Referential / Anaphoric Ambiguity:* Pronouns with unclear targets — e.g., *"Alice told Maya she won."* (who is *she*?).
2. **Context & Pragmatic Dependency:**
   - Meaning shifts dramatically based on speaker intent, situation, and sarcasm — e.g., *"Can you pass the salt?"* is a polite request, not a question about physical ability; *"Yeah, right!"* reverses literal affirmation.
3. **Linguistic Variability, Slang & Idioms:**
   - Endless synonym expressions (`"costly" / "expensive" / "pricey"`), non-compositional idioms (*"kick the bucket"* has nothing to do with buckets!), social-media slang, emojis, and abbreviations (`"gr8"`, `"b4"`).
4. **Multilingualism & Code-Mixing:**
   - Thousands of languages worldwide with completely different scripts, morphology (agglutinative vs analytic), and grammar — plus real-world search queries mix languages freely (e.g., *Hinglish*: `"best phone under 15k sasta aur acha"`).
5. **Data Sparsity & Domain Adaptation:**
   - Low-resource languages and specialized fields (clinical medicine, regional law) lack clean annotated corpora; NLP search models trained on Wikipedia degrade sharply on noisy tweets or doctors' shorthand notes.
6. **Common-Sense World Knowledge & Noisy Input:**
   - Resolving references often requires physical world intuition (*"The trophy didn't fit in the brown suitcase because it was too big"* $\to$ *it* = trophy; changing *"big"* to *"small"* flips *it* to suitcase — Winograd Schema!). Real queries also contain misspellings and grammatical fragments.

---

## Subtopic 10: Different Levels of NLP with Examples (`Q2` Unit III Slot)

> **Frequency:** **3/4 papers** (`May/Jun 2024 Q2c`, `Nov/Dec 2024 Q2c`, `Nov/Dec 2025 Q2c`) — **VERY HIGH PRIORITY!**

### Q10. "Explain with suitable example different levels of NLP." *(May 2024 [6m], Nov 2024 [6m], Nov 2025 [6m])*

#### 💡 Simple Intuition
How does a machine turn raw voice/text into true understanding? It climbs **7 clean staircase steps** from bottom to top: first hearing **sounds** (Phonology), splitting words into **root pieces** like `un- + happy` (Morphology), tagging **Parts of Speech** (Lexical), checking **grammar tree** (Syntax), understanding **literal meaning** (Semantics), linking across **multiple sentences** (Discourse), and finally catching **real-world intent** (Pragmatics)!

![Seven Levels of Natural Language Processing with Running Example](diagrams/u3_ir_nlp_levels.png)

#### The 7 Levels of NLP (Traced with One Running Example!)
**Running Example Text:** *"She bought an unhappy dog's toy. It barked loudly!"*

| Level | Name | What It Analyzes | Concrete Example Trace & IR Role |
| :---: | :--- | :--- | :--- |
| **1** | **Phonological (Phonetic)** | Speech sounds, phonemes, pronunciation, acoustic waves $\to$ text | Voice query sound `"b-aw-t"` $\to$ word **`bought`** *(Crucial for Voice Search & Spoken Audio IR!)* |
| **2** | **Morphological** | Internal structure of words: roots, prefixes, suffixes (**morphemes**) | **`unhappy`** $\to$ `un-` (*negation*) + `happy`; **`dog's`** $\to$ `dog` + possessive `'s` *(Powering **Stemming & Lemmatization** in IR!)* |
| **3** | **Lexical** | Individual word tokens, dictionary lookup & **Part-of-Speech (POS)** tags | `She` (PRON), `bought` (VERB), `dog` (NOUN), `loudly` (ADV) *(Enables noun/verb weighting & stopword removal)* |
| **4** | **Syntactic (Syntax)** | Grammatical rules, word order & **Parse Trees** | `[NP She] [VP bought [NP an unhappy dog's toy]]` *(Distinguishes `"dog bites man"` vs `"man bites dog"`!)* |
| **5** | **Semantic** | Literal word/sentence meaning & **Word-Sense Disambiguation** | `bought` = commercial purchase, `toy` = play object *(Distinguishes `"bank"` = river vs finance)* |
| **6** | **Discourse** | Relationships & co-reference across **multiple sentences** | Sentence 2 **`"It"`** resolves back to **`"the dog"`** (not `"the toy"`, since toys don't bark!) *(Coreference resolution)* |
| **7** | **Pragmatic** | Real-world **intent, tone, sarcasm & background context** | Reviewer actually complains/describes pet behavior; query *"iPhone battery dead fix"* intends **repair guides**, not history! |

*(Quick Memory Trick for Exam Order: **P**lease **M**ake **L**ittle **S**entences **S**peak **D**eeply & **P**ractically $\to$ **P**honological, **M**orphological, **L**exical, **S**yntactic, **S**emantic, **D**iscourse, **P**ragmatic!)*

---

## 📊 Unit III Master Comparison Cheat Sheet (Quick Revision)

| Model / Concept | Core Idea | Key Formula / Output Rule | Pros / Cons | Papers Asked |
| :--- | :--- | :--- | :--- | :--- |
| **Probabilistic Retrieval** | Rank docs by relevance probability | Bayes Odds: $\frac{P(R=1 \mid d,q)}{P(R=0 \mid d,q)}$ | Principled uncertainty handling; needs term estimates | **4/4 papers** |
| **PRP & Interactive PRP** | Optimal static vs dynamic utility rank | Static: $P > \frac{C_0}{C_0+C_1}$; iPRP: max EPU | Classical assumes independence; iPRP handles sessions | **Nov 2023** |
| **Binary Independence (BIM)** | Binary vector + independent terms | $\text{RSV}_d = \sum c_t, \; c_t = \log\frac{p_t(1-u_t)}{u_t(1-p_t)}$ | Naturally derives IDF; ignores TF & length | **4/4 papers** |
| **VSM, TF & IDF** | Geometry angle + TF $\times$ IDF weights | $\cos\theta = \frac{\vec{d}\cdot\vec{q}}{\lVert\vec{d}\rVert\lVert\vec{q}\rVert}$, $\text{IDF}=\log\frac{N}{df_t}$ | Fast partial matching; ignores word order | **May 2024** |
| **Okapi BM25 / BM25F** | Saturated TF + length norm + fields | Params $k_1$ (TF cap), $b$ (length norm) | Modern search gold standard (Lucene/Elastic) | Syllabus Core |
| **Bayesian Networks in IR** | DAG over Docs $\to$ Terms $\to$ Query | Naive, Dynamic (DBN), Causal, Influence; Inference Net | Combines multi-evidence cleanly; slow exact inference | **3/4 papers** |
| **Language Models (LM)** | FSA doc model generates query $Q$ | Query Likelihood: $P(Q \mid M_D) = \prod P(t \mid M_D)$ | Needs collection smoothing (Jelinek–Mercer/Dirichlet) | **4/4 papers** |
| **N-Gram & Smoothing** | Predict next word from $N-1$ history | Add-1: $\frac{C+1}{N+V}$, Good–Turing, Backoff, Kneser–Ney | Fixes zero prob; suffers $V^N$ memory & short context | **May 2024** |
| **NLP Challenges & Levels** | Language barriers & 7-layer pipeline | Lexical $\to$ Syntactic $\to$ Semantic $\to$ Discourse $\to$ Pragmatic | Ambiguity & context dominate IR errors | **3/4 papers** |

---

## ✅ Complete Unit III Coverage Check

| # | Syllabus Subtopic & Verbatim PYQs | Papers Asked | Dedicated Visual Diagram | Covered |
| :---: | :--- | :--- | :--- | :---: |
| 1 | Define and explain Probabilistic Retrieval (+ Probability Review) | Nov 23, May 24, Nov 24, Nov 25 (4/4) | `u3_ir_probabilistic_retrieval.png` | ✅ |
| 2 | Probability Ranking Principle for Interactive IR (+ 1/0 loss & costs) | Nov 2023 Q1b | `u3_ir_prp_interactive.png` | ✅ |
| 3 | Binary Independent Retrieval Model (BIM RSV derivation & example) | Nov 23, May 24, Nov 24, Nov 25 (4/4) | `u3_ir_bim_rsv.png` | ✅ |
| 4 | Vector Space Model, Term Frequency & Inverse Document Frequency | May 2024 Q1b | `u3_ir_vsm_tfidf.png` | ✅ |
| 5 | Tree Dependencies, Okapi BM25, Relevance Feedback & BM25F | Syllabus Topics (Gap) | `u3_ir_bm25_extensions.png` | ✅ |
| 6 | State and explain different types of Bayesian networks in IR | Nov 23, Nov 24, Nov 25 (3/4) | `u3_ir_bayesian_networks.png` | ✅ |
| 7 | Language modeling approach, language models & types (+ DFR, Passage) | Nov 23 (×2), Nov 24, Nov 25 | `u3_ir_language_models.png` | ✅ |
| 8 | Problems associated with N-gram & how they are handled | May 2024 Q2a | `u3_ir_ngram_smoothing.png` | ✅ |
| 9 | Challenges in Natural Language Processing | May 24, Nov 24, Nov 25 (3/4) | `u3_ir_nlp_challenges.png` | ✅ |
| 10 | Explain with suitable example different levels of NLP | May 24, Nov 24, Nov 25 (3/4) | `u3_ir_nlp_levels.png` | ✅ |
