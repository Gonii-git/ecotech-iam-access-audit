# Finding 02: Sales employee had Finance folder access

## Scenario
Jordan Lee is a fictional Sales employee. Casey Park is a fictional Finance employee. FinanceRecords is a test folder in the EcoTech lab.

## What I found
Jordan was a member of Finance-Records-Access. That group had Read & execute permission on the FinanceRecords folder. Windows Effective Access showed Jordan could read the folder.

## Action taken
I removed Jordan from Finance-Records-Access and kept Casey as a member.

## Verification
After the change, Windows Effective Access showed no folder access for Jordan and continued read access for Casey. These are calculated permission results; I did not test an interactive sign-in.

## Evidence
- evidence/03-finance-group-before.png
- evidence/04-jordan-selected.png
- evidence/05-jordan-read-before.png
- evidence/06-jordan-access-after.png
- evidence/07-casey-read-after.png