# Sampling and Uncertainty by Simulation

Workora Data Science Internship — **Task 1 of 7**  
Built with **Python, NumPy, Pandas, and Matplotlib** by **Ritesh Kumar Singh** (B.Tech CSE - Data Science, Technocrats Institute of Technology, Bhopal).

## Overview
This notebook builds practical intuition for randomness, sampling variation, and statistical uncertainty using reproducible simulations (`numpy.random.default_rng` with fixed seeds) before applying statistics to real-world decisions.

## What's Inside
1. **Fair Die Simulation (10,000 rolls)**  
   Compares observed frequencies of each face against the expected `1/6` probability and visualizes the gap.
   - Largest gap from `1/6`: **0.0050**

2. **Central Limit Theorem (Exponential Distribution, mean = 10 min)**  
   Draws 1,000 random samples each for sizes `n = 5`, `n = 30`, and `n = 100`, plotting sample means on a shared x-axis to show how the distribution shifts from right-skewed to bell-shaped and narrows as $1/\sqrt{n}$.

   | Sample Size (`n`) | Centre (Mean) | Spread (SD) | Theoretical ($10/\sqrt{n}$) | Middle 95% Range |
   | :---: | :---: | :---: | :---: | :---: |
   | 5 | 9.87 min | 4.29 min | 4.47 min | 3.2 – 20.0 min |
   | 30 | 10.00 min | 1.87 min | 1.83 min | 6.9 – 14.1 min |
   | 100 | 10.00 min | 1.02 min | 1.00 min | 8.1 – 12.1 min |

3. **Bootstrap Confidence Interval (5,000 Resamples)**  
   Takes one sample of 40 waiting times (mean **9.63 min**, range **0.3 – 64.0 min**), resamples with replacement 5,000 times, and computes the 95% percentile interval.
   - **95% Bootstrap Interval:** **6.60 to 13.46 minutes**

4. **Plain-Language Interpretation**  
   Five concise sentences explaining what the interval actually tells us—and avoiding common statistical misinterpretations (like claiming a 95% probability for the fixed true mean or confusing the mean's interval with individual observations).

## Files
- `Task_1_Sampling_and_Uncertainty_Ritesh.ipynb` — Complete notebook with code, charts, explanations, and verification checks.

## How to Run
1. Open `Task_1_Sampling_and_Uncertainty_Ritesh.ipynb` in **Google Colab** or **Jupyter Notebook**.
2. Click **Runtime → Run all** (no external dataset required; all data is generated via NumPy).
3. Confirm the final **Check your work** cell prints `OK` for `Die`, `Means`, and `Bootstrap`.
