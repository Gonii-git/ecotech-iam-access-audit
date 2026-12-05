# Finding 01: Former employee account remained enabled

## Scenario
Morgan Reed is a fictional former EcoTech employee in this lab.

## What I found
Morgan's Active Directory account was enabled during the access review. A former employee with an enabled account creates a risk of unauthorized access.

## Action taken
I disabled Morgan's account in Active Directory.

## Verification
I ran Get-ADUser and confirmed Enabled: False.

## Evidence
- evidence/01-morgan-enabled.png
- evidence/02-morgan-disabled.png