# Findings: November 2026 activation drop

*Synthetic data created for practice. Draft for review.*

## Metric definition

**Activation rate:** the share of accounts, grouped by signup month, that complete a first project within 14 days of signup. November signups are compared with September and October combined.

## Headline finding

Activation fell from **32.1%** to **25.0%**: **down 7.1 percentage points, or 22% in relative terms**. About half comes from a shift in customer mix and half from a change in behavior, mainly fewer SMB accounts inviting a teammate.

## Evidence

**Size**
- Signups were flat (16,897 in October, 17,072 in November), while activated accounts fell from 5,367 to 4,269.

**Funnel**
- Teammate invite loses the most accounts and fell the most: from about 58% to 51% of created workspaces.
- Email verification fell from about 86% to 81% of signups. Within each acquisition channel it was roughly flat, so this comes from channel mix.

**Segments and channels**
- SMB workspace-to-invite conversion fell from about 54% to 41%, and fell in every channel. Mid-market and Enterprise held steady at this step.
- Paid social grew from about 15% of signups to 38.5% and has the lowest activation rate. Organic, referral and partner shares all fell.
- Every industry and plan declined, with little change in either mix.

**Mix versus behavior** (3 segments x 5 channels)

| Method | Mix | Behavior |
|---|---|---|
| Mix at Sep-Oct rates, behavior at November shares | -3.6 pts | -3.5 pts |
| Mix at November rates, behavior at Sep-Oct shares | -3.3 pts | -3.8 pts |

Nearly all of the behavior effect is in SMB.

**Cohorts**
- November signups were behind by day 7 (10.7% activated, against about 13.5%).
- Weekly cohorts show a step down from the week of November 2. SMB invites started slipping in the weeks of October 19 and 26.

## Likely explanation (hypotheses)

1. A paid social campaign or targeting change brought in lower-intent signups.
2. Something affecting SMB teammate invites changed between late October and early November.

## Recommendation

1. **Product:** review SMB invite-flow changes from late October to early November, then A/B test a fix, such as making the invite skippable if the product allows it.
2. **Marketing:** review paid social targeting.

## How to measure success

- Randomly split new SMB signups between the current and new invite flow.
- **Primary metric:** 14-day activation.
- **Supporting target:** SMB workspace-to-invite conversion back toward its September-October level of about 54%.
- **Guardrails:** invite-to-first-project conversion does not fall; watch later teammate adoption and retention.
- About 3,000 accounts per group would detect a rise from 20% to 23% (80% power, 5% two-sided significance). That is roughly one month of SMB signups, plus 14 days for the last accounts to mature.
- Track paid social activation separately.

## Caveats and next checks

- The data shows where and when activation fell, not why.
- There are only two months before the change and one after.
- The mix/behavior split depends on the calculation method. The mix effect covers the whole segment and channel mix, not paid social alone.
- There is no cost data, so paid social's efficiency cannot be judged, only its activation rate. Next: get spend by channel.
- No product release or campaign history was available. Next: get both for late October and early November.
- 119 accounts in the original file were flagged as activated after completing on day 15 or 16. A corrected file was used.
