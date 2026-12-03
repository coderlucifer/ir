# 🎯 IR Unit V: Complete Exam-Ready Guide (Simple & Full-Length)
### Web Retrieval and Web Crawling (SPPU B.E. AI & DS — Information Retrieval `417524 B` | Q5 / Q6 = 17–18 Marks)

> [!TIP]
> **Written specifically to fill a 6-to-10-mark SPPU university answer sheet while staying 100% easy to understand!** Each question starts with a quick 20-second plain-English intuition and its visual diagram, followed by a complete, well-structured **Definition $\to$ Need $\to$ Detailed Working/Points $\to$ Formulas with Symbol Meanings $\to$ Worked Example $\to$ Advantages/Limitations & Comparison Table** ready to write directly in your exam booklet.

---

## Step 0: 60-Second Decoder (Quick Plain-English Meaning Before Studying)

| Core Unit V Term | Simple Plain-English Meaning | Everyday Real-Life Analogy |
| :--- | :--- | :--- |
| **Parallel Query / Partitioning** | Split a giant search index across **many computers** so every user gets answers in milliseconds | Giving 1,000 textbook pages to 10 friends so all 10 scan at the exact same time |
| **MapReduce** | Two-stage big-data factory: **Map** creates `(word, 1)` tags; **Reduce** totals matching tags into an index | Counting votes ward-by-ward (`Map`), then summing every ward tally into one winner (`Reduce`) |
| **Cluster vs Distributed SE** | **Cluster** = racks wired inside **1 data center** (fast LAN); **Distributed** = **worldwide** servers (WAN) | Cluster = one massive central kitchen; Distributed = regional branches in India, Europe, and US |
| **PageRank ($PR$)** | Link-voting importance score where links from **popular, selective pages** count far more | A recommendation letter from the Principal counts more than 50 notes from strangers |
| **HITS (Hub & Authority)** | Splits pages into **Authorities** (best original content) and **Hubs** (best curated link directories) | **Authority** = official textbook; **Hub** = senior's blog listing *"Top 10 Must-Read Books"* |
| **Focused Web Crawler** | Smart topic-filtered spider that uses a **classifier** so it only downloads pages on one topic | Visiting a mall and checking *only* electronics shops instead of photographing every aisle |
| **Scrapy vs BeautifulSoup** | **BeautifulSoup** extracts tags from 1 HTML page; **Scrapy** crawls entire websites asynchronously | **BeautifulSoup** = pair of scissors; **Scrapy** = full automated conveyor-belt factory |

---

## Step 1: One-Page Memory Map & SPPU Exam Weightage

Across all 4 SPPU End-Sem papers (`Nov 2023`, `May 2024`, `Nov 2024`, `Nov 2025`), **Q6 repeats almost identically in every paper** (`Python Libraries`, `Web Challenges`, `Focused Web Crawler`), while **Q5 tests PageRank, Search Engine Challenges, MapReduce/Parallel Query, and Simple Ranking Functions**.

![IR Unit V Zero-Confusion One-Page Memory Map](diagrams/u5_ir_easy_cheat_sheet.png)

| Question / Subtopic | Papers Asked | Exam Marks | Key Diagrams / Tables to Include in Exam |
| :--- | :---: | :---: | :--- |
| **Q1. Parallel Query Processing & MapReduce** | `Nov 23 Q5c`, `Nov 25 Q5a` | 6M | Broker $\to$ Shards diagram; `Map -> Shuffle -> Reduce` pipeline |
| **Q2. Search Engine Architectures (Centralized, Cluster, Distributed)** | Syllabus Core | 5M – 6M | Cluster vs Distributed comparison diagram & table |
| **Q3. Challenges Posed by Web & Web Search Engines** | **4/4 Papers** (`Q6b` & `Q5a/b`) | 5M – 8M | Structured 6-point Web Challenges vs Search Challenges lists |
| **Q4. Simple Ranking Functions, Evaluations & HITS** | `Nov 23 Q5b`, `Nov 25 Q6a` | 5M – 6M | Scoring components formula + Hub $\leftrightarrow$ Authority bipartite graph |
| **Q5. PageRank Factors & Solved May 2024 Q5b (`d = 0.7`)** | **4/4 Papers** (6 hits) | 5M – 10M | `A <-> B <-> C` link graph + equation steps + iteration table |
| **Q6. Components of Focused Web Crawlers** | **4/4 Papers** (`Q6c`) | 6M | 8-component Focused Crawler loop + General vs Focused table |
| **Q7. Python Crawling Libraries & Applications** | **4/4 Papers** (5 hits) | 6M | `Scrapy` vs `BeautifulSoup` vs `Selenium` comparison table |

---

## Step 2: 6 Easy 30-Second Pen-and-Paper Exam Diagrams

Draw any of these clean box-and-arrow diagrams neatly beside your written answer — every SPPU examiner awards crisp presentation marks when answers include a neat diagram!

![6 Easy 30-Second Pen-and-Paper Exam Diagrams for IR Unit V](diagrams/u5_ir_easy_exam_sketches.png)

---

## Q1. Parallel IR: "What is parallelism in query processing?" & "Describe MapReduce with example." — `[NOV 23 Q5c & NOV 25 Q5a — 6 Marks Each]`

### Understand in 20 Seconds
- **Why Parallel Query Processing?** A modern web index contains **tens of billions of web pages** (`several terabytes` of inverted lists). If a single computer tried to scan all documents sequentially for every query, each search would take several seconds or minutes! By splitting the index across **dozens or hundreds of worker servers**, a **Query Broker** fans your query out to all workers at once, collects their partial answers, and merges the final Top-10 results in under **200 milliseconds**.
- **Why MapReduce?** Before anyone can search that huge index, the crawler downloads billions of HTML pages that must be parsed, tokenized, and converted into inverted index lists. **MapReduce** splits raw web documents across hundreds of cheap commodity machines: **Map** emits small `(word, docID)` or `(word, 1)` pairs, the framework **Shuffles & Sorts** identical keys together, and **Reduce** adds or merges them into the finished index!

![Parallel Query Processing and MapReduce Worked Example](diagrams/u5_ir_parallel_mapreduce.png)

### Complete Exam-Ready Answer — Part A: Parallelism in Query Processing (`Nov 2023 Q5c — 6M`)

1. **Definition:**
   **Parallel Query Processing** in Information Retrieval refers to dividing search index data and query evaluation tasks across **multiple CPUs, cores, or networked cluster nodes** so that search queries execute concurrently. Its dual goals are minimizing **response time (latency)** for individual users and maximizing **query throughput** (queries answered per second).

2. **Two Core Modes of Parallel Execution:**
   - **Inter-Query Parallelism (Throughput Optimization):** The entire search index is **replicated** across multiple identical servers. Incoming queries from different users are distributed by a Load Balancer across separate replicas so thousands of independent user queries run simultaneously without waiting in a single queue.
   - **Intra-Query Parallelism (Latency Optimization):** A **single user query** itself is broken into sub-tasks executed simultaneously across multiple worker machines (or multi-core threads), and their partial top-ranked lists are merged before returning to the user.

3. **Two Index Partitioning Strategies for Parallel Search:**
   - **Document Partitioning (Horizontal Sharding — Standard in Web Search):**
     - The full corpus of $N$ documents is split evenly across $M$ index servers (for instance, Server 1 indexes Docs `1–1M`, Server 2 indexes Docs `1M–2M`, etc.), and each server builds a **complete local inverted index** strictly for its own subset of documents.
     - **Execution Flow:** When a query arrives at the central **Broker**, the Broker broadcasts the query in parallel to all $M$ shard servers. Each shard computes local relevance scores (e.g., BM25/TF-IDF) and returns only its **local Top-$K$** matches. Finally, the Broker merges all $M$ short lists into the single global Top-$K$ result page.
     - **Pros & Cons:** Highly scalable, balanced workload across nodes, and resilient (if one shard crashes temporarily, results from the other $M-1$ shards still return gracefully).
   - **Term Partitioning (Vertical / Dictionary Splitting):**
     - The vocabulary of unique index words is partitioned across servers (e.g., Server 1 holds posting lists for words starting with `A–M`; Server 2 holds words starting with `N–Z`).
     - **Execution Flow:** For a query `"web crawler"`, the Broker only contacts the two servers owning `"web"` and `"crawler"`, which then pass posting lists across the network to intersect and score documents.
     - **Pros & Cons:** Minimizes unnecessary disk seeks on uninvolved nodes for short queries, **but** suffers from severe workload imbalance (hot words like `"video"` overload one server) and high network bandwidth cost when intersecting massive posting lists across machines.

4. **Advantages of Parallel Query Processing:**
   - Delivers sub-second response times even on multi-terabyte web collections.
   - Enables horizontal scaling using inexpensive commodity Linux hardware instead of expensive supercomputers.
   - Supports fault tolerance via shard replication so hardware failures do not interrupt search availability.

---

### Complete Exam-Ready Answer — Part B: MapReduce with Example (`Nov 2025 Q5a — 6M`)

1. **Definition & Background:**
   **MapReduce** (introduced by Jeffrey Dean and Sanjay Ghemawat at Google, widely implemented in **Apache Hadoop**) is a distributed parallel programming framework designed to process massive unstructured datasets (such as crawled web pages and search logs) reliably across large clusters of commodity computers. Instead of developers manually writing socket code, synchronization locks, and crash recovery logic, programmers only write two simple functions: **`Map()`** and **`Reduce()`**.

2. **Why MapReduce Is Vital in Information Retrieval:**
   - Building an inverted index over billions of web pages is far too slow on a single machine.
   - MapReduce processes data **where it is already stored** on distributed disks (**Data Locality** via HDFS/GFS), avoiding slow network bottlenecks and automatically restarting failed tasks on healthy nodes.

3. **Step-by-Step Working Architecture (5 Phases):**
   - **Step 1 — Input Splitting:** Huge web document collections are automatically sliced into fixed-size blocks (e.g., 64 MB or 128 MB splits) distributed across worker machines.
   - **Step 2 — Map Phase (`Map(docID, text) -> list of (key, value)`):** Each Mapper worker reads its local document split, tokenizes words (removing stopwords/stemming if needed), and emits intermediate **`(key, value)`** pairs for every word encountered.
   - **Step 3 — Combiner (Optional Local Pre-Aggregation):** Before sending data over the network, a mini-Reducer runs locally on each Mapper node to combine duplicate words from the same split, drastically cutting network traffic.
   - **Step 4 — Shuffle & Sort Phase:** The MapReduce engine hashes and transfers all intermediate pairs over the network so that **all values sharing the exact same key land together in sorted order** on the same Reducer machine (`key -> [val1, val2, val3...]`).
   - **Step 5 — Reduce Phase (`Reduce(key, values_list) -> final output`):** Each Reducer iterates through its assigned keys, sums counts or merges document IDs into sorted posting lists, and writes the final output to distributed storage.

4. **Complete Worked IR Example (Building Word Counts / Inverted Index):**
   Suppose we have two small crawled web documents to process across two Mappers:
   - **Input Data:**
     - `Doc 1`: `"web crawl"`
     - `Doc 2`: `"web search"`
   - **Mapper Execution:**
     - Mapper 1 processes `Doc 1` $\implies$ emits `("web", 1)`, `("crawl", 1)` *(or `("web", D1), ("crawl", D1)` for an inverted index!)*
     - Mapper 2 processes `Doc 2` $\implies$ emits `("web", 1)`, `("search", 1)` *(or `("web", D2), ("search", D2)`)*
   - **Shuffle & Sort Execution (Grouping by Key):**
     - `"crawl"` $\to$ `[1]` $\quad$ *(Index form: `[D1]`)*
     - `"search"` $\to$ `[1]` $\quad$ *(Index form: `[D2]`)*
     - `"web"` $\to$ `[1, 1]` $\quad$ *(Index form: `[D1, D2]`)*
   - **Reducer Execution (Final Aggregated Output):**
     - Reducer sums counts: `("crawl", 1)`, `("search", 1)`, `("web", 2)` *(or outputs complete inverted posting lists ready for querying!)*.

5. **Advantages & Limitations of MapReduce:**
   - **Advantages:** Effortless horizontal scaling to thousands of nodes; automatic fault tolerance (re-executes failed map/reduce workers automatically); hides complex distributed-systems programming behind simple `Map`/`Reduce` functions.
   - **Limitations:** High disk-I/O overhead between Map and Reduce stages makes it unsuitable for **real-time sub-second search queries** (best suited for **offline batch index construction** and PageRank calculation).

---

## Q2. Web Retrieval: Search Engine Architectures (Centralized, Cluster-Based & Distributed) — `[SYLLABUS CORE — 5–6 Marks]`

### Understand in 20 Seconds
Think of how a search service grows as traffic explodes:
1. **Centralized:** Everything sits on **one single computer** — simple for a college website, breaks completely when millions search.
2. **Cluster-Based Architecture:** Hundreds of commodity servers wired inside **one giant data center** on ultra-fast LAN cables acting together behind a Load Balancer (`Broker -> Shards + Replicas`).
3. **Distributed Architecture:** Multiple independent search centers placed across **different continents** (`US`, `India`, `Europe`) linked over WAN/Internet so every user hits the geographically closest site!

![Search Engine Architectures Centralized vs Cluster vs Distributed](diagrams/u5_ir_architectures.png)

### Complete Exam-Ready Answer (6 Marks)

1. **Introduction to Search Engine Architecture:**
   A **Search Engine Architecture** defines how the core components—**Web Crawler, Parser/Indexer, Inverted Index Storage, Query Processor, and Ranker**—are physically deployed and coordinated across hardware to handle data storage size and concurrent user query traffic efficiently.

2. **1. Centralized Architecture (Single-Site / Monolithic):**
   - **Structure:** All search modules (crawler, indexer, storage disk, and query ranker) execute on **one high-capacity server** (or shared-memory multi-CPU machine).
   - **Working:** User queries hit the single server directly, which scans the local inverted index and returns ranked pages.
   - **Advantages:** Zero network serialization overhead, simple software deployment, easy transaction/index consistency.
   - **Limitations:** Hits hardware CPU, RAM, and disk bandwidth ceilings rapidly; suffers from a **Single Point of Failure (SPOF)**—if that machine fails, the entire search engine goes offline.
   - **Best Use Case:** Small intranet portals, digital libraries, or local enterprise collections.

3. **2. Cluster-Based Architecture (Tightly Coupled Single Data Center):**
   - **Structure:** Hundreds or thousands of commodity servers placed in **one data-center facility** connected over ultra-high-speed **Gigabit/10GbE LAN switches**, working logically as one massive search engine.
   - **Key Building Blocks:**
     - **Load Balancer & Query Broker:** Distributes incoming user traffic evenly and coordinates parallel shard execution.
     - **Index Shards (Horizontal Partitioning):** Split the massive web index across multiple rack nodes (`Shard 1..N`) so queries run in parallel and fit cleanly in fast RAM.
     - **Index Replicas:** Maintain identical copies of each shard so both high concurrent traffic and sudden node crashes are absorbed seamlessly without downtime.
   - **Advantages:** Ultra-low internal network latency, near-linear horizontal scalability by adding cheaper servers, and strong fault tolerance through automatic failover to replicas.
   - **Limitations:** Bound to a single geographic facility (vulnerable to regional power/fiber outages and higher latency for overseas users).

4. **3. Distributed Architecture (Loosely Coupled Geo-Distributed / Federated):**
   - **Structure:** Multiple independent search clusters or autonomous local search sites deployed across **geographically separate locations** (North America, Europe, Asia-Pacific) communicating over a **Wide Area Network (WAN / Internet)**.
   - **Two Common Variants:**
     - **Geo-Replicated Global Search (e.g., Google / Bing):** Users are automatically routed via DNS/Anycast to their nearest regional data center for maximum speed.
     - **Federated / Distributed Collection Search:** Separate organizations maintain independent private indexes; a **Global Meta-Broker** selects relevant sites, forwards the query, normalizes disparate scores, and merges results.
   - **Advantages:** Minimizes user round-trip latency worldwide, survives complete regional disasters, and complies with local data-residency laws.
   - **Limitations:** Higher WAN latency during global index synchronization and complex cross-collection score normalization when merging results from heterogeneous sites.

5. **Side-by-Side Architecture Comparison Table:**

| Dimension | Centralized | Cluster-Based | Distributed |
| :--- | :--- | :--- | :--- |
| **Hardware Scope** | Single machine | Many rack nodes in **1 data center** | Multiple autonomous sites across **WAN** |
| **Network Speed** | None (local RAM/bus) | Very fast local **LAN** | Slower **WAN / Internet** links |
| **Data Scale Handled** | Small to Medium (GBs) | Huge (Terabytes / Petabytes) | Planet-scale / Multi-org |
| **Fault Tolerance** | Poor (Single Point of Failure) | High (local shard replicas) | Highest (survives whole-site loss) |
| **Index Consistency** | Trivial | Easy central batch/streaming updates | Complex cross-region synchronization |

---

## Q3. "What are the Main challenges posed by Web?" & "Discuss the challenges involve in web search engine." — `[ASKED IN 4/4 PAPERS!]`

*(Asked in **ALL 4 SPPU papers**: **Q6b [5–6M]** asks **"Main challenges posed by Web"**, and **Q5a/Q5b [5–8M]** asks **"Challenges involved in web search engine"**!)*

### Understand in 20 Seconds
Searching a traditional library database is easy: books have fixed IDs, clean spelling, and never change overnight. The **World Wide Web**, however, has **no central manager**: anyone can publish billions of broken HTML pages, copy articles 1,000 times, delete links tomorrow (`404`), write spam pages full of hidden keywords, and expect search engines to find the truth in **0.2 seconds**!

![Challenges Posed by the Web and Challenges in Web Search Engines](diagrams/u5_ir_web_challenges.png)

### Complete Exam-Ready Answer — Part A: Challenges Posed by the Web Itself (`Q6b` — 4/4 Papers, 5–6M)

1. **Enormous Size & Continuous Exponential Growth:**
   The Web consists of **tens of billions of static and dynamically generated pages**, with millions of new pages created every hour. Because its boundary is practically infinite (especially the **Deep Web** behind forms/databases), no single crawler can ever download or index 100% of the Web completely.

2. **Highly Dynamic & Volatile Content:**
   Unlike static printed books, web content changes continuously. News sites, e-commerce prices, and weather dashboards update every few minutes, while older web pages frequently move or vanish completely (**link rot / `404 Not Found`**), creating a constant **freshness problem** for search indexes.

3. **Unstructured, Heterogeneous & Dirty Data:**
   The Web lacks a strict database schema. Pages mix valid text with **malformed/broken HTML tags**, advertisements, navigation boilerplate, JavaScript-rendered SPA content, PDFs, audio, and videos—making clean text extraction very difficult.

4. **Massive Data Duplication & Mirror Sites:**
   Near-identical copies of news articles, documentation mirrors, scraped blogs, and URL variations carrying session parameters (`?sort=asc`, `?utm_source=...`) bloat crawl budgets, waste disk storage, and frustrate users with repeated results unless filtered via **deduplication (SimHash)**.

5. **Multilingual Diversity & Spider Traps:**
   Documents exist in hundreds of languages and character encodings (UTF-8, regional scripts, mixed slang). Furthermore, poorly designed dynamic websites (such as infinite calendar links `/calendar/2099/12/31...`) generate endless URL combinations called **Spider Traps** that can trap careless crawlers forever.

6. **Decentralized & Hyperlinked Graph Structure:**
   There is no central authority governing link quality. Pages contain broken links, cycles, dangling nodes (pages with no outgoing links), and uneven authority distribution that graph algorithms like PageRank must carefully handle.

---

### Complete Exam-Ready Answer — Part B: Challenges Involved in Web Search Engines (`Q5a/Q5b` — 3/4 Papers, 5–8M)

1. **Web Spam & Adversarial SEO Manipulation:**
   Unlike academic journals, commercial websites actively try to **trick** search ranking algorithms for financial gain using **Keyword Stuffing** (hidden white text on white background), **Cloaking** (showing different text to crawlers vs humans), and **Link Farms** (networks of fake sites artificially inflating PageRank).

2. **Sub-Second Query Latency Under Massive Traffic:**
   Users expect Google-level answers in **under 200 milliseconds**. Scoring billions of inverted lists, checking phrase proximity, fetching snippets, and personalizing results simultaneously for millions of users demands heavy **caching, early termination, and parallel sharding**.

3. **Crawling Politeness vs Index Freshness Tradeoff:**
   If a crawler downloads pages too aggressively from one domain, it can overwhelm and crash the target website (**Denial of Service**); yet if it crawls too politely and slowly, breaking news and updated inventory become stale in search results. Search engines must dynamically schedule revisit rates per site based on change frequency.

4. **Ambiguous, Underspecified & Short User Queries:**
   Average web users enter only **2–3 keywords** without Boolean syntax (`"apple"`, `"java"`, `"python crash"`). A search engine must infer user **intent** (informational vs navigational vs transactional), location, spelling errors (`"Did you mean..."`), and disambiguate polysemous words.

5. **Petabyte-Scale Distributed Storage & Hardware Reliability:**
   Storing, compressing, and updating inverted indexes alongside full Web link graphs across clusters of thousands of machines inevitably produces daily hard-drive and network crashes—requiring robust **replication, checkpointing, and MapReduce fault recovery**.

---

## Q4. "Explain search engine ranking function?" & "Explain Simple Ranking Functions in detail." + HITS & Evaluations — `[NOV 23 Q5b, NOV 25 Q6a & SYLLABUS — 6 Marks]`

### Understand in 20 Seconds
When you search `"best cricket bat"`, thousands of web pages match those words! A **Search Engine Ranking Function** acts like a multi-criteria **judge's scorecard** combining:
1. **Does the page match your words well?** (Text match: TF-IDF / BM25 / Title & Heading boost),
2. **Do other trustworthy websites recommend it?** (Link Authority: PageRank / HITS), and
3. **Is it fresh and clicked happily by users?** (Recency, Page Quality, Click-Through Rate).

Meanwhile, **HITS** (by Jon Kleinberg) is a classic link-based algorithm that scores every topic page with **two numbers**: an **Authority score** *(how good its content is)* and a **Hub score** *(how good its directory links are)*.

![Search Engine Simple Ranking Functions, Ranking Evaluations, and HITS Algorithm](diagrams/u5_ir_ranking_and_hits.png)

### Complete Exam-Ready Answer (6 Marks)

#### Part A: Search Engine & Simple Ranking Functions (`Nov 2023 Q5b & Nov 2025 Q6a`)

1. **Definition:**
   A **Search Engine Ranking Function** is a mathematical scoring function $R(Q, D)$ that computes a numeric **relevance score** for each candidate document $D$ with respect to a user query $Q$. Documents are then sorted in **decreasing order of $R(Q, D)$** so the most accurate, trustworthy, and useful pages appear at Rank `#1, #2, #3`.

2. **Why Simple Ranking Signals Are Divided Into Two Categories:**
   - **Query-Dependent Features:** Depend on *both* the query and the document (e.g., term frequency, IDF rarity, title/anchor match, word proximity). Computed dynamically at query time.
   - **Query-Independent Features:** Static quality metrics inherent to the page regardless of the query (e.g., **PageRank**, domain trust, HTTPS/mobile-friendliness, page freshness). Pre-computed offline for ultra-fast lookup!

3. **Types of Simple Ranking Functions (Step-by-Step Progression):**
   - **1. Simple Coordination Level / Boolean Overlap Ranking:**
     - Counts how many unique query words occur in document $D$ regardless of count or rarity:
       $$\text{Score}_{\text{coord}}(Q, D) = |Q \cap D|$$
     - *Example:* Query has 3 words; a page containing 2 of them gets score `2`. Fast and simple, but misses word frequency and rare-term importance.
   - **2. Simple TF-IDF / Vector Cosine Linear Ranking:**
     - Weights each matching word by its **Term Frequency ($\text{TF}$)** inside $D$ multiplied by its **Inverse Document Frequency ($\text{IDF}$)** across the corpus, normalized by document length:
       $$\text{Score}_{\text{TF-IDF}}(Q, D) = \sum_{t \in Q \cap D} \text{tf}_{t,D} \cdot \log\left(\frac{N}{df_t}\right)$$
     - Rewards documents that mention rare, discriminative query keywords repeatedly without letting short common words (`"the"`, `"is"`) dominate.
   - **3. Zone / Field-Weighted Simple Ranking (HTML Structure Boost):**
     - Assigns higher importance weights $w_{\text{zone}}$ when query words match prominent HTML structural zones:
       $$\text{Score}_{\text{zone}}(Q, D) = 5 \cdot \text{match}(\text{title}) + 3 \cdot \text{match}(\text{anchor}) + 2 \cdot \text{match}(\text{h1}) + 1 \cdot \text{match}(\text{body})$$
   - **4. Practical Combined Search Engine Ranking Function:**
     - Combines text relevance (**BM25** or TF-IDF), **PageRank**, and **Freshness** via tuned weights $w_1, w_2, w_3$:
       $$\text{FinalScore}(Q, D) = w_1 \cdot \text{TextMatch}(Q, D) + w_2 \cdot \text{PageRank}(D) + w_3 \cdot \text{Freshness}(D)$$
     - *Worked Example:* For query `"web crawler"`, suppose `Doc 1` has `TextMatch = 0.80, PageRank = 0.40` ($\text{Score} = 1.20$) and `Doc 2` has `TextMatch = 0.70, PageRank = 0.20` ($\text{Score} = 0.90$). Even though both contain the keywords, **Doc 1 wins Rank #1** due to higher combined authority and text match.

---

#### Part B: Link-Based Ranking — HITS Algorithm & Ranking Evaluations (`Syllabus Topics`)

1. **HITS Algorithm (Hyperlink-Induced Topic Search — Jon Kleinberg, 1998):**
   - Unlike PageRank (which computes one global score over the whole Web), **HITS runs specifically on a query's local neighborhood graph** (a small Root Set of matching pages + pages linking to/from them) and assigns **two scores** to every page $p$:
     - **Authority Score $a(p)$:** Measures how valuable and trusted the page's *content* is. A page is a strong **Authority** if **many high-quality Hubs point to it**:
       $$a(p) = \sum_{q:\; q \to p} h(q)$$
     - **Hub Score $h(p)$:** Measures how useful the page is as a *directory or guide*. A page is a strong **Hub** if it **points out to many high-quality Authorities**:
       $$h(p) = \sum_{q:\; p \to q} a(q)$$
   - **Mutual Reinforcement Steps:** Start with $a(p)=1, h(p)=1$ for all nodes $\to$ update all $a(p)$ using neighbor $h(q)$ $\to$ update all $h(p)$ using neighbor $a(q)$ $\to$ **L2-normalize** vectors so values stay bounded $\to$ repeat until convergence!

2. **Search Ranking Evaluation Metrics (How Engines Measure Quality):**
   - **Precision@K:** Fraction of the top-$K$ retrieved search results that are truly relevant (e.g., 4 relevant out of top 5 $\implies P@5 = 0.80$).
   - **MRR (Mean Reciprocal Rank):** Evaluates how early the **very first** relevant answer appears ($1 / \text{rank}_1$, averaged across queries)—critical for navigational searches!
   - **MAP (Mean Average Precision):** Computes average precision at every relevant document rank position across all test queries.
   - **NDCG (Normalized Discounted Cumulative Gain):** Supports **graded relevance labels** (`0 = irrelevant`, `1 = okay`, `2 = perfect`) and penalizes systems logarithmically if a great document sits down at Rank #8 instead of Rank #1.

---

## Q5. "Factors that influence a webpage's PageRank score." & "Calculate page rank (`d = 0.7`)." — `[ASKED IN 4/4 PAPERS! — 6–10 Marks]`

### Understand in 20 Seconds
Think of **PageRank** as a **popularity voting contest** across hyperlinks—with three super logical rules:
1. Every incoming hyperlink to Page $X$ is a **vote** for Page $X$.
2. A vote from a **famous page** (`Wikipedia`, `MIT`) carries far more weight than a vote from an unknown spam site.
3. Each page's voting power gets **split evenly across all its outgoing links** ($C(T_i)$): if Page $A$ only links to Page $B$, $B$ gets 100% of $A$'s vote; if $A$ links to 50 sites, each only receives $\frac{1}{50}$!
And what about the **Damping Factor ($d$)**? A "Random Surfer" keeps clicking links on the page with probability **$d$** (`0.85` normally, or **`0.7` in May 2024 Q5b**), and gets bored and teleports randomly to *any* webpage with probability **`1 - d`**!

![PageRank Factors and Solved May 2024 Q5b Numerical d=0.7](diagrams/u5_ir_pagerank_solved.png)

### Complete Exam-Ready Answer — Part A: Factors Influencing a Webpage's PageRank Score (`5–8 Marks`, Asked in All 4 Papers)

1. **Definition of PageRank:**
   **PageRank** (developed by Larry Page and Sergey Brin at Stanford/Google) is a **query-independent link-analysis algorithm** that models a web user randomly clicking links (**Random Surfer Model**) to compute the long-run probability that the surfer lands on a given page $u$.

2. **6 Key Factors That Influence a Webpage's PageRank Score:**
   - **1. Number of Inbound Links (In-Degree):**
     Every hyperlink pointing from another website toward Page $u$ counts as a vote of confidence. Pages receiving numerous legitimate backlinks from diverse domains gain substantially higher PageRank than isolated pages.
   - **2. PageRank (Authority) of the Linking Pages:**
     Not all backlinks are equal! One backlink from an authoritative domain (`gov`, `edu`, major news portals) contributes dramatically more score than dozens of backlinks from obscure or low-rank blogs.
   - **3. Number of Outbound Links on the Source Page $C(T_i)$ (Vote Dilution):**
     If linking page $T_i$ contains $C(T_i)$ outgoing links, its total PageRank is **divided equally** across every link ($\frac{PR(T_i)}{C(T_i)}$). A backlink from a clean resource page with only 3 outgoing links transfers far more rank than a link buried on a directory page with 500 links.
   - **4. Damping Factor ($d$):**
     Represents the probability (typically $d = 0.85$, or $0.7$ in exam questions) that a random surfer continues following hyperlinks instead of stopping and jumping to a random URL ($\frac{1 - d}{N}$). Higher $d$ places heavier emphasis on link structure; smaller $d$ flattens differences between pages.
   - **5. Link Placement, Anchor Text & Topical Relevance:**
     Modern search engines weight prominent **editorial links placed inside the main body text** using descriptive anchor keywords much higher than boilerplate links hidden in sidebars, footers, or unrelated spam directories.
   - **6. Site Trustworthiness & Absence of Link Spam (`nofollow` / Penalties):**
     Links marked `rel="nofollow"`, `rel="sponsored"`, reciprocal link-exchange schemes, or artificial **link farms** do not pass PageRank and can trigger manual or algorithmic ranking penalties.

---

### Complete Exam-Ready Answer — Part B: Complete Solved Numerical (`May 2024 Q5b — 10 Marks`)

**Exact Question:** *"What is page ranking? Calculate page rank of following web pages (`A <-> B <-> C`). Assume damping factor $0.7$."*

1. **Definition (For 2 Marks):**
   **Page Ranking (PageRank)** is a graph-based ranking algorithm used by web search engines to measure the relative authority and importance of web pages by analyzing the hyperlink structure of the Web, where links act as weighted votes under the Random Surfer Model.

2. **Given Web Graph Structure & Parameters:**
   - Total number of pages: **$N = 3$** (`A`, `B`, `C`)
   - Damping factor: **$d = 0.7$** $\implies$ Random jump term: **$\frac{1 - d}{N} = \frac{1 - 0.7}{3} = \frac{0.3}{3} = 0.10$**
   - Directed edges and **Outbound Link Counts $\text{Out}(v)$**:
     - Node **`A`** points only to `B` ($A \to B$) $\implies$ **$\text{Out}(A) = 1$**
     - Node **`B`** points to both `A` and `C` ($B \to A,\; B \to C$) $\implies$ **$\text{Out}(B) = 2$**
     - Node **`C`** points only to `B` ($C \to B$) $\implies$ **$\text{Out}(C) = 1$**

3. **Standard Normalized PageRank Formula:**
   $$PR(u) = \frac{1 - d}{N} + d \sum_{v \in B_u} \frac{PR(v)}{\text{Out}(v)}$$
   where $B_u$ is the set of all pages linking **into** page $u$, and $\text{Out}(v)$ is the total number of outgoing links leaving page $v$.

4. **Step 1 — Write the Equation for Each Webpage:**
   - **For Page `A`** (receives incoming link only from `B`, and $\text{Out}(B) = 2$):
     $$PR(A) = 0.1 + 0.7 \left(\frac{PR(B)}{2}\right) = 0.1 + 0.35 \, PR(B)$$
   - **For Page `C`** (receives incoming link only from `B`, and $\text{Out}(B) = 2$):
     $$PR(C) = 0.1 + 0.7 \left(\frac{PR(B)}{2}\right) = 0.1 + 0.35 \, PR(B)$$
     *(Observe the graph symmetry: **$PR(A) = PR(C)$** at every step!)*
   - **For Page `B`** (receives incoming links from both `A` and `C`, each with $\text{Out} = 1$):
     $$PR(B) = 0.1 + 0.7 \left(\frac{PR(A)}{1} + \frac{PR(C)}{1}\right) = 0.1 + 0.7\big(PR(A) + PR(C)\big)$$

5. **Step 2 — Iterative Method (Starting with Equal Initial PageRank $PR_0 = \frac{1}{3} \approx 0.3333$):**
   - **Iteration 1:**
     - $PR_1(A) = 0.1 + 0.35(0.3333) = 0.1 + 0.1167 = \mathbf{0.2167}$
     - $PR_1(C) = 0.1 + 0.35(0.3333) = \mathbf{0.2167}$
     - $PR_1(B) = 0.1 + 0.7(0.3333 + 0.3333) = 0.1 + 0.4667 = \mathbf{0.5667}$
   - **Iteration 2:**
     - $PR_2(A) = 0.1 + 0.35(0.5667) = 0.1 + 0.1983 = \mathbf{0.2983}$
     - $PR_2(C) = 0.1 + 0.35(0.5667) = \mathbf{0.2983}$
     - $PR_2(B) = 0.1 + 0.7(0.2167 + 0.2167) = 0.1 + 0.3034 = \mathbf{0.4034}$
   - **Iteration 3:**
     - $PR_3(A) = 0.1 + 0.35(0.4034) = \mathbf{0.2412}$, $\quad PR_3(C) = \mathbf{0.2412}$
     - $PR_3(B) = 0.1 + 0.7(0.2983 + 0.2983) = \mathbf{0.5176}$

| Iteration Step | $PR(A)$ | $PR(B)$ | $PR(C)$ | Sum ($A+B+C$) |
| :--- | :---: | :---: | :---: | :---: |
| **Init ($t=0$)** | `0.3333` | `0.3333` | `0.3333` | `1.0000` |
| **Iteration 1** | `0.2167` | `0.5667` | `0.2167` | `1.0001` |
| **Iteration 2** | `0.2983` | `0.4034` | `0.2983` | `1.0000` |
| **Iteration 3** | `0.2412` | `0.5176` | `0.2412` | `1.0000` |
| **Exact Steady State ($t \to \infty$)** | **`0.2647`** | **`0.4706`** | **`0.2647`** | **`1.0000`** |

6. **Step 3 — Exact Closed-Form Steady-State Solution (Guaranteed Full Marks!):**
   Since $PR(A) = PR(C)$, substitute $PR(C) = PR(A)$ into $PR(B)$:
   $$PR(B) = 0.1 + 0.7(2 \cdot PR(A)) = 0.1 + 1.4 \, PR(A)$$
   Now substitute this expression for $PR(B)$ back into $PR(A)$:
   $$PR(A) = 0.1 + 0.35(0.1 + 1.4 \, PR(A)) = 0.1 + 0.035 + 0.49 \, PR(A)$$
   $$PR(A) - 0.49 \, PR(A) = 0.135 \implies 0.51 \, PR(A) = 0.135$$
   $$PR(A) = \frac{0.135}{0.51} = \frac{9}{34} \approx \mathbf{0.2647}$$
   $$PR(C) = \mathbf{0.2647}$$
   $$PR(B) = 0.1 + 1.4(0.2647) = \frac{16}{34} \approx \mathbf{0.4706}$$

7. **Final Conclusion & Ranking Order:**
   - **Rank #1:** **Page `B` ($PR = 0.4706$)** — highest score because it sits at the center receiving incoming links from *both* `A` and `C`.
   - **Rank #2 (Tied):** **Page `A` ($PR = 0.2647$)** and **Page `C` ($PR = 0.2647$)** — symmetric leaf pages receiving half of `B`'s outgoing authority.
   - *(Note: Some local guides use the unnormalized Brin–Page formula $(1 - d) + d\sum \frac{PR(v)}{\text{Out}(v)}$ with $PR_0 = 1$, which scales all converged answers by $N=3$: $PR(B) = \frac{48}{34} \approx \mathbf{1.412}$, $PR(A)=PR(C) = \frac{27}{34} \approx \mathbf{0.794}$. Both rankings are identical: **`B > A = C`**!)*

---

## Q6. "Explain the components of focused web crawlers?" — `[ASKED IN 4/4 PAPERS! — 6 Marks]`

*(Asked verbatim in **Nov 2023 Q6c**, **May 2024 Q6c**, **Nov 2024 Q6c**, and **Nov 2025 Q6c**!)*

### Understand in 20 Seconds
A normal general web crawler (`Googlebot`) acts like a giant fishing net dragging *every single web page* on the Internet onto disk—costing thousands of servers and terabytes of junk. A **Focused Web Crawler** instead wants **only pages on one target topic** (for example, *only* Medical Research or AI News). Its secret weapon is putting a **Relevance Classifier ("Topic Filter")** right inside the crawl loop so only on-topic pages are saved and high-scoring child links jump straight to the front of the **Priority URL Frontier**!

![Focused Web Crawler Components and Pipeline Flowchart](diagrams/u5_ir_crawler_components.png)

### Complete Exam-Ready Answer (6 Marks)

1. **Definition:**
   A **Focused Web Crawler** (also called a **Topical Crawler**) is an intelligent web crawler that selectively prioritizes, fetches, and indexes **only web pages relevant to a specific pre-defined topic, domain, or user interest**, while discarding irrelevant links early. It achieves high domain coverage with a tiny fraction of the bandwidth and storage required by general search engines.

2. **Detailed Explanation of the 8 Essential Components:**
   - **1. Seed URLs & Topic Definition:**
     - The crawl begins with a curated list of trustworthy **Seed URLs** already known to cover the desired domain (e.g., `pubmed.gov` for healthcare or `arxiv.org` for AI), paired with sample training documents defining the target topic.
   - **2. URL Frontier (Priority Queue Manager):**
     - Unlike a general crawler's simple FIFO queue, a focused crawler's URL Frontier acts as a **scored Priority Queue**. Every unvisited URL carries a predicted relevance score; highest-scoring topic URLs are popped and crawled **first**.
   - **3. Fetcher / HTTP Downloader:**
     - Fetches raw HTML/XML documents over HTTP/HTTPS asynchronously across multiple worker threads, handling redirects (`301/302`), timeouts, DNS caching, and MIME-type filtering (skipping huge binary video/zip files).
   - **4. HTML Parser & Link Extractor:**
     - Parses downloaded HTML DOM trees to strip boilerplate scripts/ads, extract clean body text + `<title>`, and extract all outgoing `<a href="...">` hyperlinks along with their surrounding **anchor text**.
   - **5. Relevance Classifier / Topic Filter (The Core Intelligence):**
     - Evaluates each newly fetched page using a trained machine learning classifier (**Naive Bayes**, **SVM**, or **Cosine TF-IDF** similarity against topic centroids).
     - **Two Critical Decisions:** (a) Should this page be saved to our repository? (b) How high should its outgoing child links be prioritized inside the URL Frontier? (A page with high topical score boosts the priority of all links found inside it — known as **Link/Parent Guidance**!).
   - **6. Duplicate URL & Content Eliminator (URL Seen + SimHash):**
     - Checks whether each newly extracted normalized URL has already been crawled (**"URL Seen?" hash table / Bloom filter**) and applies near-duplicate content fingerprinting (**SimHash / Shingling**) so mirror pages and cyclic spider traps never waste crawl cycles.
   - **7. Politeness & Crawler Policy Manager:**
     - Automatically downloads and obeys each host website's **`robots.txt`** directives (`Disallow`, `Crawl-Delay`), enforces minimum waiting intervals between consecutive requests to the same IP/host, and prevents overloading host servers.
   - **8. Focused Document Repository & Search Index:**
     - Stores **only approved, topic-relevant pages** cleanly into the database and feeds them to the domain indexer.

3. **General Web Crawler vs Focused Web Crawler (Quick Exam Comparison Table):**

| Feature | General Web Crawler (`Googlebot`) | Focused / Topical Crawler |
| :--- | :--- | :--- |
| **Scope** | Crawls the **entire general Web** | Crawls **only one specific topic/domain** |
| **URL Frontier Strategy** | Breadth-First (FIFO) + politeness buckets | **Best-First Priority Queue** guided by Classifier score |
| **Topic Classifier** | Not used during crawl selection | **Essential core component** (Naive Bayes / SVM / TF-IDF) |
| **Bandwidth & Storage** | Massive (petabytes / data-center scale) | **Low & economical** (runs cleanly on small servers) |
| **Index Freshness & Purity** | Slower refresh cycle; contains noisy off-topic pages | **High topical precision** and faster domain updates |

4. **Advantages & Limitations:**
   - **Advantages:** Saves up to 80–95% of network bandwidth and storage; keeps specialized portals up to date quickly; runs efficiently without giant server farms.
   - **Limitations:** Suffers from the **tunneling problem** (sometimes an off-topic page links directly to a great on-topic page—requiring soft tunneling tolerance) and depends heavily on good initial Seed URLs and classifier accuracy.

---

## Q7. "Define Python library is used for web crawling?" (+ Scrapy, BeautifulSoup & Applications) — `[ASKED 5 TIMES IN 4/4 PAPERS! — 6 Marks]`

*(Asked in **Nov 2023 Q6a**, **May 2024 Q6a**, **Nov 2024 Q5c AND Q6a**, and **Nov 2025 Q5c** — **5 times across 4 papers**, plus Syllabus **Scrapy**, **BeautifulSoup**, and **Web Crawler Applications**!)*

### Understand in 20 Seconds
Python is the `#1` language for building web crawlers because it has an exact tool for every scale:
- Need to **download one static webpage cleanly**? Use **`Requests`** (`requests.get(url)`).
- Need to **extract titles, prices, and hyperlinks out of that HTML**? Use **`BeautifulSoup`** (`soup.find_all('a')`).
- Need a **high-speed automated spider that crawls 50,000 pages automatically**? Use **`Scrapy`**.
- Need to **click buttons, scroll infinite feeds, or scrape JavaScript React apps**? Use **`Selenium`** or **`Playwright`**!

![Python Web Crawling Libraries Scrapy BeautifulSoup Requests Selenium and Applications](diagrams/u5_ir_python_crawlers.png)

### Complete Exam-Ready Answer (6 Marks)

1. **Introduction:**
   Python provides a rich ecosystem of libraries ranging from lightweight HTTP downloaders and HTML parsers to full asynchronous distributed crawling frameworks and headless browser controllers.

2. **Detailed Overview of Key Python Web Crawling Libraries:**

   - **1. Scrapy (Full-Fledged Asynchronous Web Crawling Framework):**
     - **What It Is:** An open-source, high-performance, **asynchronous framework** built on the Twisted networking engine specifically designed for large-scale crawling and structured scraping.
     - **Architecture & Key Features:** Built-in **URL Frontier scheduling**, `robots.txt` adherence (`ROBOTSTXT_OBEY = True`), configurable download delays, CSS & XPath selectors (`response.css()`, `response.xpath()`), **Item Pipelines** for data cleaning/deduplication, and native exports to **JSON, CSV, XML, or databases**.
     - **Typical Workflow:** Subclass `scrapy.Spider` $\to$ define `start_urls` $\to$ write `parse(self, response)` to extract items and `yield response.follow(next_url)` recursively.
     - **Best Used For:** Production search engines, large multi-thousand-page crawls, and scheduled scraping jobs.

   - **2. BeautifulSoup (`bs4` — Lightweight HTML & XML Parsing Library):**
     - **What It Is:** A beginner-friendly Python library that parses messy or malformed HTML/XML documents into a clean **navigable DOM tree**.
     - **Key Methods:** Create tree via `BeautifulSoup(html_text, 'html.parser')` (or faster `lxml` backend), then locate data cleanly using **`soup.find('h1')`**, **`soup.find_all('a')`**, `tag.get('href')`, and **`soup.select('.css-class')`**.
     - **Important Note:** BeautifulSoup **cannot fetch web pages over the network by itself**—it must be paired with an HTTP client such as **`requests`** or `urllib`.
     - **Best Used For:** Rapid prototyping, parsing static HTML pages, and small-to-medium data extraction scripts.

   - **3. Requests / `urllib` (HTTP Fetching Libraries):**
     - **Requests (`requests`):** Human-friendly HTTP client library supporting `requests.get(url)` / `post()`, custom `User-Agent` headers, cookies, persistent `Session()` objects, SSL verification, and timeout guards before handing `response.text` to BeautifulSoup.
     - **`urllib` (`urllib.request`, `urllib.parse`):** Python's built-in standard-library HTTP & URL-handling module requiring zero external installation (`pip`), handy for URL joining (`urljoin`) and reading `robots.txt` (`urllib.robotparser`).

   - **4. Selenium & Playwright (Dynamic JavaScript Browser Automation):**
     - **What They Are:** Browser automation tools that launch a real (or headless) Chrome/Firefox/WebKit browser instance.
     - **Why Needed:** Many modern websites render prices, comments, and links via client-side **JavaScript (React/Angular/AJAX)** *after* initial HTML loads—meaning `requests` only sees an empty shell! Selenium waits for JS elements, scrolls infinite pages, clicks `"Load More"` buttons, and automates form logins.
     - **Tradeoff:** Consumes far more RAM and CPU and runs significantly slower than Scrapy or `requests + BeautifulSoup`.

3. **Comparison Table (`BeautifulSoup` vs `Scrapy` vs `Selenium`):**

| Criterion | **BeautifulSoup (`bs4`)** | **Scrapy** | **Selenium / Playwright** |
| :--- | :--- | :--- | :--- |
| **Category** | HTML/XML Parsing library | Full asynchronous **crawling framework** | Real browser automation driver |
| **Downloads URLs Alone?** | No (needs `requests` / `urllib`) | **Yes** (built-in async engine) | **Yes** (loads URL inside Chrome/Firefox) |
| **Executes JavaScript?** | No | No natively (needs Splash/Playwright) | **Yes** (renders full SPA/React apps) |
| **Concurrency & Speed** | Single-threaded unless manually parallelized | **Very fast** (Twisted async I/O) | Slow (heavy full-browser overhead) |
| **Ideal Use Case** | Simple static page parsing | Crawling **10,000+ pages** systematically | Scraping dynamic JS/interactive portals |

4. **Major Real-World Applications of Web Crawlers (Syllabus Topic):**
   - **Search Engine Indexing:** Google, Bing, and DuckDuckGo run continuous crawlers to discover new domains, follow hyperlinks, and refresh modified pages in search indexes.
   - **E-Commerce Price & Inventory Intelligence:** Retailers automatically crawl competitor marketplaces daily to monitor price changes, discounts, and out-of-stock alerts.
   - **News, Job & Real-Estate Aggregators:** Portals collect live job openings, news headlines, and property listings into one searchable hub.
   - **SEO Health & Broken-Link Auditing:** Site owners crawl their own websites to detect broken `404` URLs, missing `<title>` meta tags, and slow redirects.
   - **NLP & AI Training Datasets (Common Crawl):** Curating large multilingual text corpora used to pre-train search embeddings and Large Language Models (LLMs).

---

## Step 3: Last-Night 2-Minute Unit V Revision Pocket Card

| Question in Exam | 3-Second Trigger | Must-Write Formula / Rule / Steps |
| :--- | :--- | :--- |
| **Parallel Query & MapReduce** | Broker splits query across shards; **Map $\to$ Shuffle $\to$ Reduce** | Inter- vs Intra-query; **Doc vs Term** partitioning; `("web",1)+("web",1) -> ("web",2)` |
| **Search Architectures** | 1 PC $\to$ **LAN Cluster** $\to$ **Global WAN Distributed** | **Cluster:** Load Balancer + Broker + Shards + Replicas; **Distributed:** Geo sites + Meta-Broker |
| **Web & Search Challenges** | **Web:** Scale, Volatile, Dirty HTML, Mirrors, Traps | **Search:** Web Spam/SEO, `<200ms` latency, Politeness vs Freshness, Short queries |
| **Simple Ranking + HITS** | Match + Link Quality + Freshness; **Hub $\leftrightarrow$ Authority** | $\text{Score}=w_1\text{BM25}+w_2\text{PR}+w_3\text{Fresh}$; $a(p)=\sum h(q)$, $h(p)=\sum a(q)$; `P@K`, `MAP`, `NDCG` |
| **PageRank Factors & Num** | Inbound count + Source Rank + **Outlink dilution $C(T_i)$** | $PR(u)=\frac{1-d}{N}+d\sum\frac{PR(v)}{\text{Out}(v)}$; May 24 `d=0.7` (`A<->B<->C`): `B=0.4706`, `A=C=0.2647` |
| **Focused Web Crawler** | Spider + **Topic Classifier** steering Priority Queue | Seed $\to$ Priority Frontier $\to$ Fetcher $\to$ Parser $\to$ **Classifier** $\to$ Dedupe $\to$ Politeness $\to$ Repo |
| **Python Crawler Libraries** | **bs4** parses DOM; **Scrapy** crawls async; **Selenium** runs JS | `requests.get()` + `BeautifulSoup`; `scrapy.Spider`; `Selenium` headless Chrome |
