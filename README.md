<h1>
<picture>
  <source media="(max-width: 560px) and (prefers-color-scheme: dark)" srcset="docs/repository/cover-phone-dark.svg">
  <source media="(max-width: 560px)" srcset="docs/repository/cover-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/repository/cover-dark.svg">
  <img src="docs/repository/cover.svg" width="100%" alt="AI Evaluation Task: Reporter-Gene Potency Assay Qualification. Schematic illustration. A grid of microplate wells fades into two parallel S-shaped response curves.">
</picture>
</h1>

<p align="center"><a href="TASK.md"><b>Task</b></a> · <a href="#status"><b>Status</b></a> · <a href="#run"><b>Run</b></a> · <a href="app/"><b>Files</b></a></p>

Qualify a cell-based reporter-gene potency assay from its plate, dilution and liquid-handler records: relative potency of each control against the reference, curve acceptance, accuracy, precision and the study verdict.

<picture>
  <source media="(max-width: 560px) and (prefers-color-scheme: dark)" srcset="docs/repository/guide-phone-dark.svg">
  <source media="(max-width: 560px)" srcset="docs/repository/guide-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/repository/guide-dark.svg">
  <img src="docs/repository/guide.svg" width="100%" alt="Synthetic study sets. 3 practice, signed example reports. 5 held out, private evaluation.">
</picture>

**On download.** The public package contains three fictional studies with reports. The five additional studies and the verifier remain private.

A simulator generated the studies from fixed seeds. All plates, lots, analysts and instruments are fictional.

## Science

A qualification study runs several assay plates. Each plate carries a reference standard and control samples as serial dilutions, and a luminometer reads every well. Each series follows a four-parameter logistic curve in the logarithm of its concentration, and a control's relative potency is the reference's midpoint concentration over the control's. A study is qualified when every control is accurate and the assay is precise enough.

`app/RECORDS.md` describes the seven record files of a study and `app/PROTOCOL.md` holds the standards the signed-off reports follow.

## What is here

- `TASK.md`: the task statement.
- `app/potency.py`: the starter file with the entry point to implement.
- `app/RECORDS.md` and `app/PROTOCOL.md`: the record formats and the qualification standards.
- `app/studies/` and `app/reports/`: three studies with their signed-off reports.
- `app/check_practice.py`: compares the module's decisions with the signed-off reports.
- `Dockerfile`: the image the task was written against.

Practice data: Three synthetic practice studies with fictional QA sign-offs (`QS-6103`, `QS-6104`, `QS-6105`), each with its report.

Not included: Five further studies waiting for review. Every control's accuracy, the precision flag, the verdict and the set of invalid curves have to be right on each of them. The module must also run within the time limit. These files are not in this repository.

## Status

The starter raises `NotImplementedError`. No reference solution is included.

| Stage | What to expect |
|---|---|
| On download | `check_practice.py` runs to the end and prints `analyze() raised NotImplementedError` for each of the three synthetic practice studies. That confirms the package is in place. |
| After you implement `app/potency.py` | `check_practice.py` reports whether each practice study agrees with or differs from its fictional signed-off report. |
| Private | Five further studies and the verifier. Agreement on the practice studies does not establish a pass there. |

## Run

Limits: Two minutes per study, Python standard library, NumPy and SciPy.

After implementing the starter, analyze one practice study:

```
cd app
python3 -c "import potency; print(potency.analyze('studies/QS-6103'))"
```

Check against the practice data, before or after implementing:

```
cd app
python3 check_practice.py
```

To build the image: `docker build -t potency-assay-qualification .`

## Reference solution and verifier

The reference solution, held-out cases and grading code remain private. The public package contains only the materials intended for participants.
