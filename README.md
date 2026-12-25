# lab-fit-survey

## Purpose

I am choosing a research lab for a master's program in Japan. So far I have been choosing by the impression that each lab's keywords give me. This repository replaces that with a comparison based on evidence: I read papers from five candidate labs, reproduce some of them, and check two things for each lab.

1. Do the lab's topics and direction fit me?
2. Can I find a research topic of my own inside that lab's line of work?

What I want to do is develop and validate methods for network science or for fields that combine the humanities and social sciences with computing, or work on big-data engineering more broadly. I am wary of research that repeats existing methods without checking robustness, so every reading note looks at how a paper validates its claims, not only at what it claims.

## Candidate labs

| Folder | Lab | Area |
|---|---|---|
| `labs/toriumi` | Fujio Toriumi, University of Tokyo | Computational social science |
| `labs/shudo` | Kazuyuki Shudo, Kyoto University | Network measurement and estimation |
| `labs/onizuka` | Makoto Onizuka, Osaka University | Graph learning and databases |
| `labs/yanagisawa` | Hideyoshi Yanagisawa, University of Tokyo | Mathematical models of emotion (kansei) |
| `labs/nagata` | Noriko Nagata, Kwansei Gakuin University | Applied kansei engineering |

## Layout

```
README.md        this file (English)
DECISIONS.md     what was decided without asking, and why (Korean)
COMPARISON.md    comparison tables on the five criteria (Korean)
my-work/         my own first-author paper, used only to understand my working style
labs/<lab>/
  papers.md      three candidate papers, two chosen to read, one alternative
  notes/         one reading note per paper read
  repro/PLAN.md  reproduction plan for one paper (no code yet)
  topics.md      empty; I fill in research topic ideas myself
```

Notes and all documents other than this README are written in Korean.

Each reading note is organized around five questions:

1. What counts as a contribution in this paper?
2. How is the experiment section built: a benchmark table, or a design that shows when the method breaks?
3. What work does reproducing it actually take?
4. What skills are left in my hands after reproducing it?
5. What limitations or open problems remain? What the paper states and what I noticed while reading are kept apart.

## What has been done (first run, 2026-12-19)

- My own paper is in `my-work/`, with a short memo on how its methods section selects, combines, and validates methods.
- For each of the five labs: three candidate papers were found on the web and recorded in `papers.md`, two were read in full and written up in `notes/`, one was chosen for reproduction and planned in `repro/PLAN.md`, and `topics.md` was created empty.
- `COMPARISON.md` holds a first draft of the comparison across the ten papers that were read.
- No reproduction code has been written or run. Nothing in this repository is a reproduced result yet.

Papers read and reproduction targets:

| Lab | Read | Reproduction target |
|---|---|---|
| Toriumi | Multilingual analysis of pro-Russian misinformation on Twitter (Scientific Reports 2024); steering polarization toward consensus in signed majority-vote opinion models (Scientific Reports 2025). Re-selected on 2026-12-25 | Signed majority-vote model: parts A and B reproduce figures 1 and 3 and 16 cells of table 1 on four public SNAP networks; part C is an implementation with no numbers in the paper to compare against |
| Shudo | Social Graph Restoration (ICDE 2022); measurement error of clustering coefficients under missing nodes (Scientific Reports 2021) | Clustering-coefficient measurement error |
| Onizuka | GraphRAG for gene-set enrichment analysis (arXiv 2026, marked as accepted to IEEE BIBM 2026); higher-order class label connectivity for heterophilous graphs (ECML PKDD 2025). Re-selected on 2026-12-25 | ECML PKDD 2025 paper: table 5 and part of table 3 on four of the seven datasets |
| Yanagisawa | Free-Energy Model of Emotion Potential (Front. Comput. Neurosci. 2021); How predictability affects habituation to novelty (PLOS ONE 2021) | PLOS ONE 2021: model implementation plus re-analysis of the published spreadsheet |
| Nagata | Kansei evaluation model of smartphone protective films (Trans. Japan Society of Kansei Engineering 2023); impression estimation of suit patterns (IW-FCV 2023) | Protective-film paper, as an implementation on synthetic data, not a reproduction, because the rating data are not public |

## What could not be confirmed

Across all labs:

- DBLP blocked automated access, and Google Scholar was not checked. Paper lists come from lab or personal publication pages, arXiv, and publisher pages.
- Figures were read only through captions and the surrounding text. Curves and values that appear only in figures were not checked.
- Every time estimate in a `PLAN.md` is a guess. Nothing was timed.

Per lab:

- **Toriumi.** The first run found no official publication list and took candidates only from arXiv. A second search on 2026-12-25 found the lab's list (www.torilab.net/publications) and researchmap; the result is at the end of `labs/toriumi/papers.md`: all three candidates are 2026 preprints or accepted-only papers, and five peer-reviewed papers that the first run never considered are listed there. The two papers to read were then re-selected from that list on 2026-12-25 and read in full from the Europe PMC XML (the PDFs and the supplementary files could not be downloaded). The first-run notes are kept as additional notes. The WI-IAT 2026 proceedings entry and DOI for the first paper were not confirmed. The second paper is a preprint with no confirmed peer-reviewed venue. Neither paper gives a code or data URL.
- **Shudo.** The year of the move from Tokyo Institute of Technology to Kyoto University was not found; both papers read list Tokyo Institute of Technology. The Dropbox material that the papers point to responds, but its contents were not opened. For the ICDE paper, the claim that baselines and evaluation code are missing from the GitHub repository is inferred from file names.
- **Onizuka.** A second search on 2026-12-25 found one GraphRAG preprint with Prof. Onizuka as last author (arXiv:2610.30710, marked as accepted to IEEE BIBM 2026; proceedings entry not confirmed). It also showed that most of his 2024–2026 papers are on LLMs/agents and database systems, while all three candidates are graph papers; see the end of `labs/onizuka/papers.md`. The selection was then changed on 2026-12-25: the GraphRAG preprint replaces the NeurIPS 2022 paper, whose note is kept as an additional note, and the reproduction target moved to the ECML PKDD 2025 paper. Both papers read are still graph papers. For GNN-to-MLP distillation still only a three-page student abstract was found. Whether the pre-generated graphs are still downloadable, and how the code handles seeds and best parameters, was not checked.
- **Yanagisawa.** Equations 7–9 of the PLOS ONE paper were confirmed from the typeset PDF on 2026-12-25, but their derivation from Equation 6 was not re-derived. The equation objects in the supplementary `sup_math_deriv.docx` could not be read. The contents of the OSF repository cited by the 2025 paper were not seen.
- **Nagata.** Table and figure values of the protective-film paper (path coefficients, factor loadings) could not be extracted. No DOI was found for the IW-FCV paper. Only the first part of the lab's long publication list was read.

## Two sessions wrote to this folder at the same time

During the first run a second Claude session was given the same task in this folder, and the two overwrote each other's files under `labs/`. The other session stopped writing once this was noticed. What that left behind:

- **Toriumi.** `papers.md` and two notes come from this session. Two further notes on different papers (`lavi-localized-attack.md`, `ragebait-japanese-x.md`) come from the other session. They are committed and listed at the end of `papers.md`.
- **Shudo.** `notes/clustering-missing-nodes.md` is the other session's note; this session's note on the same paper was deleted by the other session before it was committed. `repro/PLAN.md` is this session's plan with edits from the other session.
- **Onizuka.** Both sessions read the same two papers. This session's notes are committed. The other session's two notes on the same papers (`beyond-realworld-benchmarks.md`, `lcc-heterophily.md`) were never committed and were later deleted by the session that wrote them, so each paper has one note.
- **Yanagisawa.** `papers.md`, two notes, and `repro/PLAN.md` come from the other session. The 2025 note comes from this session, so there are three notes.
- **Nagata.** `papers.md`, the suit-pattern note, and most of `repro/PLAN.md` come from the other session. The protective-film note comes from this session; the other session's note on that paper was overwritten.

## Notes checked against the papers (2026-12-25)

The six notes written by the other session were compared with the paper PDFs after the first run: Shudo `clustering-missing-nodes.md` (0 corrections), Yanagisawa `yanagisawa2021-free-energy-emotion-potential.md` (3) and `ueda2021-habituation-novelty.md` (3, plus 3 in `repro/PLAN.md`), Nagata `tsumura2023-suit-multiscale-cnn.md` (3), Toriumi `lavi-localized-attack.md` (0) and `ragebait-japanese-x.md` (2). Each note records this in a `원문 대조` line under its header, and nine cells of `COMPARISON.md` were corrected. Figures were checked from rendered page images only where a note says so. Still unconfirmed: the GitHub repository name and licence in the LAVI note, and the publication date in the Shudo note.

## Review order

1. `DECISIONS.md`: check whether any decision should be overturned, starting with the section on the two sessions.
2. `COMPARISON.md`: get the overall picture across the five criteria.
3. For each lab, `papers.md` first (is the choice of two papers right?), then the two notes, then `repro/PLAN.md`. Suggested order by how much is unresolved: Toriumi, Yanagisawa, Nagata, Onizuka, Shudo.
4. Write `>> 진행` at the end of each `repro/PLAN.md` that should be run.
5. Write research topic ideas in each `topics.md`.

## Review workflow

Leave review comments as lines that start with `>> ` in any file, on GitHub or locally, then say "리뷰 반영해". Each `>> ` line is handled and answered on the line below with `<< `. Reproduction code is written and run only for labs whose `repro/PLAN.md` contains `>> 진행`.

## Rules for this repository

- Only verified papers are recorded. Anything not found is marked as not found.
- A note based on the abstract alone says so at the top.
- Reproductions fix seeds, run several seeds, and report the spread. A result is called reproduced only when the numbers were obtained here.
- Only public datasets are used. Where the experimental data are not public, the model is implemented and simulated, and the work is labeled an implementation, not a reproduction.
- PDFs of candidate-lab papers and downloaded datasets are not committed.
