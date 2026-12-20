# Panoramic Dental Screening Benchmark

**DSAA 5002 Bonus Project** · YanboHE · HKUST(GZ) · Medical image data mining

Can general-purpose multimodal models and agents identify which dental findings are present on a panoramic radiograph without missing a finding or reporting one that is absent?

[Task instructions](tasks/mathematical-sciences/statistics/panoramic-dental-screening/instruction.md) · [Author report](tasks/mathematical-sciences/statistics/panoramic-dental-screening/authoring/README.md) · [Results](docs/RESULTS.md) · [Evidence](tasks/mathematical-sciences/statistics/panoramic-dental-screening/authoring/evidence/README.md) · [Harbor analysis](docs/ANALYSIS.md) · [Validation](docs/VALIDATION.md)

## Clinical background

Dentists often review large numbers of panoramic radiographs. Missing a lesion can delay follow-up, while misclassifying a finding or reporting one that is absent can prompt unnecessary rechecks. Even after spotting an obvious abnormality, the reader still needs to examine both dental arches for other findings.

This benchmark tests how well general-purpose models and agents handle this part of dental image interpretation. For each of five radiographs, they must decide whether each of six findings is present. A missed finding and an extra finding both count as errors. The task measures agreement with the annotated images and covers only one part of a clinical diagnosis.

## For the reviewer

This submission contains **one [Harbor task](tasks/mathematical-sciences/statistics/panoramic-dental-screening/README.md)**. The [course checklist](docs/VALIDATION.md#course-submission-checklist) maps each required file to its location and separates local checks from course grading.

Download or clone the repository, then open **[viewer.html](viewer.html)** locally. GitHub shows the HTML source in the browser. The offline page lets you switch films, toggle annotations, zoom and compare each model's answers against the reference. It loads local files only.

[![Offline review page with the first radiograph, annotation overlays and model disagreements](docs/viewer-preview.png)](viewer.html)

The [five masked images](tasks/mathematical-sciences/statistics/panoramic-dental-screening/environment/data/), [de-identified annotation records](tasks/mathematical-sciences/statistics/panoramic-dental-screening/authoring/provenance/annotations/README.md), [specialist code](tasks/mathematical-sciences/statistics/panoramic-dental-screening/solution/), [verifier](tasks/mathematical-sciences/statistics/panoramic-dental-screening/tests/), and [trajectory archive](tasks/mathematical-sciences/statistics/panoramic-dental-screening/authoring/evidence/trajectories.zip) are included. The two largest binaries each use five regular Git files. No Git LFS, model download, API key or GPU is needed for local verification.

**This is an open review package.** It reveals the answers. For an independent run, give the solver only the task instructions and environment. Keep it offline and do not mount the checkout, reviewer page, tests, solution, prior runs or annotations. A previously exposed question cannot serve as a fresh blind trial.

## Radiographs and annotations

According to the project owner, three licensed dentists annotated a collection of **more than 3,000 panoramic radiographs**. Their affiliations were the **Faculty of Dentistry at the University of Hong Kong**, **Peking Union Medical College** and the **Xiangya School of Medicine at Central South University**.

We limited the course task to **five radiographs** to fit the assignment scope and API budget. The [annotation records](docs/DATA.md) include model-assisted marks and clinician edits. They do not establish that all three dentists read every film independently.

## What the task measures

The answer uses `panoramic-dental-screening` as the `question_id`. Each image gets a vector of six integers, ordered as caries, periapical lesion, direct coronal filling, root canal treatment, implant and missing tooth. The verifier awards one point only for a valid submission matching all 30 decisions.

**None of the nine completed single-turn trials passed.** The models matched 203 of 270 individual decisions. Caries and periapical lesions accounted for 51 of the 67 disagreements.

| System | Correct decisions per run | Exact task passes |
|---|---|---:|
| DeepSeek V4.1 Flash | 24, 21, 22 | 0/3 |
| HY-4 | 22, 21, 20 | 0/3 |
| Qwen3.8-Max | 24, 25, 24 | 0/3 |

The three general models received the same images together and answered once per trial. The table excludes six disconnected attempts. The [full results](docs/RESULTS.md) separate these trials from the earlier interactive Codex CLI runs.

**Supplementary frontier comparison.** GPT-6 Astra scored 23, 23 and 25 out of 30 with Codex CLI. After repeated timeouts in our Claude Opus 5.5 testing left us without a complete answer, we used **GPT-6.3 Astra**, the latest Astra version we tested, in Claude's place for this comparison. It scored 28, 27 and 26. Neither GPT series passed a full run. The [interrupted Claude session](docs/RESULTS.md#separate-controls-and-cli-experiments) is unscored. The course still evaluates GPT-6 Astra and Claude Opus 5.5.

## Reproduce the checks

**Harbor controls.** The OralXrays-9-G CPU oracle matched all 30 decisions and received reward 1. The nop agent submitted no file and received reward 0. These [checks](docs/VALIDATION.md) verify the scoring pipeline. All runs use the same five films, so the results cannot establish clinical accuracy on new patients.

From the repository root, use Python 3.11 or newer. This first command uses only the standard library and never calls a model service.

```bash
python -B tools/review.py
```

It verifies the 37 historical task files, both split binaries, five PNGs, all 96 annotation records, 30 derived labels and 168 archive members. It regrades the nine actual submissions, then checks 30 one-bit errors on an independent synthetic fixture.

To run the **real CPU oracle and nop**, use a Linux x86-64 host or WSL2 with Docker Compose, Harbor 0.27.0 and Python 3.12. The pinned base image must be available locally or reachable for the first build. The local adapter checks that both runtime containers have no network access. Use a fresh output directory on each run.

```bash
T=tasks/mathematical-sciences/statistics/panoramic-dental-screening
bash tools/run_checks.sh "$T" ../screening-jobs
```

For an offline check using synthetic images, run `python -B tools/synthetic_control.py`. For the historical task and the course checks see [reproduction details](docs/VALIDATION.md).

## Reading the evidence

- [Nine per-trial reviews](tasks/mathematical-sciences/statistics/panoramic-dental-screening/authoring/failure_analysis/) and [trial table](tasks/mathematical-sciences/statistics/panoramic-dental-screening/authoring/evidence/runs.csv)
- [Annotation conventions and coordinate mapping](tasks/mathematical-sciences/statistics/panoramic-dental-screening/authoring/provenance/annotations/README.md) and [shortcut audit](tasks/mathematical-sciences/statistics/panoramic-dental-screening/authoring/reward_hacking.md)
- [Data scope, model notices and disclosure](docs/DATA.md)

This repository is for research and teaching only.
