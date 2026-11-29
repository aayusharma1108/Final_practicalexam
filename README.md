# Final_practicalexam
Markov chain

# Practical K2: Telecom Subscriber Switching (Markov Chains)

**Student:** Aayu Sharma
**Registration ID:** GF202456874
**Course:** Statistics for Data Science, B.Tech, Shoolini University

## Problem Statement
A telecom analyst models monthly switching between three mobile operators (X, Y, Z) to forecast market share. Current shares are X 40%, Y 33%, Z 27%. The monthly transition matrix is:

| From / To | X    | Y    | Z    |
|-----------|------|------|------|
| X         | 0.90 | 0.07 | 0.03 |
| Y         | 0.06 | 0.90 | 0.04 |
| Z         | 0.10 | 0.08 | 0.82 |

Tasks:
1. Forecast market shares for the next 24 months and plot three lines.
2. Compute the steady state by solving πP = π with Σπ = 1.
3. Find the first month when every share is within 1 percentage point of the steady state.
4. Simulate 10,000 customers for 24 months (`np.random.default_rng(18)`) and compare with the matrix forecast.

Follow-up questions:
1. What are the long-run shares, and which operator gains or loses the most from today?
2. Z's loyalty plan raises retention from 0.82 to 0.90 (the extra 0.08 taken equally from moves to X and Y). Recompute the steady state and find Z's gain in percentage points.

## Files
- `K2_Markov_Chain.ipynb`: notebook with code, outputs and answers
- `K2_Outputs.pdf`: PDF export of the notebook outputs

## Method
- **Forecast:** shares after t months = s0 · Pᵗ (matrix power).
- **Steady state:** solve (Pᵀ − I)π = 0 together with Σπ = 1.
- **Convergence:** first month where the largest gap from the steady state is at most 1 percentage point.
- **Simulation:** each customer's next operator is drawn at random from the row of P for their current operator, repeated for 24 months (seed 18).

## Results
| Item | Result |
|------|--------|
| Steady state | X 41.57%, Y 42.13%, Z 16.29% |
| Convergence (within 1 pp) | Month 12 |
| Simulated vs forecast, month 24 (Z) | 15.72% vs 16.31% |
| Z's gain with loyalty plan | +9.60 percentage points (Z 25.89%) |

## Answers to Follow-up Questions
**1.** (paste your Answer 1 here)

**2.** (paste your Answer 2 here)

## How to Run
Open the notebook in Google Colab or Jupyter and choose Run all. Requires Python 3 with numpy, pandas and matplotlib.

## AI Use Disclosure
An AI tool (Claude) was used to guide the approach and code. I ran the notebook myself, checked the results against the question paper, and understand the method. The prompts I used are listed in the submission.
