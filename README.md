# B2B SaaS activation funnel

Why did new-account activation fall in November 2026?

> **The data is synthetic, created for practice.** It does not describe a real company. It covers 50,000 accounts and 158,355 funnel events.

## Result

Activation (first project completed within 14 days of signup) fell from **32.1%** in September and October to **25.0%** in November: **-7.1 points, -22% relative**.

- **About half is customer mix**, driven mainly by paid social rising from about 15% to 38.5% of signups.
- **About half is behavior**, mainly SMB workspace-to-invite conversion falling from about 54% to 41%.

**Recommendation:** A/B test a fix to the SMB invite step and review paid social targeting.

See [FINDINGS.md](FINDINGS.md) for the evidence, measurement plan and limits.

## Dashboard

**[View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/preetha.venkatanarayanan/viz/B2BSaaSPlatformDashboard/Dashboard1)**

**Summary**

![Summary dashboard](work/Dashboard1.png)

**Explore the funnel**

![Funnel explorer with filters](work/Dashboard2.png)

## Approach

1. Checked data quality, including an activation flag that was wrong for 119 accounts.
2. Measured activation and funnel conversion by signup month.
3. Compared segments, channels, industries and plans.
4. Split the change into mix and behavior effects, using both calculation orders.
5. Looked at monthly and weekly signup cohorts.

**Tools:** Python (pandas, matplotlib), Jupyter, Tableau.

## Files

| Path | Contents |
|---|---|
| `work/analysis.ipynb` | Full analysis |
| `work/*.csv` | Summary tables exported for the dashboard |
| `work/Dashboard1.png`, `work/Dashboard2.png` | Dashboard screenshots |
| `data/accounts.csv` | One row per account, corrected activation flags |
| `data/accounts_original.csv` | Original file, kept to show the flag error |
| `data/funnel_events.csv` | One row per funnel step reached |

## Run it

```
pip install -r requirements.txt
jupyter notebook work/analysis.ipynb
```

Choose **Run All**. The notebook reads from `data/` and writes the dashboard tables to `work/`.
