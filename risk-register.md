# EcoTech IAM Risk Register

This register covers two deliberately created scenarios in a fictional lab. Scores are practice judgments, not measured business losses.

Scoring: Likelihood and impact each range from 1 (low) to 3 (high). Risk score = likelihood × impact.

| ID | Risk | Likelihood | Impact | Score | Action and verification | Status |
| --- | --- | ---: | ---: | ---: | --- | --- |
| R-01 | A former employee's enabled account could allow unauthorized sign-in | 2 | 3 | 6 | Disabled Morgan's account; PowerShell showed `Enabled: False` | Remediated in lab |
| R-02 | A Sales employee could read Finance records through incorrect group membership | 2 | 3 | 6 | Removed Jordan from the Finance group; Effective Access showed no folder access for Jordan while Casey retained read access | Remediated in lab |

See [Finding 01](finding-01.md) and [Finding 02](finding-02.md) for the tests and evidence.