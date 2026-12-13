# Claude som censor: hvad en eksaminator (eller en eksaminators AI) vil se, spørge om og fange

*SkillRadar · 02830 projektforsvar, 18. december 2026 · udarbejdet 11. december 2026*

Denne fil går ud fra worst case: en eksaminator giver **vores rapport-PDF og vores afleverede code zip** til Claude (eller læser dem meget grundigt) og spørger: "Hvad er svagt, hvad passer ikke sammen, og hvad skal jeg spørge om?". Alt nedenfor er tjekket mod den afleverede zip (`SkillRadar_code_final.zip`) og den afleverede PDF. Testene blev kørt, og Goal 2 blev kørt igen fra zip'en.

**Sådan bruger I den:** Læs afsnit 1–3 én gang, og øv så afsnit 4–6 højt. Én spørger, den anden svarer uden noter, og så bytter I. Afsnit 7 er tjeklisten til dagen.

---

## 1. Den samlede vurdering, en AI-censor ville give

Hvis man spørger "er det et solidt projekt?", ville en grundig læser sandsynligvis konkludere:

- **Stærkt:** en klar kæde fra scenarie → requirements (R1–R4) → goals med targets fastlagt før test; blind dobbelt-labeling med rapporteret agreement; dev/test split og frosne settings; CI'er overalt; en ablation; strict og lenient scoring; replikation på et andet datasæt; ærlige begrænsninger; en risikotabel; en eksplicit erklæring om AI-brug.
- **Kode:** velstruktureret (pipeline-kode i `skillradar/`, scripts i `evaluation/` og `analysis/`, tynde apps ovenpå), 121 tests, rapportens påstande matcher koden, og Table 7 i Appendix C mapper hver del af rapporten til en fil.
- **Svagt:** Goal 3 (intet target, 6 peers, sessioner på 5–10 minutter, usefulness median 3); extraction kun testet på én rolle; 2024-data med overvægt af USA; beskeden teknisk nyhedsværdi (en keyword matcher); flere små fejl i rapporten (afsnit 3).
- **AI-brug:** tydeligt oplyst og synlig i kodestilen. Spørgsmålet bliver ikke "brugte I AI?", men **"forstår I og ejer I det, der er bygget?"**

**Vores opgave til forsvaret:** Bekræft styrkerne med selvtillid, nævn selv svaghederne, før vi bliver spurgt, og vis, at vi forstår hver eneste linje, vi afleverer.

---

## 2. "Vores ting ser for LLM-lavet ud": sådan håndterer vi det

### Hvad en læser vil lægge mærke til
| Tegn | Hvor |
|---|---|
| Meget ensartede docstrings og kommentarer, banner-kommentarer (`# ---- matching free text ----`) | hele `skillradar/` |
| En lang, poleret README og pæne resultatfiler | `README.md`, `evaluation/results/*.md` |
| App-kode, der tydeligt er genereret (stor `ui.py` med HTML/CSS-strenge) | `app.py`, `app_testing.py`, `skillradar/ui.py` |
| Poleret, kompakt rapportprosa | PDF'en |

### Hvorfor det ikke i sig selv er et problem
Appendix B beskriver det i detaljer: Gemini som komponent (kun i metodestudiet), Claude til at lave udkast til to afsnit, debugging og udkast til kode ud fra vores instruktioner, **generering af app-koden ud fra vores Figma-design og specifikation** samt planlægning/litteratursøgning. Det står også, hvad vi gjorde for at kontrollere det. Oplyst brug er tilladt. Det, eksaminatorer tjekker, er **ejerskab**: Kan I forklare det, forsvare valgene og ændre det?

### Reglen til forsvaret
**Sig aldrig noget, der modsiger Appendix B.** Hvis I bliver spurgt "hvem skrev X?", så svar præcis som appendikset gør:
- *App (`app.py`, `app_testing.py`, `ui.py`):* "Vi designede den i Figma, valgte human-AI-features og skrev specifikationen. Claude genererede koden; vi testede den, kørte piloten og fik den ændret."
- *Pipeline- og evalueringskode:* "Vores design og instruktioner. Claude lavede udkast til dele og hjalp med debugging; vi læste det hele, kørte det på vores data og dækkede det med tests."
- *Rapport:* "Claude lavede udkast til Background og Testing and Results ud fra vores noter, kilder og resultatfiler. Vi tjekkede hvert tal og hver påstand og omskrev det."

### Hvad der skiller "vi brugte AI" fra "AI lavede vores projekt"
Disse beslutninger var vores, og en AI kunne ikke have truffet dem for os. **Sig denne liste med selvtillid:**
1. Indsnævringen af "skills" til navngivne O*NET-tools efter pre-mortem.
2. De fire requirements og tre goals med targets sat **før** test.
3. At finde dataproblemerne: 4.049 duplikerede opslag, UX-regex-bug'en (31 % forkert), "Google"/"Facebook" som falske aliasser (`MANUAL_DROP`), scraper-forskellen, der dræbte trends.
4. Evalueringsdesignet: blinde dobbelt-labels, union gold, dev/test split, frysning af matcheren og LLM'en, strict vs. lenient scoring.
5. At slå embedding linking fra på grund af det, vi så på dev (BigQuery → MySQL).
6. Ikke at tilføje LLM'ens tools til vokabularet (leakage) og at fryse appen til peer-trial'en.
7. At fortolke resultaterne ærligt (Goal 3 kun delvist nået; data scientist borderline).

### Vær klar til at bevise ejerskab live
En eksaminator kan åbne en fil og sige "forklar det her" eller "ændr det her". Øv disse, til de sidder (afsnit 5 har flere):
- Forklar `KeywordMatcher.explain()` (matcher.py, linje 207–219) linje for linje.
- Ændr `top=15` til `top=10` i rapporten, og forklar, hvad der sker med coverage.
- Tilføj et alias (fx få "GCP" til at mappe til et tool), og forklar, hvorfor det ikke ville tælle her (Google Cloud er ikke markeret som Hot Technology/In Demand, så det er ikke i vokabularet).
- Kør `uv run pytest -q`, og forklar én test.

---

## 3. Alt hvad en grundig læser kan fange, med vores svar

### Pakning og reproducerbarhed (fundet i zip'en)
| # | Fund | Fakta | Svar |
|---|---|---|---|
| P1 | **`data/onet/software_skills.csv` mangler i zip'en** | Begge apps stopper med "build the data first"; 8 tests bliver skipped; README'en siger, at filen er med | "Vores fejl ved pakningen. Filen ligger i GitHub-repoet, og README'en linker til den gratis O*NET-download (CC BY 4.0), så det tager ét minut at tilføje den." **Tag repoet med på en laptop.** |
| P2 | Goal 1 kan ikke køres igen fra zip'en | `evaluate.py` kræver `evaluation/items/` (opslags-/CV-tekster) og `data/llm_cache/` | "Opslagsteksterne er tredjeparts-Kaggle-data, og CV'erne er private, så vi leverer labels, `manifest.csv` (de udtrukne ID'er) og alle resultatfiler. `sample_postings.py` med seed 42 genskaber de samme items ud fra Kaggle-data." |
| P3 | Når `analysis/goal2.py` køres igen, giver data scientist **23 tools, CI 0,68–0,88**, mens rapporten siger **24 tools, 0,66–0,88** | I April-data står Kubernetes og NumPy **lige på plads 20** (begge 5,86 %); hvilken der kommer med i top-20 afhænger af library-versionen | "Et lighedstilfælde ved top-20-grænsen. ρ er stadig præcis 0,80; kun den nedre CI-grænse flytter sig med 0,02. Borderline-resultatet holder ved genkørsel." |
| P4 | 1 test markeret "expected to fail" | `test_known_limitation_sentence_start` (tests/test_matcher.py, linje 168): "Go further with us." matcher sproget Go | "En kendt begrænsning skrevet ned som en test. `strict=True` betyder, at vi ville få besked, hvis den en dag begyndte at bestå." |
| P5 | Default-modellen i `llm_matcher.py` ≠ rapporten | Kodens default er `gemini-3.8-flash`; den evaluerede setting var `gemini-3.5-flash-lite` via `.env`, registreret i `evaluation/llm_frozen_settings.txt` (git tag `llm-v1-frozen`) | "Det testede setup står i llm_frozen_settings.txt; kodens default er ikke det, vi evaluerede." |
| P6 | Noter i Appendix B er "gitignored" | Kun `notes/risks.md` er i zip'en | Stemmer med appendikset; intet at skjule. |

### Fejl og svage punkter i rapporten
| # | Hvor | Problem | Svar |
|---|---|---|---|
| R1 | Discussion + Table 11 | "14 of 15 significant changes were decreases" | Inspektions-output viser **14 signifikante ændringer blandt top 20, heraf 13 fald**. "En tastefejl; konklusionen, at det er en scraper-forskel og ikke en trend, er uændret." Sig det selv. |
| R2 | 4.1 | κ 0,90 > F1 0,86 ser mærkeligt ud | κ beregnes over hver eneste opslag × 301-tool-beslutning (`evaluate.py`, `kappa()`), som mest er nemme "ikke nævnt"-par, så den er oppustet. "F1 er det ærlige agreement-tal; κ rapporteres, fordi det er standard." |
| R3 | 4.1 / Table 4 | Teksten siger 0,56 → 0,94, men acronym-trinnet nåede allerede 0,95 | Case-reglen kostede én true positive, men halverede false positives (8 → 4); precision 0,95 → 0,97. En bevidst afvejning. |
| R4 | 4.2 | "reached the target for data scientist (ρ = 0.80)" | Opfyldt efter det kriterium, der var sat på forhånd, men **borderline**: CI 0,66–0,88; 0,76 med matchede levels (på kun 126 April-opslag, så lige så usikkert). Kald det hverken klart opfyldt eller fejlet. |
| R5 | Goal 1 | Recall over alle tools 0,73 < 0,75 | Goal 1 er extraction **over på O*NET-vokabularet**; recall (vocab) 0,94. Tools uden for O*NET kan per definition ikke mappes; vi rapporterer 0,73 åbent, og det motiverer LLM-eksperimentet. |
| R6 | 3 | ".pdf or .docx" | Parseren accepterer også .txt og .md (`SUPPORTED`, cv_parser.py linje 18). Kun for nemheds skyld. |
| R7 | Goal 3 | Intet target | Foreslå et nu: "median usefulness ≥ 4 og alle opgaver uden hjælp". |
| R8 | 1 | "To our knowledge, no published work meets R1–R3" | Extraction-artikler stopper ved extraction/linking; arbejdsmarkedsøkonomer beskriver markeder. Ingen giver en jobsøgende en rangeret liste med markeret usikkerhed, som de kan rette. "To our knowledge" er en begrænsning, ikke en garanti. |
| R9 | 4.3 | "two needed help" | **Vid hvilke to, ved hvilken opgave, og hvilket tool der blev tilføjet.** Det står i Sheet-eksporten (`peer_trial_summary.py`). |

### Ting koden gør, som rapporten ikke skriver ud
| # | Adfærd | Eksempel (kørt på den rigtige matcher) | Svar |
|---|---|---|---|
| C1 | **Ingen longest-match-regel:** alle aliasser, der passer, tæller, også inde i et længere navn | "Microsoft SQL Server" → SQL Server **og** SQL; "Spark SQL" → Spark **og** SQL | "Overlappende matches tælles. For demand er det for det meste rigtigt (SQL Server-arbejde indebærer SQL). Gold labels bedømmer det, og der var kun 4 false positives tilbage i 30 opslag." |
| C2 | "React Native" → React | Produktfamilier matches på deres fælles navn | Samme svar; et kendt edge case. |
| C3 | Store bogstaver i starten af sætninger | "Go to our careers page" → Go | Den dokumenterede xfail-test (P4). Check-trinnet er den menneskelige sikring. |
| C4 | Tools, der er i O*NET men ikke markeret, er uden for vokabularet | "Google Cloud Platform" → intet ("Google Cloud software" er i O*NET med begge flag N) | Vokabularet = kun Hot Technology eller In Demand. Det er en del af de 23 % OOV. |
| C5 | Hvert opslag får den **første** rolle, der matcher | `tag_role` (demand.py, linje 70); en titel som "Data Scientist / ML Engineer" tæller kun som data scientist | Undgår dobbelttælling; et designvalg. |
| C6 | Dedup = identisk tekst efter lowercasing og sammentrækning af whitespace (SHA-1, demand.py, linje 96) | Near-duplicates bliver | Wilson-intervallerne er derfor nok lidt for smalle (opslag fra samme virksomhed er ikke uafhængige). |
| C7 | Rolleoverblik: Strong ≥ 50 %, Partial ≥ 30 % coverage (`report.py`, linje 18–19) | Ikke i rapporten | Designtærskler for formuleringen, ikke testet. |

---

## 4. Spørgsmål I kan forvente, med korte modelsvar

### Problem, requirements, goals
1. **Hvilket problem løser I, og for hvem?** En studerende kan ikke læse hundredvis af opslag; ét opslag er svag evidens. SkillRadar rangerer de tools, der mangler i et CV, efter hvor mange opslag der efterspørger dem, med usikkerhed, og lader brugeren rette det, der blev læst.
2. **Hvordan kom I frem til R1–R4?** Fra data analyst-scenariet: mange opslag (R1), usikkerhed (R2), extraction kan fejle (R3), et CV er persondata (R4).
3. **Hvorfor disse targets (P ≥ 0,85, R ≥ 0,75, ρ ≥ 0,8)?** Sat på forhånd som "godt nok til rådgivning": høj precision, så vi ikke opfinder gaps; lavere recall, fordi brugeren kan tilføje oversete tools; ρ ≥ 0,8 er et konventionelt niveau for "strong agreement" for en rangering.
4. **Hvorfor intet target for Goal 3?** Med 6–8 deltagere er trial'en deskriptiv og skal finde problemer. Set i bakspejlet: median usefulness ≥ 4 og alle opgaver uden hjælp.

### Data
5. **Hvorfor LinkedIn-Kaggle-data og ikke danske data?** Tilgængeligt, stort, med fuld tekst og seniority levels; der var ikke et sammenligneligt dansk datasæt tilgængeligt i tide. Både rapporten og appen siger det.
6. **Hvorfor to datasæt?** Ét snapshot kan være scraper-specifikt; enighed på tværs af to uafhængige scrapes er evidens for, at rangeringen ikke er en artefakt.
7. **Hvorfor kun amerikanske januar-opslag i Goal 2?** April er kun USA; vi sammenligner lige med lige.
8. **Hvad er en dublet?** Identisk tekst inden for en rolle efter lowercasing og sammentrækning af whitespace (4.049 og 342 fjernet). Near-duplicates bliver.

### Matcheren
9. **Gå igennem `extract_tools()`.** `tokens()` splitter teksten; `explain()` prøver hver frase på 1–8 tokens, i lowercase og i original case, mod `alias_to_tool`; matches returnerer deres O*NET-tool, og sættet tæller hvert tool én gang.
10. **Hvordan bygges aliasser?** `aliases()` (matcher.py, linje 131): O*NET-navnet, navnet uden "software", uden vendor (`VENDORS`, medmindre det er i `NO_SHORT`), og et afsluttende akronym, hvis `is_abbrev()` bekræfter, at det matcher initialerne foran.
11. **Hvorfor matcher "SQL", men ikke et tilfældigt akronym?** `is_abbrev` kræver, at akronymet starter med og i rækkefølge indeholder initialerne fra de foregående ord: "Structured query language SQL" → S, Q, L.
12. **Hvad er case-reglen?** Navne i `CASE_SENSITIVE` (R, Go, Excel, React, Swift, Spark …) gemmes med præcis case (`alias_key`), så "r" eller "go further" ikke matcher.
13. **Hvad hvis to tools deler et alias?** Det mest populære (antal O*NET-erhverv, der lister det) tildeles sidst og vinder. I vores frosne vokabular deles intet alias, så reglen afgør aldrig noget.
14. **Hvorfor ikke en trænet model?** Tools er eksplicitte navne; matcheren nåede allerede 0,97/0,94 inden for vokabularet; flaskehalsen er vokabularet (23 % OOV), som en trænet extractor ikke ville løse; træning ville kræve hundredvis af labelede opslag efter vores definition (SkillSpan brugte 391). Vi testede det stærkeste alternativ, en nuværende LLM.

### LLM-metoderne
15. **Hvad er LLM only, Hybrid og Verify only?** Alle tools fra Gemini; matcher-kandidater beholdt/afvist plus tilføjelser (Alg. 1); kun behold/afvis, for at måle korrektion alene.
16. **Hvordan forhindrer I hallucinerede tools?** Hvert tilføjet tool kræver et citat; `grounded()` (llm_matcher.py, linje 170) tjekker, at citatet faktisk står i teksten, ellers skal navnet stå der. Ét opfundet tool blev droppet.
17. **Hvordan ved I, at LLM'en ikke blev tunet på test-sættet?** Few-shot-eksempler og alle settings blev valgt på de 10 dev-opslag og frosset (git tag `llm-v1-frozen`), før de 30 test-opslag blev scoret.
18. **Hvorfor er LLM'en ikke i appen?** 18–22 s per opslag, og CV'er ville blive sendt til et eksternt API (bryder R4). Gevinsten var coverage af OOV-tools, som vokabularudvidelse kan give billigere.
19. **Hvad var embedding linking, og hvorfor er det slået fra?** Nærmeste O*NET-tool efter cosine similarity. På dev var hvert link relateret, men forkert (BigQuery → MySQL), så threshold 1,0 = slået fra (`tune_llm.py` prøvede 0,70–0,95).

### Evaluering og statistik
20. **Hvad er gold labels?** Vores facitliste: vi labelede begge hvert navngivet tool i 40 tilfældige data scientist-opslag, uafhængigt og før vi så matcher-output; gold = union.
21. **Favoriserer union gold jer ikke?** Nej: union tilføjer sande tools, hvilket gør recall sværere; det gør precision en smule nemmere. Agreement er rapporteret.
22. **Micro-averaged?** TP, FP og FN summeret over alle 30 opslag, hvorefter P og R beregnes én gang. Fx 148 / (148 + 4) = 0,97; 148 / 204 = 0,73.
23. **Lenient vs. strict?** Lenient tæller et OOV-tool som korrekt, når dets navn matcher et menneskeligt OOV-label; strict tæller det som forkert. Hybrid precision er 0,97 lenient, 0,77 strict.
24. **Hvorfor bootstrap over opslag?** Tools inden for samme opslag er ikke uafhængige; at resample hele opslag bevarer det. Paired bootstrap bruger samme resample for begge metoder.
25. **Hvorfor Wilson og ikke p ± 1,96·SE?** Normalintervallet bryder sammen for små n og andele tæt på 0, som sjældne tools har (Brown et al. 2001).
26. **Hvorfor Spearman?** Vi interesserer os for, om **rækkefølgen** replikeres (det brugerne ser); niveauerne er forskellige mellem scrapes.
27. **Hvorfor "tools i en af de to top-20"?** For at inkludere tools, der kun ligger højt i ét datasæt, så uenigheder tæller med.
28. **Hvorfor BH-korrektion i Table 6?** Mange tools testes på én gang; uden korrektion ville nogle være "signifikante" ved et tilfælde.

### Goal 3 og human-AI interaction
29. **Hvad viste peer-trial'en?** Brugbar (alle opgaver løst, 2 med hjælp) og trusted (median 5), men usefulness median 3.
30. **0 fjernet, 1 tilføjet: godt eller skidt?** Enten en præcis matcher (precision 0,96 på 4 labelede CV'er) eller over-reliance (Bansal et al.). Vores data kan ikke skelne; næste gang ville vi plante et forkert tool i check-trinnet.
31. **Hvilke Amershi-guidelines, og hvor?** G2 → intervaller, nøgle, stabilitetsboks; G9 → check-trinnet; G11 → evidensfrase per tool.
32. **Var peers ikke biased?** Muligvis (det skriver vi). Men hovedfundet, lav usefulness, er det modsatte af, hvad venlige bedømmere ville give.

### Privacy og proces
33. **Hvordan holdes CV'et privat?** Læses kun ind i hukommelsen (`read_cv_bytes`), skrives aldrig til disk; ingen LLM i appen; study-loggen accepterer kun whitelistede felter (`study_logging.py`, `FIELDS`) og begrænser fritekst til 1.000 tegn.
34. **Hvad ændrede pre-mortem?** Alle tre failure-historier skete delvist, og hver fallback blev brugt: keyword matching, at droppe trends til fordel for replikation, tidlig datainspektion. Ikke forudset: at et medlem forlod gruppen, hvilket førte til scope-indskrænkningen og frysningen i uge 9.
35. **Hvad ville I gøre med mere tid?** Gøre rapporten handlingsorienteret (de få vigtigste tools, links til rigtige opslag); nye danske opslag fra én scraper; vokabularudvidelse evalueret på nyligt labelede opslag; en trial med ikke-peers, der adskiller accuracy fra over-reliance.

---

## 5. Kode I skal kunne åbne og forklare (med linjenumre i den afleverede zip)

| Kunne udenad | Hvad I skal sige |
|---|---|
| `skillradar/matcher.py` 121–150 (`is_abbrev`, `aliases`, `alias_key`) | de fire regler i Table 1 |
| `skillradar/matcher.py` 174–224 (`__init__`, `explain`, `extract_tools`) | alias-tabel, popularity tie-break, opslag af fraser på op til 8 ord |
| `skillradar/demand.py` 47–53 (`ROLE_PATTERNS`), 96–101 (`text_hash`), 165–185 (`load_posting_tools`), 197–205 (`wilson`) | roller, dedup, Eq. 1 med Wilson |
| `skillradar/report.py` 55–82 (`build_report`) | Eq. 2: top-15 med ≥ 5 %, coverage, missing = T \ C |
| `skillradar/llm_matcher.py` 170–180 (`grounded`), 308–319 (`Linker.link`) | citat-tjek, alias → embedding (slået fra) → OOV |
| `skillradar/robustness.py` 51–64 (`spearman`, `boot_shares`) | rank correlation; bootstrap via multinomiale vægte = resampling af opslag |
| `evaluation/evaluate.py` 126–160 (`Counts`), 187 (`score_item_lenient`), 231 (`paired_bootstrap`), 273 (`kappa`) | hvordan hvert tal i Table 2, 4 og 5 beregnes |
| `app.py` 229 (`step_check`), 315 (`step_report`) | brugerflowet; hvor R3 og R2 sker |

**Live-ændringsøvelser (5 minutter hver, lav dem to gange):**
1. I `report.py`, ændr `top=15` → `10`. Kør CLI-rapporten (`uv run python main.py report …`, se README), og forklar, hvordan coverage ændrer sig.
2. I `matcher.py`, fjern `"Go"` fra `CASE_SENSITIVE`, kør `uv run pytest -q tests/test_matcher.py`, og forklar, hvilken test der fejler og hvorfor.
3. I `demand.py`, kald `wilson(1, 10)` og `wilson(1, 1000)`, og forklar, hvorfor det første interval er så bredt.
4. Åbn `tests/test_study_logging.py`, og forklar `test_rejects_personal_cv_fields` og `test_free_text_is_capped`: hvordan de viser, at ingen CV-tekst kan ende i study-loggen.
5. Kør `uv run python main.py report my_cv.pdf "data scientist" --explain`, og forklar, hvilke ord der matchede hvilket tool.

---

## 6. Gør og lad være

**Gør, fordi det løfter karakteren:**
- Tag selv de svage punkter op: data scientist borderline, Goal 3 delvist opfyldt, kun én rolle testet, "14 of 15", den manglende O*NET-fil.
- Svar i formen **påstand → tal → hvor det kommer fra → hvad det ikke viser**.
- Sig "vi besluttede … fordi …", og nævn det alternativ, I fravalgte.
- Brug rapportens præcise tal (eksaminatorerne har PDF'en åben).
- Svar begge to på tekniske spørgsmål. Bedømmelsen er individuel, og contributions-tabellen siger 50/50.
- Hvis I ikke ved det: "Det testede vi ikke. Sådan ville vi gøre det." Det er et godt svar.

**Lad være, fordi det trækker ned:**
- Påstå ikke, at der er en trænet model eller ML-model; der er ingen, og det er fint.
- Sig ikke "Claude skrev det, så jeg er ikke sikker". Ej det i overensstemmelse med Appendix B.
- Kald ikke data scientist "klart opfyldt", og kald ikke Goal 3 en succes.
- Opfind ikke tal; sig "det står i Table X", og slå det op.
- Forsvar ikke "14 of 15"-tastefejlen; ret den.
- Overdriv ikke peer-trial'en (n = 6, peers, deskriptiv).
- Lad ikke én person svare på det hele.

---

## 7. Tjekliste til dagen

- [ ] Laptop med GitHub-repoet, **inklusive `data/onet/software_skills.csv`**, og `uv sync` kørt
- [ ] `uv run pytest -q` → 112 passed, 8 skipped, 1 xfailed uden data; flere består, når data er til stede
- [ ] Appen åbner lokalt (`uv run streamlit run app.py`); hosted link tjekket; et demo-CV, der ikke er en deltagers
- [ ] Rapport-PDF åben; slides med backup-slides; kend slidenumrene på backup-slides
- [ ] Peer-trial-detaljer fra Sheet'et: hvem der fik brug for hjælp, ved hvilken opgave, og hvilket tool der blev tilføjet
- [ ] Begge kan give 60-sekunders-pitchen og svarene på spørgsmål 3, 14, 18, 20–22, 30 og R4-forbeholdet uden noter
- [ ] Aftalt hvem der åbner hvilket emne, og øvet i at bytte
