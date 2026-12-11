# Claude as censor: what an examiner (or an examiner's AI) will see, ask and catch

*SkillRadar · 02830 project defence, 18 December 2026 · prepared 11 December 2026*

This file assumes the worst case: an examiner gives **our report PDF and our submitted code zip** to Claude (or reads them very carefully) and asks "what is weak, what doesn't match, and what should I ask?". Everything below was checked against the submitted zip (`SkillRadar_code_final.zip`) and the submitted PDF. The tests were run and Goal 2 was rerun from the zip.

**How to use it:** read sections 1–3 once, then drill sections 4–6 out loud. One person asks, the other answers without notes, then switch. Section 7 is the checklist for the day.

---

## 1. The overall verdict an AI censor would give

If asked "is this a solid project?", a careful reader would most likely conclude:

- **Strong:** clear chain from scenario → requirements (R1–R4) → goals with targets fixed before testing; blind double labeling with reported agreement; dev/test split and frozen settings; CIs everywhere; an ablation; strict and lenient scoring; replication on a second dataset; honest limitations; a risk table; an explicit AI-use statement.
- **Code:** well structured (pipeline code in `skillradar/`, scripts in `evaluation/` and `analysis/`, thin apps on top), 121 tests, report claims match the code, and Table 7 in Appendix C maps every part of the paper to a file.
- **Weak:** Goal 3 (no target, 6 peers, 5–10 minute sessions, usefulness median 3); extraction tested on one role; 2024 US-heavy data; modest technical novelty (a keyword matcher); several small report errors (section 3).
- **AI use:** clearly disclosed, and visible in the code style. The question will not be "did you use AI?" but **"do you understand and own what was built?"**

**Our job in the defence:** confirm the strengths with confidence, name the weaknesses ourselves before we're asked, and show that we understand every line we hand in.

---

## 2. "Our stuff looks too LLM-made": how to handle it

### What a reader will notice
| Sign | Where |
|---|---|
| Very uniform docstrings and comments, banner comments (`# ---- matching free text ----`) | all of `skillradar/` |
| A long, polished README and tidy result files | `README.md`, `evaluation/results/*.md` |
| App code that is visibly generated (large `ui.py` with HTML/CSS strings) | `app.py`, `app_testing.py`, `skillradar/ui.py` |
| Polished, compact report prose | the PDF |

### Why this is not a problem by itself
Appendix B states it in detail: Gemini as a component (method study only), Claude for drafting two sections, debugging and drafting code from our instructions, **generating the app code from our Figma design and specification**, and planning/literature search. It also says what we did to control it. Disclosed use is allowed. What examiners check is **ownership**: can you explain it, defend the choices, and change it?

### The rule for the defence
**Never say anything that contradicts Appendix B.** If asked "who wrote X?", answer exactly as the appendix does:
- *App (`app.py`, `app_testing.py`, `ui.py`):* "We designed it in Figma, chose the human-AI features and wrote the spec. Claude generated the code; we tested it, ran the pilot and had it changed."
- *Pipeline and evaluation code:* "Our design and instructions. Claude drafted parts and helped debug; we read everything, ran it on our data and covered it with tests."
- *Report:* "Claude drafted Background and Testing and Results from our notes, sources and result files. We checked every number and claim and rewrote it."

### What separates "we used AI" from "AI did our project"
These decisions were ours, and an AI could not have made them for us. **Say this list with confidence:**
1. Narrowing "skills" to named O*NET tools after the pre-mortem.
2. The four requirements and three goals with targets set **before** testing.
3. Finding the data problems: 4,049 duplicate ads, the UX regex bug (31% wrong), "Google"/"Facebook" as false aliases (`MANUAL_DROP`), the scraper difference that killed trends.
4. The evaluation design: blind double labels, union gold, dev/test split, freezing the matcher and the LLM, strict vs lenient scoring.
5. Switching off embedding linking because of what we saw on dev (BigQuery → MySQL).
6. Not adding the LLM's tools to the vocabulary (leakage), and freezing the app for the peer trial.
7. Interpreting the results honestly (Goal 3 only partly reached; data scientist borderline).

### Be ready to prove ownership live
An examiner may open a file and say "explain this" or "change this". Practise these until they're easy (section 5 has more):
- Explain `KeywordMatcher.explain()` (matcher.py, lines 207–219) line by line.
- Change `top=15` to `top=10` in the report and say what happens to coverage.
- Add an alias (e.g. make "GCP" map to a tool) and say why it wouldn't count here (Google Cloud isn't flagged Hot Technology/In Demand, so it isn't in the vocabulary).
- Run `uv run pytest -q` and explain one test.

---

## 3. Everything a careful reader can catch, with our answer

### Packaging and reproducibility (found in the zip)
| # | Finding | Fact | Answer |
|---|---|---|---|
| P1 | **`data/onet/software_skills.csv` is missing from the zip** | Both apps stop with "build the data first"; 8 tests are skipped; the README says the file is included | "Our mistake when packaging. The file is in the GitHub repo, and the README links to the free O*NET download (CC BY 4.0), so it takes one minute to add." **Bring the repo on a laptop.** |
| P2 | Goal 1 can't be rerun from the zip | `evaluate.py` needs `evaluation/items/` (posting/CV texts) and `data/llm_cache/` | "The posting texts are third-party Kaggle data and the CVs are private, so we ship labels, `manifest.csv` (the sampled IDs) and all result files. `sample_postings.py` with seed 42 rebuilds the same items from the Kaggle data." |
| P3 | Rerunning `analysis/goal2.py` gives data scientist **23 tools, CI 0.68–0.88**, while the report says **24 tools, 0.66–0.88** | In the April data, Kubernetes and NumPy are **tied at rank 20** (both 5.86%); which one enters the top-20 depends on library version | "A tie at the top-20 cutoff. ρ is still exactly 0.80; only the lower CI bound moves by 0.02. The borderline result holds when rerun." |
| P4 | 1 test marked "expected to fail" | `test_known_limitation_sentence_start` (tests/test_matcher.py, line 168): "Go further with us." matches the language Go | "A known limitation written down as a test. `strict=True` means we'd be told if it ever started passing." |
| P5 | Default model in `llm_matcher.py` ≠ the report | Code default `gemini-3.8-flash`; the evaluated setting was `gemini-3.5-flash-lite` via `.env`, recorded in `evaluation/llm_frozen_settings.txt` (git tag `llm-v1-frozen`) | "The tested setup is in llm_frozen_settings.txt; the code default is not what we evaluated." |
| P6 | Notes in Appendix B are "gitignored" | Only `notes/risks.md` is in the zip | Matches the appendix; nothing to hide. |

### Errors and soft spots in the report
| # | Where | Issue | Answer |
|---|---|---|---|
| R1 | Discussion + Table 11 | "14 of 15 significant changes were decreases" | The inspection output shows **14 significant changes among the top 20, 13 of them decreases**. "A typo; the conclusion, a scraper difference rather than a trend, is unchanged." Say it yourselves. |
| R2 | 4.1 | κ 0.90 > F1 0.86 looks odd | κ is computed over every posting × 301-tool decision (`evaluate.py`, `kappa()`), mostly easy "not mentioned" pairs, so it's inflated. "F1 is the honest agreement number; κ is reported because it's standard." |
| R3 | 4.1 / Table 4 | Text says 0.56 → 0.94, but the acronym step already reached 0.95 | The case rule cost one true positive but halved false positives (8 → 4); precision 0.95 → 0.97. A deliberate trade-off. |
| R4 | 4.2 | "reached the target for data scientist (ρ = 0.80)" | Met by the criterion set beforehand, but **borderline**: CI 0.66–0.88; 0.76 with matched levels (on only 126 April postings, so equally uncertain). Don't call it clearly met or failed. |
| R5 | Goal 1 | Recall over all tools 0.73 < 0.75 | Goal 1 is extraction **onto the O*NET vocabulary**; recall (vocab) 0.94. Tools outside O*NET can't be mapped by definition; we report 0.73 openly, and it motivates the LLM experiment. |
| R6 | 3 | ".pdf or .docx" | The parser also accepts .txt and .md (`SUPPORTED`, cv_parser.py line 18). Convenience only. |
| R7 | Goal 3 | No target | Suggest one now: "median usefulness ≥ 4 and all tasks without help". |
| R8 | 1 | "To our knowledge, no published work meets R1–R3" | Extraction papers stop at extraction/linking; labour economists describe markets. None gives a job seeker a ranked, uncertainty-marked list they can correct. "To our knowledge" is a limitation, not a guarantee. |
| R9 | 4.3 | "two needed help" | **Know which two, on which task, and which tool was added.** It's in the Sheet export (`peer_trial_summary.py`). |

### Things the code does that the report doesn't spell out
| # | Behaviour | Example (run on the real matcher) | Answer |
|---|---|---|---|
| C1 | **No longest-match rule:** every alias that fits counts, also inside a longer name | "Microsoft SQL Server" → SQL Server **and** SQL; "Spark SQL" → Spark **and** SQL | "Overlapping matches are counted. For demand that's mostly right (SQL Server work implies SQL). The gold labels judge it, and only 4 false positives remained in 30 postings." |
| C2 | "React Native" → React | Product families are matched by their shared name | Same answer; a known edge case. |
| C3 | Sentence-start capitals | "Go to our careers page" → Go | The documented xfail test (P4). The check step is the human safeguard. |
| C4 | Tools in O*NET but not flagged are out of the vocabulary | "Google Cloud Platform" → nothing ("Google Cloud software" is in O*NET with both flags N) | The vocabulary = Hot Technology or In Demand only. This is part of the 23% OOV. |
| C5 | Each posting gets the **first** matching role | `tag_role` (demand.py, line 70); a "Data Scientist / ML Engineer" title only counts as data scientist | Avoids double counting; a design choice. |
| C6 | Dedup = identical text after lowercasing and collapsing whitespace (SHA-1, demand.py, line 96) | Near-duplicates stay | Wilson intervals are therefore probably a bit too narrow (postings from one company aren't independent). |
| C7 | Role overview: Strong ≥ 50%, Partial ≥ 30% coverage (`report.py`, lines 18–19) | Not in the report | Design thresholds for wording, not tested. |

---

## 4. Questions to expect, with short model answers

### Problem, requirements, goals
1. **What problem do you solve, and for whom?** A student can't read hundreds of postings; one posting is weak evidence. SkillRadar ranks the tools missing from a CV by how many postings ask for them, with uncertainty, and lets the user correct what was read.
2. **How did you get R1–R4?** From the data-analyst scenario: many postings (R1), uncertainty (R2), extraction can fail (R3), a CV is personal data (R4).
3. **Why these targets (P ≥ 0.85, R ≥ 0.75, ρ ≥ 0.8)?** Set beforehand as "good enough for advice": precision high so we don't invent gaps, recall lower because the user can add missed tools; ρ ≥ 0.8 is a conventional "strong agreement" level for a ranking.
4. **Why no target for Goal 3?** With 6–8 participants the trial is descriptive, for finding problems. In hindsight: median usefulness ≥ 4 and all tasks without help.

### Data
5. **Why LinkedIn Kaggle data, not Danish data?** Available, large, with full text and seniority levels; no comparable Danish dataset was available in time. The report and the app both state it.
6. **Why two datasets?** One snapshot can be scraper-specific; agreement across two independent scrapes is evidence the ranking isn't an artefact.
7. **Why US-only January postings in Goal 2?** April is US-only; comparing like with like.
8. **What's a duplicate?** Identical text within a role after lowercasing and collapsing whitespace (4,049 and 342 removed). Near-duplicates remain.

### The matcher
9. **Walk through `extract_tools()`.** `tokens()` splits the text; `explain()` tries every phrase of 1–8 tokens, in lowercase and in original case, against `alias_to_tool`; matches return their O*NET tool, and the set counts each tool once.
10. **How are aliases built?** `aliases()` (matcher.py, line 131): the O*NET name, the name without "software", without the vendor (`VENDORS`, unless in `NO_SHORT`), and a final acronym if `is_abbrev()` confirms it matches the initials before it.
11. **Why does "SQL" match but not a random acronym?** `is_abbrev` requires the acronym to start with, and contain in order, the initials of the preceding words: "Structured query language SQL" → S, Q, L.
12. **What is the case rule?** Names in `CASE_SENSITIVE` (R, Go, Excel, React, Swift, Spark …) are stored in exact case (`alias_key`), so "r" or "go further" don't match.
13. **What if two tools share an alias?** The more popular one (number of O*NET occupations listing it) is assigned last and wins. In our frozen vocabulary no alias is shared, so the rule never decides anything.
14. **Why not a trained model?** Tools are explicit names; the matcher already reached 0.97/0.94 within the vocabulary; the bottleneck is the vocabulary (23% OOV), which a trained extractor wouldn't fix; training would need hundreds of labeled postings in our definition (SkillSpan used 391). We tested the strongest alternative, a current LLM.

### The LLM methods
15. **What are LLM only, Hybrid and Verify only?** All tools from Gemini; matcher candidates kept/rejected plus additions (Alg. 1); keep/reject only, to measure correction alone.
16. **How do you stop hallucinated tools?** Every added tool needs a quote; `grounded()` (llm_matcher.py, line 170) checks the quote really occurs in the text, else the name must occur. One invented tool was dropped.
17. **How do you know the LLM wasn't tuned on the test set?** Few-shot examples and all settings were chosen on the 10 dev postings and frozen (git tag `llm-v1-frozen`) before the 30 test postings were scored.
18. **Why is the LLM not in the app?** 18–22 s per posting, and CVs would go to an external API (breaks R4). Its gain was coverage of OOV tools, which vocabulary expansion can give more cheaply.
19. **What was embedding linking, and why off?** Nearest O*NET tool by cosine similarity. On dev every link was related but wrong (BigQuery → MySQL), so threshold 1.0 = off (`tune_llm.py` tried 0.70–0.95).

### Evaluation and statistics
20. **What are the gold labels?** Our answer key: both of us labeled every named tool in 40 random data-scientist postings, independently and before seeing matcher output; gold = union.
21. **Doesn't union gold favour you?** No: union adds true tools, which makes recall harder; it makes precision slightly easier. Agreement is reported.
22. **Micro-averaged?** TP, FP and FN summed over all 30 postings, then P and R computed once. E.g. 148 / (148 + 4) = 0.97; 148 / 204 = 0.73.
23. **Lenient vs strict?** Lenient counts an OOV tool correct when its name matches a human OOV label; strict counts it wrong. Hybrid precision is 0.97 lenient, 0.77 strict.
24. **Why bootstrap over postings?** Tools within one posting aren't independent; resampling whole postings keeps that. Paired bootstrap uses the same resample for both methods.
25. **Why Wilson and not p ± 1.96·SE?** The normal interval breaks down for small n and shares near 0, which rare tools have (Brown et al. 2001).
26. **Why Spearman?** We care whether the **order** replicates (what users see); levels differ between scrapes.
27. **Why "tools in either top-20"?** To include tools that are high in one dataset only, so disagreements count.
28. **Why BH correction in Table 6?** Many tools tested at once; without correction some would be "significant" by chance.

### Goal 3 and human-AI interaction
29. **What did the peer trial show?** Usable (all tasks done, 2 with help) and trusted (median 5), but usefulness median 3.
30. **0 removed, 1 added: good or bad?** Either an accurate matcher (precision 0.96 on 4 labeled CVs) or over-reliance (Bansal et al.). Our data can't tell; next time, plant a wrong tool in the check step.
31. **Which Amershi guidelines, and where?** G2 → ranges, key, stability box; G9 → check step; G11 → evidence phrase per tool.
32. **Weren't peers biased?** Possibly (we say so). But the key finding, low usefulness, is the opposite of what kind raters would give.

### Privacy and process
33. **How is the CV kept private?** Read into memory only (`read_cv_bytes`), never written to disk; no LLM in the app; the study log only accepts whitelisted fields (`study_logging.py`, `FIELDS`) and caps free text at 1,000 characters.
34. **What did the pre-mortem change?** All three failure stories partly happened, and each fallback was used: keyword matching, dropping trends for replication, early data inspection. Not foreseen: a member leaving, which led to the scope cut and the freeze in week 9.
35. **What would you do with more time?** Make the report actionable (top few tools, links to real postings); recent Danish postings from one scraper; vocabulary expansion evaluated on newly labeled postings; a trial with non-peers that separates accuracy from over-reliance.

---

## 5. Code you must be able to open and explain (with line numbers in the submitted zip)

| Know cold | What to say |
|---|---|
| `skillradar/matcher.py` 121–150 (`is_abbrev`, `aliases`, `alias_key`) | the four rules of Table 1 |
| `skillradar/matcher.py` 174–224 (`__init__`, `explain`, `extract_tools`) | alias table, popularity tie-break, 8-word phrase lookup |
| `skillradar/demand.py` 47–53 (`ROLE_PATTERNS`), 96–101 (`text_hash`), 165–185 (`load_posting_tools`), 197–205 (`wilson`) | roles, dedup, Eq. 1 with Wilson |
| `skillradar/report.py` 55–82 (`build_report`) | Eq. 2: top-15 with ≥ 5%, coverage, missing = T \ C |
| `skillradar/llm_matcher.py` 170–180 (`grounded`), 308–319 (`Linker.link`) | quote check, alias → embedding (off) → OOV |
| `skillradar/robustness.py` 51–64 (`spearman`, `boot_shares`) | rank correlation; bootstrap via multinomial weights = resampling postings |
| `evaluation/evaluate.py` 126–160 (`Counts`), 187 (`score_item_lenient`), 231 (`paired_bootstrap`), 273 (`kappa`) | how every number in Tables 2, 4, 5 is computed |
| `app.py` 229 (`step_check`), 315 (`step_report`) | the user flow; where R3 and R2 happen |

**Live-change drills (5 minutes each, do them twice):**
1. In `report.py`, change `top=15` → `10`. Run the CLI report (`uv run python main.py report …`, see README) and explain how coverage changes.
2. In `matcher.py`, remove `"Go"` from `CASE_SENSITIVE`, run `uv run pytest -q tests/test_matcher.py`, and explain which test fails and why.
3. In `demand.py`, call `wilson(1, 10)` and `wilson(1, 1000)` and explain why the first interval is so wide.
4. Open `tests/test_study_logging.py` and explain `test_rejects_personal_cv_fields` and `test_free_text_is_capped`: how they show that no CV text can end up in the study log.
5. Run `uv run python main.py report my_cv.pdf "data scientist" --explain` and explain which words matched which tool.

---

## 6. Do and don't

**Do, because it lifts the grade:**
- Bring up the weak points yourselves: data scientist borderline, Goal 3 partly met, one role tested, "14 of 15", the missing O*NET file.
- Answer in the shape **claim → number → where it comes from → what it doesn't show**.
- Say "we decided … because …" and name the alternative you rejected.
- Use the report's exact numbers (examiners have the PDF open).
- Both of you answer technical questions. Grading is individual, and the contributions table says 50/50.
- If you don't know: "We didn't test that. Here's how we would." That's a good answer.

**Don't, because these pull it down:**
- Don't claim a trained or ML model; there is none, and that's fine.
- Don't say "Claude wrote it, so I'm not sure". Own it per Appendix B.
- Don't call data scientist "clearly met", and don't call Goal 3 a success.
- Don't invent numbers; say "it's in Table X" and look it up.
- Don't defend the "14 of 15" typo; correct it.
- Don't overclaim the peer trial (n = 6, peers, descriptive).
- Don't let one person answer everything.

---

## 7. Checklist for the day

- [ ] Laptop with the GitHub repo, **including `data/onet/software_skills.csv`**, and `uv sync` done
- [ ] `uv run pytest -q` → 112 passed, 8 skipped, 1 xfailed without data; more pass with data present
- [ ] App opens locally (`uv run streamlit run app.py`); hosted link checked; a demo CV that isn't a participant's
- [ ] Report PDF open; deck with backup slides; slide numbers for backups known
- [ ] Peer-trial details from the Sheet: who needed help, on which task, which tool was added
- [ ] Both can give the 60-second pitch and the answers to questions 3, 14, 18, 20–22, 30 and the R4 caveat without notes
- [ ] Agreed who opens which topic, and practised swapping