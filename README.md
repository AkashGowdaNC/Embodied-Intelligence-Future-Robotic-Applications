# UW-SAFE — COMPLETE PROJECT DOCUMENT

**Everything about the project, in one place.**

**Team:** Akash Gowda N C, Mohammad Sakeeb, [third member if any]
**Guide:** Vinay [surname], Dept. of AI & ML
**Institution:** Navkis College of Engineering, Hassan, Karnataka — affiliated to VTU Belagavi
**Target:** ICIEURS 2026, Track 04 — AI, Embodied Intelligence & Future Robotic Applications
**Conference:** NMAM Institute of Technology, Nitte — 19–20 November 2026
**Paper deadline:** 15 September 2026
**Document date:** 21 August 2026

---

# TABLE OF CONTENTS

**PART A — UNDERSTANDING IT**
1. What we are building
2. The problem statement
3. The solution
4. What makes it unique
5. Where this is used in the real world

**PART B — BUILDING IT**
6. System architecture
7. The three components
8. Technology stack
9. Datasets
10. Code walkthrough
11. Step-by-step build instructions

**PART C — THE RESEARCH**
12. Experiments to run
13. Results to produce
14. The paper

**PART D — EXECUTING IT**
15. Day-by-day timeline
16. Team roles
17. Complete action checklist
18. Conference logistics
19. Future work
20. How to defend it — expected questions

---

# PART A — UNDERSTANDING IT

## 1. WHAT WE ARE BUILDING

### 1.1 In one sentence

> A system that finds plastic trash in underwater photos and refuses to act when it isn't sure — plus proof of whether the standard "clean the photo first" step actually helps or hurts.

### 1.2 Picture it

There is a robot in the sea. It has a camera. Its job is to find plastic trash and pick it up.

Our software sits inside that robot. A photo comes in. Two things can happen:

- **"Bottle, 91% sure"** → robot picks it up
- **"I'm not sure"** → robot leaves it alone and flags it for a human

That's the system. **A robot that knows what it doesn't know.**

### 1.3 The question we hit while building it

Underwater photos come out blue and foggy. There is software that cleans them up — makes them bright and clear.

Should we use it before feeding photos to our detector?

Sounds obvious — of course a clearer photo helps. But when we went looking for proof, we found none. Hundreds of papers on cleaning software, and every one of them only proves *the photo looks nicer to a human*. Not one checks whether the machine performs better.

So we test it ourselves. **That test is our research contribution.**

### 1.4 The three parts

| Part | What it is |
|---|---|
| **1. The system** | Finds trash underwater, asks a human when unsure |
| **2. The test** | Does photo-cleaning help the detector or hurt it? |
| **3. The tool** | That test, released free so anyone can run it on their own setup |

These are not three separate projects. Part 2 is a question that comes up naturally while building Part 1. Part 3 is Part 2 made reusable.

---

## 2. THE PROBLEM STATEMENT

### 2.1 Plain version

Underwater photos are bad — blue, foggy, dark. This is physics, not a bad camera:

- **Red light dies first.** Water absorbs long wavelengths fastest. Red is gone by about 5 metres, then orange, then yellow. Blue survives longest. That's why underwater footage is blue-green — the red information *never reached the sensor*. You cannot undo it; the data is gone.
- **Particles create a veil.** Sediment and plankton scatter light. Your own lamp bounces off particles in front of the lens and comes straight back — like high beams in fog. Adding light makes it *worse*.
- **Lighting is uneven.** Lamps make a bright centre and dark corners, and everything moves as the robot moves.

Researchers built cleaning software to fix this. To prove their software works, they use a score.

**That score measures one thing: does the photo look good to a human?**

But underwater, no human is looking. The photo goes straight into a detector — a neural network that finds objects and drives the robot. Often nobody ever sees the frame.

**So the software is graded by human taste, but used by a machine. Nobody checked those two things agree.**

### 2.2 Why they might not agree

Three concrete mechanisms:

1. **Cleaning software invents things.** The blue photo lost real information. Learned models *guess* and paint in plausible detail. Looks sharp to you; to the detector, that invented texture can look like an object edge.
2. **It changes the statistics.** The detector learned what normal underwater photos look like. Cleaning shifts contrast, colour and noise away from that. You've deliberately introduced a mismatch.
3. **It sharpens the wrong things.** Sharpening amplifies backscatter particles too — which then look like small objects.

### 2.3 The second problem — confident wrongness

The detector doesn't just say "bottle." It says **"bottle — 91% sure."**

That number drives decisions:
- High confidence → act
- Low confidence → call a human

Think of two weak students in an exam:
- **Student A** doesn't know, and says "sir, I'm not sure." → Fine, you can help.
- **Student B** doesn't know, but writes it confidently. → Dangerous. Nobody knows they're wrong.

**Our question: when the water gets dirty, does the robot become Student B?**

If accuracy collapses but confidence stays high, the robot never calls the human. It confidently grabs live coral thinking it's plastic. That's the failure that actually endangers a mission — and nobody has measured it underwater.

### 2.4 Formal version (for the paper)

> Underwater image enhancement is evaluated almost exclusively using human-perception proxies (PSNR, SSIM, UIQM, UCIQE), yet its principal real-world consumer is an automated perception system aboard an autonomous underwater vehicle. Whether improvements in perceptual quality translate to improvements in machine perception remains largely unverified. Furthermore, it is unknown whether detectors operating on degraded or enhanced underwater imagery remain calibrated — that is, whether their confidence estimates continue to reflect their actual reliability as water conditions worsen. This gap matters because autonomous systems act on those confidence estimates.

---

## 3. THE SOLUTION

### 3.1 What we do

We build the trash-finding system that asks a human when unsure. While building it, we test whether cleaning the photos helps. We release the test as a tool.

### 3.2 The analogy that makes it click

**Water purifiers.** Companies prove their purifier works using a **TDS meter** — a number that goes down after purifying. Every ad shows it.

But TDS only measures dissolved minerals. **It does not measure bacteria at all.** You could have TDS of 10 — a beautiful number — with water full of bacteria that makes you sick.

The industry measures TDS. Your body cares about bacteria. Two different things, and everyone assumes they go together.

**Same shape as ours:** The industry measures *how nice the photo looks*. The robot cares about *whether the detector finds the object*. Two different things, and everyone assumes they go together.

What would we do in the purifier version? Not build a purifier. Buy 5 purifiers, measure **both** numbers for each, put them in a table, and see if they match.

**That is exactly our project.** Photos instead of water. Beauty score instead of TDS. Detector accuracy instead of bacteria count.

### 3.3 The table that is the whole paper

*(Example numbers only — producing the real ones IS the project)*

| What we tested | Beauty score | Detector accuracy |
|---|---|---|
| Original blue photos — no cleaning | 2.1 (ugly) | **58%** |
| Cleaned with software A | 4.6 (beautiful) | 61% |
| Cleaned with software B | 4.8 (most beautiful) | **49%** ⚠ |
| Cleaned with software C | 3.9 (average) | **67%** ⚠ |

Read it carefully. Software B is the **prettiest** but made the detector the **worst** — worse than doing nothing. Software C is only average-looking but helped the **most**.

Beauty and usefulness moving in opposite directions. **That's the finding.**

---

## 4. WHAT MAKES IT UNIQUE

### 4.1 The honest framing

We are **not** inventing the robot. Not inventing the cleaning software. Not inventing the detector. **All three already exist.**

We are inventing **the measurement** — and the safety layer on top.

That is legitimate research. Finding out that something everyone believed is wrong is a real contribution. You don't have to build a new machine to publish.

### 4.2 Our four claimed contributions

1. **UW-Bench** — a controlled underwater degradation suite: 6 corruption types × 5 severity levels, derived from underwater physics rather than generic noise. Released publicly. *Nobody has built an underwater-specific one.*
2. **The utility-gap study** — first systematic measurement of whether perceptual enhancement quality predicts detection performance, across multiple methods, detectors and datasets.
3. **The calibration study** — first characterisation of detector calibration drift under graded underwater degradation.
4. **UW-SAFE** — a selective-prediction wrapper giving operators a quantified risk–coverage guarantee for setting the human referral rate.

### 4.3 Where the real novelty sits

Not in any single piece — in the **combination**: underwater-specific physically-grounded degradation + calibration analysis + deployable gating policy, in one study, with released code.

### 4.4 Be honest about overlap

Some related work exists and you **must** find it in week 1. Likely partial overlaps:

- Task-driven evaluation of dehazing in autonomous driving
- A few underwater papers touching enhancement + detection jointly
- ImageNet-C and general robustness benchmarks
- Selective prediction / conformal prediction literature

**This does not kill the project.** It sharpens the framing. State precisely what is ours and what is prior. **Reviewers punish overclaiming far harder than modest claiming.**

---

## 5. WHERE THIS IS USED IN THE REAL WORLD

This is the first question your teacher will ask. Concrete answers:

| Application | Reality today |
|---|---|
| **Fish farming** | Companies sell AI ROVs for aquaculture net-pen inspection with 4K cameras and target-locking. Norwegian salmon farms use them to find net holes and check fish health. |
| **Ship hulls** | ROVs and AUVs now inspect hulls, rudders and propellers, with regulators increasingly accepting robot-assisted in-water surveys instead of divers. |
| **Plastic cleanup** | Faster-RCNN, SSD and YOLO variants have been tested for real-time marine plastic detection to support AUV collection missions. |
| **Oil & gas** | Subsea pipeline and mooring inspection. |
| **Defence** | Mine detection and harbour security. |

**India connection for your guide:** NIOT Chennai builds AUVs, and the Samudrayaan deep-ocean programme is active. This is a live national research priority.

**Every one of these systems faces our question and has no answer to look up.**

---

# PART B — BUILDING IT

## 6. SYSTEM ARCHITECTURE

```
              camera frame (underwater photo)
                          |
                          v
        +-----------------------------------+
        |  DEGRADATION (experiments only)   |   <- UW-Bench, for testing
        |  attenuation / backscatter /      |      robustness
        |  turbidity / blur / dark / hotspot|
        +-----------------------------------+
                          |
                          v
        +-----------------------------------+
        |  ENHANCEMENT (optional)           |   <- Part 2 tells us whether
        |  clahe / gray_world / udcp /      |      to keep this at all
        |  fusion / FUnIE-GAN               |
        +-----------------------------------+
                          |
                          v
        +-----------------------------------+
        |  DETECTOR  (YOLOv8 / YOLOv11)     |
        +-----------------------------------+
                          |
                          v
          detections: [box, class, confidence]
                          |
                          v
        +-----------------------------------+
        |  UW-SAFE GATE: confidence >= tau? |
        +-----------------------------------+
              |                        |
              v                        v
        ACT (robot picks up)     REFER (human checks)
```

**Key design point:** the gate threshold is **not** a fixed number we guess. We compute the full risk–coverage curve and let the operator choose based on how much error they can tolerate.

---

## 7. THE THREE COMPONENTS

### 7.1 Part 1 — UW-SAFE (the system)

**What it does:** wraps any detector so it refuses to act when uncertain.

**The gate answers the operator's actual question:**

> "I can tolerate 10% error. What threshold achieves that, how much can the robot do alone, and how many frames land on my desk?"

`threshold_for_target_risk()` returns exactly that. It also **correctly reports infeasibility** — if no threshold hits the target, the honest answer is that the detector cannot be safely deployed at that condition under *any* gating policy. That negative result is valuable, not a failure.

**Metrics:** coverage, selective risk, AURC (area under risk–coverage curve; lower is better), referral rate.

### 7.2 Part 2 — The utility-gap study (the test)

**Two protocols, kept separate:**

- **Protocol A — test-time preprocessing.** Detector trained on raw, tested on raw vs each enhancement. **One** training run. Answers: *"should I bolt enhancement onto my existing system?"*
- **Protocol B — matched training.** Detector trained AND tested on the same enhancement. N training runs, expensive. Answers: *"should I build my pipeline around enhancement from the start?"*

**Keeping these separate is itself a contribution** — the literature often conflates them, and they can give opposite answers.

**The central analysis:** correlate each method's beauty score (UIQM, UCIQE) against its detection benefit (ΔmAP). Report Pearson and Spearman with p-values and n.

### 7.3 Part 3 — UW-Bench (the tool)

Six corruptions, each grounded in real underwater optics:

| Corruption | Physical basis | Severity range |
|---|---|---|
| `attenuation` | Wavelength-dependent absorption (Beer–Lambert). Red dies first. | depth 0.4 → 2.6 |
| `backscatter` | Lamp light scattering off particles into the lens | veil 0.10 → 0.60 |
| `turbidity` | Forward scattering by suspended matter | sigma 0.8 → 5.2 |
| `motion_blur` | Vehicle motion during exposure | kernel 3 → 21 px |
| `low_light` | Less ambient light at depth + sensor noise | gain 0.75 → 0.20 |
| `hotspot` | Non-uniform lamp illumination + vignetting | 0.15 → 0.80 |
| `combo` | All compounded, in physical order | 1 → 5 |

**Image formation model:**

```
I(x) = J(x)·t(x) + B·(1 − t(x))
t_c(x) = exp(−β_c · d(x)),   c ∈ {R,G,B}
β (BGR) = (0.25, 0.40, 0.90)
```

Red attenuates ~3.6× faster than blue, following Jerlov coastal water types.

**Release on GitHub with MIT licence + Zenodo DOI.** A citable artifact materially strengthens the paper.

---

## 8. TECHNOLOGY STACK

| Layer | Choice | Why |
|---|---|---|
| Language | Python 3.10+ | Standard |
| Detector | Ultralytics YOLOv8s / YOLOv11s | Fast, Colab-friendly, well-documented |
| Image processing | OpenCV | All enhancement + degradation |
| Numerics | NumPy 2.x, SciPy | Metrics, correlation |
| Data | pandas | Results CSV |
| Plots | matplotlib | All figures |
| Compute | Google Colab (T4 GPU) | Free tier sufficient |
| Version control | GitHub | Required for the release |

**No hardware. No lab. No boat. No sea.** Everything runs on Colab with free public datasets.

---

## 9. DATASETS

**Day-one job: verify every download works and read the licence.** Some need a request form. Finding that out in week three would hurt.

| Dataset | Content | Approx. size | Use |
|---|---|---|---|
| **TrashCan** | Marine debris, JAMSTEC ROV footage, boxes + masks | ~7.2k | Primary detection set |
| **Brackish** | Aalborg — fish, crab, shrimp, jellyfish, starfish. Already YOLO format | ~14.5k | Secondary detection set |
| **DUO** | Cleaned URPC relabelling — urchin, cucumber, scallop, starfish | ~7.8k | Third set if time allows |
| **UIEB** | 890 real underwater images with human reference pairs | 890 | PSNR/SSIM reference |
| **EUVP** | Paired/unpaired enhancement data | large | Training learned enhancers |

**Use at least two detection datasets.** A finding on one is weak; replicated across two, it's a paper. Recommended: TrashCan + Brackish (different water, objects, platforms).

---

## 10. CODE WALKTHROUGH

All code is written, tested, and passing. Verified on NumPy 2.x.

```
uwsafe/
├── src/
│   ├── enhancement.py   6 methods + ENHANCERS registry
│   ├── degradation.py   UW-Bench: 6 corruptions × 5 severities + combo
│   ├── metrics.py       UIQM, UCIQE, ECE, reliability, overconfidence gap
│   ├── gating.py        risk–coverage curve, AURC, threshold selection
│   └── pipeline.py      experiment grid, IoU matching, AP, correlation
└── README.md
```

**Verified test output:**

```
enhancement OK: ['raw','clahe','gray_world','red_comp','udcp','fusion']
degradation OK: ['attenuation','backscatter','turbidity',
                 'motion_blur','low_light','hotspot']
uiqm 3.1929   uciqe 12.8121
ECE 0.0444    overconf_gap -0.0101     AURC 0.2671
gate: threshold=0.837, coverage=0.136, risk=0.088, referral=0.864
match tp/fp/fn 1 1 1   AP 0.505
ALL TESTS PASSED
```

The calibration module was validated against a synthetically **perfectly calibrated** model — it correctly returned near-zero ECE and near-zero overconfidence gap, confirming the implementation is right.

### What is NOT included and you must add

- **Learned enhancer wrappers** — FUnIE-GAN, WaterNet, Ucolor need downloaded weights. Create `src/learned_wrappers.py` following the `ENHANCERS` registry pattern.
- **Detector training script** — a few lines of Ultralytics.
- **Plotting scripts** — matplotlib from the output CSV.

---

## 11. STEP-BY-STEP BUILD INSTRUCTIONS

### Step 1 — Setup (30 minutes)

```python
!pip install ultralytics opencv-python-headless pandas tqdm scipy -q
!git clone https://github.com/<you>/uwsafe.git
%cd uwsafe
```

### Step 2 — Get the datasets (half a day)

Download TrashCan and Brackish. Convert to YOLO format if needed. Verify structure:

```
data/trashcan/
  train/images/  train/labels/
  test/images/   test/labels/
```

### Step 3 — SMOKE TEST (30 minutes) — DO NOT SKIP

```python
from ultralytics import YOLO
from src.pipeline import run_experiment_grid

model = YOLO("yolov8s.pt")
df = run_experiment_grid(
    model,
    image_dir="data/trashcan/test/images",
    label_dir="data/trashcan/test/labels",
    out_csv="results_smoke.csv",
    enhancements=["raw", "clahe"],
    corruptions=[None, "turbidity"],
    severities=[1, 3],
    limit=50,
)
print(df)
```

**Check `n_gt` is not zero.** If it is, your label paths are wrong. Catch this in ten minutes, not three hours in.

### Step 4 — Train the detector (2–3 hours per dataset)

```python
model = YOLO("yolov8s.pt")
model.train(data="data/trashcan/data.yaml", epochs=50, imgsz=640,
            batch=16, seed=42)
```

**Record every hyperparameter and the seed** — the paper needs them for reproducibility.

### Step 5 — Full experiment grid (2–4 hours per dataset)

```python
df = run_experiment_grid(
    model,
    image_dir="data/trashcan/test/images",
    label_dir="data/trashcan/test/labels",
    out_csv="results_trashcan_protocolA.csv",
)
```

216 conditions. CSV checkpoints after every cell, so a Colab disconnect loses at most one condition.

### Step 6 — The headline analysis (10 minutes)

```python
from src.pipeline import correlation_analysis
import pandas as pd
df = pd.read_csv("results_trashcan_protocolA.csv")
print(correlation_analysis(df, corruption="none"))
```

**This is the central result of the paper.**

### Step 7 — Gating analysis

```python
from src.gating import threshold_for_target_risk
gate = threshold_for_target_risk(confidences, correctness, target_risk=0.10)
print(gate)
```

### Step 8 — Figures

Six figures from the CSV: corruption grid, UIQM-vs-ΔmAP scatter, degradation curves, reliability diagrams, risk–coverage curves, qualitative examples.

### Step 9 — Repeat on dataset 2

Same steps, TrashCan → Brackish. **Does the finding replicate?**

### Step 10 — Write the paper

Use the manuscript template. Fill every red `[FILL]` with real numbers.

---

# PART C — THE RESEARCH

## 12. EXPERIMENTS TO RUN

**Full grid** = 6 enhancers × (1 clean + 6 corruptions × 5 severities + combo × 5) = **216 conditions per dataset**.

Each is inference only. On a Colab T4, ~500 test images per condition ≈ 15–25 s plus enhancement cost. **2–4 hours per dataset.**

Training: Protocol A needs **one** run per dataset. Protocol B needs one per enhancement — expensive, so **run Protocol B on 3 enhancers only**.

**Run order:**
1. Smoke test (`limit=50`)
2. Full grid, Protocol A, dataset 1
3. Full grid, Protocol A, dataset 2
4. Reduced grid, Protocol B, dataset 1
5. Calibration + gating analysis on all outputs

---

## 13. RESULTS TO PRODUCE

**All cells blank on purpose. Fill with real numbers.**

**Table 1 — Utility gap (Protocol A, clean test set)**

| Method | UIQM ↑ | UCIQE ↑ | mAP@50 ↑ | ΔmAP | ECE ↓ | AURC ↓ |
|---|---|---|---|---|---|---|
| raw (control) | | | | 0.000 | | |
| clahe | | | | | | |
| gray_world | | | | | | |
| red_comp | | | | | | |
| udcp | | | | | | |
| fusion | | | | | | |
| FUnIE-GAN | | | | | | |

**Table 2 — Correlation**

| Metric pair | Pearson r | p | Spearman ρ | p | n |
|---|---|---|---|---|---|
| UIQM vs mAP@50 | | | | | |
| UCIQE vs mAP@50 | | | | | |

**Table 3 — Protocol A vs B**
**Table 4 — Degradation curves** (mAP by corruption × severity)

**Table 5 — Calibration drift**

| Severity | mAP@50 | Mean conf | Accuracy | Overconf gap | ECE |
|---|---|---|---|---|---|
| 0 (clean) | | | | | |
| 1 → 5 | | | | | |

**Table 6 — Gating operating points**

| Severity | τ @ 10% risk | Coverage | Referral rate | Feasible? |
|---|---|---|---|---|

**Figures:** (1) corruption grid, (2) UIQM vs ΔmAP scatter, (3) degradation curves, (4) reliability diagrams severity 0 vs 5, (5) risk–coverage curves, (6) qualitative examples.

**Figure 2 is the money figure.** If the points scatter with no trend, that image alone makes the argument.

### What counts as success

Any of these is publishable:

- **Weak/negative correlation** → the field's metric is misaligned. Strongest result.
- **Strong positive correlation** → assumption holds, now verified. Still novel.
- **Method-dependent** → some help, some hurt, and beauty score doesn't predict which. Very useful.
- **Calibration degrades** → safety finding.

**You cannot fail by getting the "wrong" answer. You can only fail by not running the experiments.**

---

## 14. THE PAPER

**Requirements:** single column, **10–20 pages**, single-blind (names visible — do NOT anonymise). Target **14–16 pages**.

| Section | Pages |
|---|---|
| Title, abstract, keywords | 0.5 |
| 1. Introduction | 1.5 |
| 2. Related work | 2.0 |
| 3. UW-Bench | 2.0 |
| 4. Method | 2.0 |
| 5. Experimental setup | 1.0 |
| 6. Results | 4.0 |
| 7. Discussion | 1.5 |
| 8–9. Conclusion + future work | 1.0 |
| References (40–60) | 1.5 |

**Writing order — do NOT write front to back:**

1. Methods + Experimental setup (you know these before results)
2. UW-Bench section (code already written)
3. Results (as numbers arrive)
4. Discussion
5. Introduction (write once you know what you found)
6. Related work
7. Conclusion
8. **Abstract absolutely last**

---

# PART D — EXECUTING IT

## 15. DAY-BY-DAY TIMELINE — 25 DAYS (21 Aug → 15 Sep)

| Days | Work | Deliverable |
|---|---|---|
| 1–3 | Literature review (~15 papers). Verify dataset access. Email conference. | Related-work notes |
| 3–4 | **Pitch to guide.** Secure co-authorship in writing. | Approval |
| 5–7 | Colab setup, datasets loaded, smoke test passes | Working pipeline |
| 8–10 | Train detectors (Protocol A, both datasets) | Trained weights |
| 11–15 | Full experiment grid | results.csv |
| 16–17 | Analysis, all figures, all tables | Figures + tables |
| 18–22 | Write the paper | Full draft |
| 23–24 | Guide review, revisions, template formatting | Revised draft |
| 25 | Submit via Microsoft CMT | Submitted |

**Contingency — decide by day 15.** If behind, cut in this order:
1. Drop Protocol B
2. Drop dataset 2
3. Drop the calibration claim

Claims 1 and 2 on one dataset is still a complete paper. **Never cut the literature review.**

---

## 16. TEAM ROLES

| Person | Owns |
|---|---|
| **A** | Literature review (~15 papers), related-work section, dataset acquisition + licence checks |
| **B** | Pipeline setup, detector training, running the grid, checkpointing |
| **C** | Metrics/analysis, all figures and tables, results drafting |
| **All** | Experiment design decisions, final proofread, presentation rehearsal |

**Assign on day one. Hold a 10-minute daily check-in.**

**Agree author order in writing before you start.** Convention: most work first, guide last as corresponding author. Put it in the group chat so there's a record. **This is the single most common way student papers fall apart.**

---

## 17. COMPLETE ACTION CHECKLIST

### This week
- [ ] Email icieurs.conf@nitte.edu.in — confirm deadline, request Wiley-Scrivener template
- [ ] Verify TrashCan download works + read licence
- [ ] Verify Brackish download works + read licence
- [ ] Start literature review — target 15 papers
- [ ] Agree author order in writing
- [ ] Book meeting with Vinay sir
- [ ] Confirm his full name, designation, department, email

### Before coding
- [ ] Guide has agreed in writing to co-author
- [ ] Roles assigned
- [ ] GitHub repo created (private for now)
- [ ] Colab notebook set up, GPU confirmed

### During experiments
- [ ] Smoke test passes with non-zero `n_gt`
- [ ] All hyperparameters and seeds recorded
- [ ] Results CSV backed up to Drive after every run
- [ ] Figures generated and legible at print size

### Before submission
- [ ] Every `[FILL]` replaced with a real measured number
- [ ] **No fabricated results anywhere**
- [ ] Every citation actually read
- [ ] Page count between 10 and 20
- [ ] Single column
- [ ] **Author names INCLUDED** (single-blind)
- [ ] All names spelled correctly, verified by each person
- [ ] Official Wiley-Scrivener template applied
- [ ] Limitations section honest and specific
- [ ] GitHub repo public, MIT licence, README complete
- [ ] Guide has reviewed and approved
- [ ] Grammar check done
- [ ] Submitted via CMT with a day to spare

---

## 18. CONFERENCE LOGISTICS

| Item | Detail |
|---|---|
| Submission portal | Microsoft CMT — `https://cmt3.research.microsoft.com/ICIEURS2026` |
| Manuscript | Single column, 10–20 pages |
| Review | Single-blind (names visible) |
| Deadline | 15 Sep 2026 *(CFP page contradicts with 25 Jul — confirm)* |
| Acceptance notification | 30 Sep 2026 |
| Registration deadline | 30 Oct 2026 |
| Camera-ready | 5 Nov 2026 |
| Conference | 19–20 Nov 2026, Nitte, Udupi District |
| Student registration | INR 2,000 |
| Presentation | At least one author **in person** |
| Contact | icieurs.conf@nitte.edu.in |

**Travel:** Hassan → Nitte is roughly 150 km through the ghats — 4–5 hours by road. Decide early who travels and budget for it.

### Three things to verify by email before spending money

1. **The real deadline** — the site contradicts itself
2. **Presentation mode** — homepage says "hybrid", dates page says in-person mandatory
3. **Bank details** — the brochure PDF and website list **different account numbers**. Confirm before any transfer.

### On the Scopus claim — be accurate with your guide

The brochure says papers will be *"submitted for possible publication"* under Wiley-Scrivener, *"indexed by Scopus and offered to Web-of-Science."* Read literally: submitted for *possible*, and *offered to* WoS. Indexing is **not guaranteed**, proceedings review typically takes 6–12 months, and this is the conference's **first edition** — no past proceedings to verify.

Pitch it as **a peer-reviewed international conference presentation with a credible shot at indexing** — not a guaranteed Scopus paper. The host department has run five editions of VSPICE with Springer, so the institution is credible. **Being accurate makes you more credible with your guide, not less.**

---

## 19. FUTURE WORK

For the paper's final section, and for your next project:

1. **Physical validation** — deploy on a BlueROV2 or low-cost AUV in a tank; confirm simulated degradation matches real water.
2. **Learned uncertainty** — replace threshold gating with deep ensembles, MC dropout, or evidential deep learning.
3. **Conformal prediction** — distribution-free coverage guarantees instead of heuristic thresholds.
4. **Task-aware enhancement** — train enhancement with detection loss in the objective rather than perceptual loss. **The natural follow-up if you find a utility gap.**
5. **Temporal consistency** — exploit video; a detector uncertain on one frame may be confident across a sequence.
6. **Sonar–optical fusion** — sonar works where optics fail entirely.
7. **Other domains** — same framework applies to aquaculture net-pen inspection, hull biofouling, pipeline cracks.
8. **Energy-aware gating** — enhancement costs compute, compute costs battery. Formalise accuracy-per-joule. Bridges to ICIEURS Track 03.

---

## 20. HOW TO DEFEND IT — EXPECTED QUESTIONS

**"This already exists — robots and cleaning software are already there."**
> Correct, and that's why the question matters. All the parts exist. The *measurement connecting them* doesn't. Anyone building an underwater robot today has to guess whether enhancement helps. We make the table they can look up.

**"What's novel? You didn't build a new model."**
> The contribution is the question and the evidence, not an architecture. Establishing that a widely-held assumption is wrong is a legitimate and respected form of research. We also release a reusable benchmark, which architectures rarely are.

**"Why not just build a better enhancement model?"**
> Because we can't beat state-of-the-art on Colab in 25 days, and reviewers would correctly attack weak baselines. More importantly — until someone establishes what enhancement should be optimised *for*, building another one optimised for the same possibly-wrong metric doesn't help.

**"How do you know your simulated degradation is realistic?"**
> We derive it from the standard underwater image formation model with attenuation coefficients from Jerlov water types, not from generic noise. We also state plainly in the limitations that synthetic degradation approximates but does not reproduce real water, and we propose physical validation as future work.

**"What if you find enhancement does help?"**
> Then we've verified a widely-held assumption that nobody had actually tested, which is still novel and still useful. Every outcome is publishable. That's a deliberate design choice.

**"Is this really Track 04?"**
> Yes. Track 04 explicitly lists explainable AI, edge AI and perception, and ethical and trustworthy autonomous systems. Our selective-autonomy framework and calibration analysis land directly on the last one.

**"Can three final-year students do this in 25 days?"**
> The code is written and tested. Datasets are public. It runs on Colab. The work is running experiments and writing — both of which we've scoped day by day, with a documented contingency plan.

---

## FINAL NOTE

The documents in this package look like a finished project. **They aren't one until the experiments are run.**

Every results table is empty by design. No AI can fill them. Fabricated numbers in Scopus-indexed proceedings are permanent and traceable, and would end things for you and your guide both.

You have 25 days and a team. That's enough. **Run the smoke test first.**
