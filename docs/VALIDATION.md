# Reproduction and validation

Run commands at the repository root. Local checks do not need a paid API. The optional rubric rerun is the only command below that makes new paid model calls.

## 1. Inspect the release offline

```bash
python -B tools/review.py
```

This replays the verifier using the committed answers and reads the archive in place. It checks all files listed in the trajectory manifest, including the original ATIF bytes of each trial. It verifies the label derivation against the annotation records and reconstructs the frozen file digests. The last line tests synthetic inputs. It does not rerun a hosted model.

To recreate the viewer after changing its source data, run `python -B tools/build_viewer.py`. The existing viewer works without that step.

## 2. Run the actual Harbor task

The local checks used Harbor 0.27.0 in Python 3.12 on WSL2 with Linux x86-64 Docker. A reproducible example follows.

```bash
python3.12 -m venv ../q07-venv
source ../q07-venv/bin/activate
python -m pip install harbor==0.27.0
T=tasks/mathematical-sciences/statistics/panoramic-screening-q07
bash tools/run_checks.sh "$T" ../q07-local-jobs
```

The runtime uses 4 CPU cores and 16 GiB for solving, with 1 CPU and 1 GiB for verification. No GPU is requested. The script uses fresh directories, no retries and an independent verifier. It fails if Harbor records an exception, even if the CLI returns a successful process exit. The local [Docker adapter](../tools/isolated.py) applies a network-free Compose configuration at container start and inspects the resulting containers. The course task declares a public solver and a network-free verifier as required by the course checker. Local control runs impose the stronger offline restriction on both roles.

| Local control | Observed result | Scope |
|---|---|---|
| Original binary packaging | Oracle 1, nop 0 | Real Q07, locally restored |
| Git-compatible split packaging | Oracle 1, nop 0 | Real Q07, same frozen images, reference and detector |
| Synthetic signal test | Oracle 1, nop 0 | Tests artifact handoff only |

The specialist runs fresh inference. The verifier receives only `/app/output/predictions.json`. In each nop run that file is intentionally absent, so a message about a missing artifact during collection is expected. The checked verdict must still be 0 with no trial exception. See [control records](controls.json).

## 3. Binary layout and historical version

The 192,014,550-byte specialist file and 174,729,454-byte CPU Torch wheel each ship as five numbered parts. The Oracle script concatenates its weight parts in a temporary directory inside the Oracle container. The detector checks SHA-256 and loads the NPZ with pickle disabled. The image build reassembles the wheel before the offline, hash-locked pip install. No model weights or solution code are copied into the solver image.

The historical runs predate this packaging, author metadata and expanded reports. Their task checksum therefore differs from that of the published folder. To restore the **exact 37 files** used by the earlier trials, including the historical metadata and its limitations, use a new directory.

```bash
python -B tools/materialize.py --out ../historical/tasks/mathematical-sciences/statistics/panoramic-screening-q07
```

This uses the release files and the original seven small text documents in [the manifest](../tools/frozen_manifest.json). It checks every reconstructed file before reporting success. The original documents describe the earlier local research state. The new author report and evidence belong to the review release.

## 4. Course checks

Use a checkout of [terminal-bench-science](https://github.com/HKUSTGZ-DSAIL/terminal-bench-science) at commit `4b5144d6efdb1811c0092c9d304e367cb4fceb15` and run the following in the Linux environment above.

```bash
bash tools/static_checks.sh ../terminal-bench-science ../q07-static
```

The [local checklist](static-results.csv) covers the 25 task shell checks, Python binary reward and rubric consistency checks. It does not reproduce the hosted similarity, prohibited-use, issue, PR, scoring or acceptance workflows. No course grade is inferred.

## 5. Optional paid rubric review

Read the [evaluation notes](ANALYSIS.md) first. The analysis agent requires the same Harbor environment and an AiHubMix account with model access. It sends task text, annotations, the five images and each released trial's evidence to an external model. It does not provide the judge with the offline conclusions. The command requires an explicit payment flag and a fresh directory outside the checkout. The token is read interactively and never belongs in Git.

```bash
python -B -m tools.run_analysis ../fresh-analysis ../terminal-bench-science/rubrics/trial-analysis.toml --paid-review
```

Omitting `--paid-review` only stages the inputs and checks their paths. The agent uses one exclusive request slot per trial. The listed-price reservation is based on the published context limit and output cap. Consult the provider's current pricing before rerunning. The model judge is an additional source of evidence and cannot establish that the clinical reference is free of uncertainty.

## 6. Optional synthetic plumbing test

```bash
python -B tools/make_demo.py --out ../q07-synthetic-check
bash tools/run_checks.sh ../q07-synthetic-check ../q07-demo-jobs
```

The deterministic calibration panels use seed 5002. The mean-intensity decoder never accesses the verifier key. Synthetic scores are excluded from all Q07 comparisons.
