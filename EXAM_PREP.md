# SkillRadar: 4-day deep dive for the defence

**Goal:** by the end of day 4, both of you can explain any part of the project without notes. That covers every file, every decision, every number, every statistic and every paper. Neither of you should depend on the other for any topic.

**How the days work**

- Both of you study **everything**, together. Swap roles every block: one is the **driver** (reads aloud, runs the code, explains), the other is the **examiner** (interrupts with "why?" and "what if?").
- Each day has 4 blocks of about 1.5–2 hours, then a self-test you answer **out loud, without notes**. A question you can't answer goes on a list you revisit the next morning.
- Keep the report PDF, the repo and the defence-prep doc open the whole time.
- For every decision you meet, say three things: **what we did, why, and what else we could have done.**

**Setup (30 min, before day 1)**

```bash
git clone <your repo> && cd SkillRadar
ls data/onet/software_skills.csv     # must exist. It is missing from the submitted zip, so copy it in if needed
uv sync
uv run pytest -q                     # expect: 112 passed, 8 skipped, 1 xfailed (more pass once data is present)
uv run streamlit run app.py          # check the app opens
```

Have one CV ready that is **not** a peer-trial participant's (one of yours or a made-up one), saved as `data/cvs/demo.pdf`.

---

## Day 1: the problem, the data and the keyword matcher

### Block 1: the story (1.5 h)

Read together, out loud:
- The report: Abstract, Section 1 (Introduction), Section 2 (Background).
- `README.md` from the top down to "Results".
- `notes/risks.md` (the pre-mortem) and `TODO.md`.

Then each of you, alone, explains to the other:
1. The student scenario, and how it gives R1–R4.
2. The three goals and their targets. Which goal has no target, and what you'd set in hindsight (for example, median usefulness ≥ 4 and all tasks done without help).
3. What is out of scope (general skills, trends, Danish market, "missing" only meaning "not written on the CV").
4. The 60-second pitch. Time it.

### Block 2: the data (1.5 h)

Open `README.md` → "Data requirements", and `analysis/results/goal2_output.txt`.

Know about each dataset:

| | January (primary) | April (secondary) |
|---|---|---|
| Kaggle source | asaniczka, 1.3M jobs | arshkon, 124K jobs |
| Scraped | 12–17 Jan 2024 | Apr 2024 |
| Countries | US, UK, Canada, Australia (85% US) | US only |
| Text used | `job_summary` | `description` + `skills_desc` |
| Levels | associate, mid-senior only | entry, internship, mid-senior, director, executive |
| Target-role postings after dedup | 10,800 | 2,286 |
| Duplicates removed | 4,049 | 342 |

Plus O*NET 31.0, `software_skills.csv`: the Hot Technology and In Demand flags, licensed CC BY 4.0.

Explain out loud:
- Why the app uses January for "all levels" and April for "entry/internship".
- Why Goal 2 uses **only the US** January postings.
- Why 13,000 postings is about 88% US (January US 9,218 + April 2,286, out of 13,086).

### Block 3: matcher.py, line by line (2 h)

Read `skillradar/matcher.py` top to bottom, then do these exercises:

```bash
uv run python
```
```python
from skillradar.matcher import KeywordMatcher, aliases, is_abbrev, is_generic, tokens
m = KeywordMatcher.from_csv("data/onet/software_skills.csv")
print(m)                                             # how many tools, aliases, dropped

aliases("Microsoft Power BI")                        # vendor rule
aliases("Structured query language SQL")             # acronym rule
aliases("Microsoft Teams")                           # NO_SHORT: why is "Teams" not an alias?
is_abbrev("SQL", ["Structured", "query", "language"])
is_generic("Payroll software"), is_generic("Rust programming language")
tokens("C++, C#, Node.js and R&D")                   # why R&D must be one token

m.explain("We use Python, SQL, Power BI and R in our R&D team. Excel skills a plus.")
m.explain("You will excel at communication and go further.")   # case rule
m.extract_tools("Go further with us.")               # the known limitation (the xfail test)
m.evidence("Experience with AWS and Tableau dashboards is required.")
```

Be able to explain:
- The 6 vocabulary steps in the module docstring, in order.
- `KEEP`, `GENERIC_SINGLE_WORDS`, `VENDORS`, `NO_SHORT`, `CASE_SENSITIVE`, `MANUAL_DROP`: what each one is for, with one example.
- Why Google and Facebook were dropped: 20 snippets each, from `scripts/alias_snippets.py` and `alias_snippets.txt`. Why C and Go were kept.
- `explain()`: n-grams of 1–8 tokens, looked up lower-cased **and** as written.
- Why tools are inserted from least to most popular (the more popular tool wins a shared alias).
- `evidence()`: longest match first, 45 characters of context. This is G11 in the app.
- The xfail test: "Go further" at the start of a sentence matches Go. It's a known limitation, written down as a test.

### Block 4: the matcher tests and Table 1 (1 h)

Read `tests/test_matcher.py`. For 5 tests, say what bug or rule each one protects.
Then reread report Section 3.1 and Table 1, and check that every claim in them matches the code.

### Day 1 self-test (answer out loud, swap after each)

1. Walk through how "SQL" in a posting becomes the O*NET tool "Structured query language SQL".
2. Why doesn't "excel at communication" match Excel? Why doesn't "R&D" match R?
3. What does the vocabulary contain, and what was removed from it?
4. What exactly does "a missing tool" mean, and what doesn't it mean?
5. What are R1–R4, and where is each one in the design?
6. Why is the January dataset not used for the entry-level view?
7. Name one weakness of the matcher, and the test that documents it.

---

## Day 2: demand, coverage and Goal 2 statistics

### Block 1: demand.py (1.5 h)

Read `skillradar/demand.py` fully. Then:

```python
from skillradar.demand import load_posting_tools, demand_table, tag_role, wilson, text_hash
import pandas as pd
pt = load_posting_tools("primary")
print(pt.attrs["n_duplicates"], len(pt))
pt.groupby("role").size()

demand_table(pt, "data scientist").head(15)
demand_table(pt, "data analyst", country="United States").head(10)

sec = load_posting_tools("secondary")
demand_table(sec, "data analyst", levels=["entry", "internship"]).head(10)

tag_role(pd.Series(["Senior Data Scientist", "Building Design Engineer", "UX/UI Designer", "ML Engineer"]))
wilson(9, 10), wilson(0, 20), wilson(700, 902)
text_hash("Hello   World"), text_hash("hello world")
```

Be able to explain:
- `ROLE_PATTERNS` and the `\b` bug ("ui" inside "Building": 31% of UX postings were wrong).
- "First pattern wins": what happens to "Data Scientist / Data Analyst".
- How duplicates are found, and what is **not** caught (near-duplicates).
- `LEVEL_MAP` and why it exists.
- Equation 1, and why a posting counts once even if it names SQL five times.

### Block 2: the Wilson interval and report.py (1.5 h)

- Derive what the Wilson interval does in words. Compare `wilson(0, 20)` with the normal interval 0 ± 1.96·0. Why does the normal one fail?
- Read Brown, Cai & DasGupta (2001): skim the introduction and conclusion only. Know their main claim: the standard interval performs badly, even for large n, and Wilson is one of the recommended alternatives.
- Read `skillradar/report.py` fully. Explain Equation 2 (coverage) with a numeric example: you have Python (78%) and R (49%), and miss SQL (54%). What is the coverage over those three?
- Explain the cut-offs: top 15, share ≥ 5%, "Strong" ≥ 50%, "Partial" ≥ 30%. Be honest that the thresholds are design choices, not results.

```bash
uv run python main.py report data/cvs/demo.pdf "data scientist"
uv run python main.py report data/cvs/demo.pdf "data scientist" --explain
uv run python main.py report data/cvs/demo.pdf "data analyst" --source secondary --level entry internship
```

### Block 3: robustness.py, line by line (2 h)

Read `skillradar/robustness.py` fully. Then reproduce one row of Table 8 and Figure 3:

```python
from skillradar.demand import load_posting_tools
from skillradar.robustness import replication, rank_intervals, seniority
a, b = load_posting_tools("primary"), load_posting_tools("secondary")
r = replication(a, b, "data scientist", country_a="United States")
r.rho, r.ci, r.n_a, r.n_b
r.table.head(25)                                          # look at which tools disagree
replication(a, b, "ux designer", country_a="United States").table.head(25)
rank_intervals(a, "data scientist", top=15)
seniority(b, "data analyst")[["tool", "share_junior", "share_senior", "diff_pp", "q", "significant"]]
```

Be able to explain:
- Spearman ρ = Pearson correlation of ranks. Why ranks, not raw shares.
- Why the **union** of both top-20 lists (taking only the shared tools would inflate agreement).
- The bootstrap for the ρ CI: resample the postings in each dataset separately, 1,000 times.
- Why UX designer fails (Figma dominates at 56%; the long tail reorders) and why ML engineer's 0.82 comes with a "small sample" warning.
- The levels-matched comparison (Table 8): why you ran it, and why data scientist dropping to 0.76 matters.
- `rank_intervals`: how the "top N are stable" box in the app is computed.
- The two-proportion z-test: pooled SE for the test, unpooled SE for the CI. **Benjamini–Hochberg**: sort the p-values, multiply each by n/rank, take the running minimum from the top. It controls the false discovery rate, which is less strict than Bonferroni.
- Read one row of Table 6 out loud and interpret it.

### Block 4: trends dropped, and the economics papers (1 h)

- Report Appendix D/E, and Table 11's row on comparability over time. The evidence: 14 of 15 significant software-engineer changes from January to April were decreases. Why does that point to the scrapers?
- Skim Deming & Kahn (2018) and Hershbein & Kahn (2018), the introduction and main finding of each. Know why they're cited: skill demand varies within occupations (so you split by role and level), and requirements shift with the business cycle (so a snapshot is a snapshot).

### Day 2 self-test

1. Compute coverage for a small made-up example on paper.
2. Why Wilson and not the normal interval? When does it matter most in your app?
3. What does ρ = 0.80 mean in words? What would ρ = 0 mean?
4. Why compare only US January postings with April?
5. What is a false discovery rate, and why use BH instead of no correction?
6. Why can't you claim "SQL is rising"?
7. What are the two biggest threats to the demand numbers? (Duplicates and near-duplicates, LinkedIn/US bias, scraper differences, role regex errors: pick two and explain.)

---

## Day 3: Goal 1 evaluation and the LLM methods

### Block 1: labelling and the gold standard (1.5 h)

Read `evaluation/GUIDELINES.md`, `evaluation/sample_postings.py`, `evaluation/merge_gold.py`, and look at `evaluation/manifest.csv`, `labels_A.csv`, `labels_B.csv` and `labels_gold.csv`.

Be able to explain:
- How the 40 postings were drawn (data scientist, seed 42, once, 10 dev / 30 test), and why only once.
- Labelling blind, before looking at matcher output.
- What counts as a tool and what doesn't (the guideline examples).
- **The difference between plan and practice:** the guidelines say "discuss, then write one agreed file". In practice you used `merge_gold.py`, which takes the union. Reason: almost all disagreements were one person missing a tool. Look at the disagreement list in `GUIDELINES.md` and find 3 examples.
- F1 between labellers = 0.86. κ = 0.90 over posting × vocabulary decisions is inflated by easy "not mentioned" pairs, and it ignores out-of-vocabulary tools. Your own code prints this warning.
- Zhang et al. (SkillSpan): read the abstract, the annotation section and the agreement numbers (Fleiss' κ 0.70–0.75 after refining the guidelines). Know what you took from them (written guidelines, reported agreement) and how your task differs (named tools only, a subset of their knowledge spans).

### Block 2: evaluate.py, line by line (2 h)

Read `evaluation/evaluate.py`. Focus on `score_item`, `same_tool`, `score_item_lenient`, `bootstrap_ci`, `paired_bootstrap` and `kappa`.

Then open the result files and connect every number in Tables 2, 4, 5 and 9 to a line in them:
- `evaluation/results/goal1_test_ablation.md` → Table 4
- `goal1_test_lenient.md` → Table 2
- `goal1_test_strict.md` → Table 5
- `goal1_cv_keyword.md` → Table 9
- `goal1_lenient_pairs.md` → the 79 hand-checked pairs

If `evaluation/items/` is present on your machine, rerun:
```bash
uv run python evaluation/evaluate.py evaluation/labels_gold.csv
uv run python evaluation/evaluate.py --agreement evaluation/labels_A.csv evaluation/labels_B.csv
```

Be able to explain:
- Precision; recall over vocabulary tools vs over all tools, and why Goal 1 targets the vocabulary one.
- Micro-averaging (sum the counts, then divide) vs macro-averaging.
- Bootstrap over **postings**, not over tools, and why.
- Paired bootstrap: the same resampled postings for both methods, so difficulty cancels out. How the p-value is computed.
- Strict vs lenient scoring, and the containment rule (both names at least 4 characters, so R and Go never match by containment).
- Why Hybrid's "unchanged precision" holds under lenient scoring (0.97) but not strict (0.77).
- The ablation story: Exact 0.56 → Vendor 0.76 → Acronym 0.95 → Full 0.94 recall; false positives 4 → 7 → 8 → 4.

### Block 3: llm_matcher.py, line by line (2 h)

Read `skillradar/llm_matcher.py`, `evaluation/tune_llm.py` and `evaluation/llm_frozen_settings.txt`.

Be able to explain:
- The three methods, and Algorithm 1 line by line.
- `RULES`, `SYSTEM_EXTRACT`, `SYSTEM_VERIFY`: what the prompt says and why each rule exists.
- The JSON schema (pydantic `Extraction`, `Verification`), temperature 0, and 2 few-shot examples from dev.
- `grounded()`: the hallucination guard. What normalisation it does, and what it caught (1 invented tool).
- Linking: alias lookup → (embedding, switched off) → `OOV:<name>`. Why embedding linking was switched off (BigQuery → MySQL, Kinesis → Kubernetes on dev).
- Why Verify only costs nothing extra (it reuses Hybrid's answer and ignores `additional`).
- **The default-settings gap:** the code defaults to `gemini-3.8-flash` with threshold 0.80. The frozen run used `gemini-3.5-flash-lite` with threshold 1.0, set through `.env`. Know how to reproduce it, and that the cache is gitignored.
- Why the LLM is not in the app: R4 (privacy) and 18–22 s per text.

### Block 4: the NLP papers (1 h)

Reread, at least the abstract, method summary and main results:
- Nguyen et al. (2024): few-shot LLMs score well below supervised models on open skill extraction.
- Clavié & Soulié (2023): a cheap generator plus a GPT-4 re-ranker over ESCO. Your Hybrid is inspired by it, but your LLM can also **add** tools.
- Zhang et al. (2024), entity linking: the correct ESCO entry ranked first for only about 24%. That's why linking is the hard part, and why an alias table is enough for tools.
- Senger et al. (2024) and Otani et al. (2025): the surveys. Know one sentence about each.

For each paper: "What does it say, and how does it change what we did?"

### Day 3 self-test

1. Why is recall over all tools 0.73 but over vocabulary tools 0.94?
2. Explain the paired bootstrap to someone who doesn't know statistics.
3. Is lenient scoring fair? Defend it, then attack it.
4. Why did the LLM find more tools but correct almost nothing? What does that tell you?
5. How do you prove you didn't tune on the test set?
6. Why not fine-tune a model like SkillSpan? Answer honestly, including that you found the paper after choosing the scope.
7. If you had to reproduce Table 2 tomorrow, what exactly would you need?

---

## Day 4: the app, the peer trial, process, AI use and a full mock

### Block 1: CV parsing and the app (2 h)

Read `skillradar/cv_parser.py`, `app.py` and `skillradar/ui.py` (skim the styling, focus on the flow), and the top of `app_testing.py` and `skillradar/study_logging.py`.

Run the app with your demo CV and narrate every screen as you would for an examiner:

```bash
uv run streamlit run app.py
```

Be able to explain:
- The 4 steps (upload → role → check → report), and which requirement and Amershi guideline each part meets (R1–R4; G2, G9, G11).
- CV handling: `read_cv_bytes`, which reads in memory only; pdfplumber with `x_tolerance=1.5` for two-column layouts; NFKC and ligature fixes; joining hyphenated words across lines; rejecting files under 50 characters (scanned images).
- `@st.cache_resource`: what is cached (matcher, posting tables, replication) and what never is (the CV).
- The datasets toggle (all levels = January; entry/internship = April).
- The "top N stable" box (`rank_intervals`, 300 resamples), the seniority tags and the role overview.
- What `study_logging.py` stores (ratings, counts, task codes, anonymous IDs) and never stores (CV text, file names), plus the consent flow.
- **AI use:** the app code was generated by Claude from your Figma designs and specification. Make sure **each** of you can open any function in `app.py` and say what it does.

### Block 2: the peer trial and the HCI papers (1.5 h)

Read `evaluation/user_study.md`, `evaluation/peer_trial_guide.md`, `evaluation/pilot_notes.md` and `evaluation/peer_trial_summary.py`; reread report Section 4.3 and Table 10.

Reread:
- Amershi et al. (2019): know G2, G9 and G11 by heart, plus 2–3 other guidelines you did **not** follow, and why.
- Bansal et al. (2021): explanations can increase acceptance even when the AI is wrong, which is why you measured corrections.

Be able to explain:
- The pilot (P01, P02), and what changed after it (the key for the ranges; "Already on your CV" moved to the top).
- The procedure: consent, own CV, think-aloud, 4 tasks, coding as no help / with help / failed, 6 Likert items.
- Why medians and ranges (ordinal data, n = 6) and no significance tests.
- Results, and what they can and can't show (usable and trusted, not proven useful; over-reliance vs precision; friendly peers).
- What you'd change in a bigger study (more participants, non-peers, a target for Goal 3, comparing the report with and without ranges).

### Block 3: process, contributions and AI use (1 h)

Reread report Appendices A, B, D and E, `TODO.md` and `notes/risks.md`.

Agree on, and both say the same:
- **Who did what**, concretely, beyond "50/50": labelling, Goal 2 analysis, LLM methods, app design, peer trial, writing.
- **What AI did:** drafted Background and Results text, generated app code, helped plan and find papers. **What you did:** chose the scope, goals and methods; designed the tests and the UI; checked every number and claim.
- Why you'd say the engineering judgement was yours, with 3 concrete examples (freezing before test, dropping trends after seeing the scraper effect, keeping the LLM out of the app for privacy).
- How the plan changed when the group member left, and how the pre-mortem risks played out (Table 11).
- Why you found SkillSpan after choosing the idea, and why that's normal.

### Block 4: full mock defence (2 h)

1. Each of you gives the 3-minute pitch, timed.
2. Each of you answers 15 questions picked at random from the question bank in the defence-prep doc (30 questions), out loud. The other notes hesitations.
3. Do the live demo end to end, including one "what if" (a CV with no tools; a role with a small sample).
4. Draw Figure 1 from memory and explain where each goal is tested.
5. Spend the last 30 minutes only on the answers you hesitated on.

### Day 4 self-test

1. Where is the CV stored, and for how long? Prove it from the code.
2. Which human-AI guidelines does the app follow, and which does it not?
3. What does the peer trial show, and what doesn't it show?
4. What exactly did Claude write, and how did you check it?
5. Who wrote which parts of the code and the paper?
6. If you had 3 more months, what would you do, in order?
7. What is the single weakest point of the project, and how would you fix it?

---

## After the 4 days

- **Next day:** ask Claude for a mock defence (Claude plays the examiner, pushes hard, and gives feedback per answer).
- **Day before:** a short mock, check the laptop, run `uv run pytest`, check the hosted app, print the report with Tables 2, 4, 5, 8 and 10 marked. Stop studying in the evening.
- **On the day:** whoever knows a topic best answers first, the other adds one point. If you don't know something, say what you do know and how you'd check it. Never guess a number.

## Cheat sheet: numbers to know

| What | Value |
|---|---|
| Vocabulary | 301 O*NET 31.0 tools (Hot Technology or In Demand) |
| Postings after dedup | January 10,800 · April 2,286 · total ≈ 13,000, ≈ 88% US |
| January per role | SE 7,456 · DA 1,709 · DS 902 · UX 504 · MLE 229 |
| April per role | SE 1,382 · DA 386 · DS 290 · UX 137 · MLE 91 |
| Duplicates removed | 4,049 (January) · 342 (April) |
| Labelled | 40 DS postings: 10 dev / 30 test, seed 42; 204 test tools, 47 (23%) outside vocab |
| Agreement | F1 0.86 · κ 0.90 (inflated) |
| Keyword matcher | P 0.97 · R vocab 0.94 · R all 0.73 (0.64–0.81) · 4 FP |
| Ablation, R vocab | Exact 0.56 → Vendor 0.76 → Acronym 0.95 → Full 0.94 · FP 4 → 7 → 8 → 4 |
| LLM only | P 0.98 · R all 0.92 · 21.6 s/posting |
| Hybrid | P 0.97 · R all 0.95 · +0.22 (0.15–0.29) · 17.7 s/posting |
| Verify only | 1 rejection in 30 postings |
| Strict precision | LLM only 0.78 · Hybrid 0.77 |
| Lenient pairs | 79 checked by hand (78 identical, 1 AWS ↔ Amazon Web Services) |
| CVs | 4 test CVs, 61 tools (14 outside vocab): P 0.96 · R vocab 1.00 · R all 0.77 |
| Spearman ρ, all levels | DA 0.87 · SE 0.87 · DS 0.80 · MLE 0.82 · UX 0.63 |
| Spearman ρ, levels matched | DA 0.85 · SE 0.84 · DS 0.76 · MLE 0.82 · UX 0.64 |
| Entry vs senior | DA SQL +30.0 pp (36% → 66%) · SE C++ −12.4 pp, GitLab −4.5 pp |
| Top tools (January) | DS Python 78%, SQL 54%, R 49% · DA SQL 56% · SE Python 41%, Java 38% · MLE Python 78%, PyTorch 56% · UX Figma 56% |
| Peer trial | 6 students (P03–P08), 23–28; pilot P01–P02; all tasks done, 2 with help |
| Corrections | 76 tools kept, 0 removed, 1 added; 44/44 missing tools agreed |
| Likert medians | correct 5 · trust 5 · ease 5 · relevance 4.5 · understanding 4 · helped decide 3 |
| LLM settings | gemini-3.5-flash-lite · temperature 0 · few-shot post_003, post_005 · embedding linking off |
| Tests | 121: 112 pass · 8 skip without data · 1 xfail ("Go further") |