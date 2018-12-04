# Model Checking Results

## 1 Clients `{c1}` + 1 Char `{a}`

## 1 Clients `{c1}` + 2 Chars `{a, b}`

## 1 Clients `{c1}` + 3 Chars `{a, b, c}`

## 2 Clients `{c1, c2}` + 1 Char `{b}`

## 2 Clients `{c1, c2}` + 2 Chars `{a, b}`

| Protocol | Fairness | Property | Date | # Workers | Checking Time | Diameter | # States | # Distinct States | Symmetry for Char | Symmetry for Client |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AJupiter  | NO | QC	      | 2018-12-04 | 10 | 42s | 19 | 52845  | 24213 | NO | NO |
| AJupiter  | NO | QC	      | 2018-12-04 | 10 | 41s | 19 | 26877  | 12409 | YES | NO |
| AJupiterH | YES | WLSpec    | 2018-12-04 | 10 | 40s | 19 | 29621  | 14079 | YES | NO |
| AJupiterH | NO  | WLSpec    | 2018-12-04 | 10 | 42s | 19 | 29621  | 14079 | YES | NO |
| AJupiterH | NO  | WLSpec    | 2018-12-04 | 10 | 42s | 19 | 59163  | 28079 | NO  | NO |
| CJupiter | NO | Compactness | 2018-12-04 | 10 | 47s | 10 | 100425 | 56613 | NO  | NO |
| CJupiter | NO | Compactness | 2018-12-04 | 10 | 45s | 19 | 50215  | 28307 | YES | NO |

## 2 Clients `{c1, c2}` + 3 Chars `{a, b, c}`

| Protocol | Fairness | Property | Date | # Workers | Checking Time | Diameter | # States | # Distinct States | Symmetry for Client | Symmetry for Char |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CJupiter | | 10 | | | | | | | NO | YES |
