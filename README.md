# Final_practicalexam
Markov chain

# Statistics for Data Science: Final Practical

**Student:** Aayu Sharma
**Registration ID:** GF202456874
**Programme:** B.Tech, Shoolini University
**Course:** Statistical foundation of Data Science (Practical Examination)

## Overview
This repository contains my submission for the Statistics for Data Science practical examination. The question assigned to me is **K2 (Markov Chains)**. The work is done in Python 3 using numpy, pandas and matplotlib.

## Repository Structure
```
├── README.md
├── K2_Markov_Chain.ipynb     # code, outputs and written answers
└── K2_Outputs.pdf            # PDF export of the executed notebook
```

## Question K2: Telecom Subscriber Switching

### Problem
Three mobile operators (X, Y, Z) with current shares of 40%, 33% and 27%. Monthly switching is described by this transition matrix:

| From / To | X    | Y    | Z    |
|-----------|------|------|------|
| X         | 0.90 | 0.07 | 0.03 |
| Y         | 0.06 | 0.90 | 0.04 |
| Z         | 0.10 | 0.08 | 0.82 |

### Tasks
1. Forecast shares for 24 months and plot three lines.
2. Compute the steady state by solving πP = π with Σπ = 1.
3. Find the first month when every share is within 1 percentage point of steady state.
4. Simulate 10,000 customers for 24 months (`np.random.default_rng(18)`) and compare with the forecast.

### Follow-up Questions
1. What are the long-run shares, and who gains or loses the most from today?
2. If Z's retention rises from 0.82 to 0.90 (the extra 0.08 taken equally from moves to X and Y), what is Z's long-run gain in percentage points?

### Method
- **Forecast:** shares after t months = s0 · Pᵗ.
- **Steady state:** solve (Pᵀ − I)π = 0 together with Σπ = 1.
- **Convergence:** first month where the largest gap from steady state is at most 1 percentage point.
- **Simulation:** each customer's next operator is drawn from the row of P for their current operator, for 24 months, seed 18.

### Key Results
| Item | Result |
|------|--------|
| Steady state | X 41.57%, Y 42.13%, Z 16.29% |
| Biggest gainer / loser | Y (+9.13 pp) / Z (−10.71 pp) |
| Within 1 pp of steady state | Month 12 |
| Month-24 Z share, simulation vs forecast | 15.72% vs 16.31% |
| Steady state with Z loyalty plan | X 37.50%, Y 36.61%, Z 25.89% |
| Z's long-run gain | +9.60 percentage points |

### Answers to Follow-up Questions
**1.** (paste Answer 1 here)

**2.** (paste Answer 2 here)

## How to Run
1. Open `K2_Markov_Chain.ipynb` in Google Colab or Jupyter.
2. Choose **Runtime > Run all** (Colab) or **Kernel > Restart & Run All** (Jupyter).
3. Requirements: Python 3, numpy, pandas, matplotlib.

## AI Use Disclosure
I used an AI tool (Claude) to guide the approach, code and wording. I ran the notebook myself, checked the results against the question paper, and understand the method. The prompts I used are included in my Digi Campus submission.
