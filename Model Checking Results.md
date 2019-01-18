# Model Checking Results

## 1 Clients `{c1}` + 1 Char `{a}`
| Protocol | Fairness | Property | Date | # Workers | Checking Time | Diameter | # States | # Distinct States | Symmetry for Char | Symmetry for Client |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

## 1 Clients `{c1}` + 2 Chars `{a, b}`
| Protocol | Fairness | Property | Date | # Workers | Checking Time | Diameter | # States | # Distinct States | Symmetry for Char | Symmetry for Client |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| XJupiterImplCJupiter | NO | XCRefinement | 2018-12-12 | 10 | 00:00:48 | 9 | 86 | 57 | YES | NO |
| XJupiterImplCJupiter | NO | XCRefinement | 2018-12-12 | 10 | 00:00:48 | 9 | 169 | 113 | NO | NO |

## 1 Clients `{c1}` + 3 Chars `{a, b, c}`
| Protocol | Fairness | Property | Date | # Workers | Checking Time | Diameter | # States | # Distinct States | Symmetry for Char | Symmetry for Client |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

## 1 Clients `{c1}` + 4 Chars `{a, b, c, d}`
| Protocol | Fairness | Property | Date | # Workers | Checking Time | Diameter | # States | # Distinct States | Symmetry for Char | Symmetry for Client |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

## 2 Clients `{c1, c2}` + 1 Char `{b}`
| Protocol | Fairness | Property | Date | # Workers | Checking Time | Diameter | # States | # Distinct States | Symmetry for Char | Symmetry for Client |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| XJupiterImplCJupiter | NO | XCRefinement | 2018-12-12 | 10 | 00:00:50 | 9 | 71 | 53 | NO | NO |

## 2 Clients `{c1, c2}` + 2 Chars `{a, b}`

| Protocol | Fairness | Property | Date | # Workers | Checking Time | Diameter | # States | # Distinct States | Symmetry for Char | Symmetry for Client |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AbsJupiter	| NO | TypeOK | 2018-12-08 | 10 | 00:00:41 | 19 | 50215  | 28307 | YES | NO |
| AbsJupiterH	| NO | WLSpec | 2018-12-15 | 10 | 00:00:40 | 19 | 50215  | 28307 | YES | NO |
| CJupiter | NO | Compactness | 2018-12-04 | 10 | 47s | 10 | 100425 | 56613 | NO  | NO |
| CJupiter | NO | Compactness | 2018-12-04 | 10 | 45s | 19 | 50215  | 28307 | YES | NO |
| CJupiterH | NO | WLSpec     | | 10 | | 19 | 50215  | 28307 | YES | NO |
| CJupiterImplAbsJupiter | NO | AbsJ!Spec (NO) | 2018-12-14 | 10 | 00:00:41 | 19 | 50215  | 28307 | YES | NO |
| XJupiter | YES | CSSync     | 2018-12-04 | 10 | 43s | 19 | 100425 | 56613 | NO  | NO |
| XJupiter | NO  | CSSync     | 2018-12-04 | 10 | 42s | 19 | 50215  | 28307 | YES | NO |
| XJupiterH | NO  | WLSpec    | | 10 | | 19 | 50215  | 28307 | YES | NO |
| XJupiterExtended | NO  | CSSync     | 2018-12-15 | 6 | 00:00:16 | 19 | 50215  | 28307 | YES | NO |
| XJupiterImplCJupiter | YES  | CJ!Spec (NO) | 2018-12-04 | 10 | 42s | 19 | 50215  | 28307 | YES | NO |
| XJupiterImplCJupiter | YES  | CJ!Spec (NO) | 2018-12-04 | 10 | 45s | 19 | 100425 | 56613 | NO | NO |
| AJupiter  | NO | QC	      | 2018-12-04 | 10 | 42s | 19 | 52845  | 24213 | NO | NO |
| AJupiter  | NO | QC	      | 2018-12-04 | 10 | 41s | 19 | 26877  | 12409 | YES | NO |
| AJupiterH | YES | WLSpec    | 2018-12-04 | 10 | 40s | 19 | 29621  | 14079 | YES | NO |
| AJupiterH | NO  | WLSpec    | 2018-12-04 | 10 | 42s | 19 | 29621  | 14079 | YES | NO |
| AJupiterH | NO  | WLSpec    | 2018-12-04 | 10 | 42s | 19 | 59163  | 28079 | NO  | NO |
| AJupiterExtended | NO  | | | 10 | | 19 | | | YES | NO |
| AJupiterImplXJupiter | NO  | | | 10 | | 19 | | | YES | NO |

## 2 Clients `{c1, c2}` + 3 Chars `{a, b, c}`

| Protocol | Fairness | Property | Date | # Workers | Checking Time | Diameter | # States | # Distinct States | Symmetry for Char | Symmetry for Client |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AbsJupiter | NO | TypeOK | 2018-12-08 | 10 | 02:14:37 | 28 | 150627005 | 75726121 | YES | NO | (Note: Error in CSSync; - [ ] Rerun TypeOK)
| AbsJupiter | NO | CSSync | 2018-12-11 | 10 | 02:13:44 | 28 | 150627005 | 75726121 | YES | NO | 
| AbsJupiterH | NO | WLSpec | 2018-12-15 | 10 | 02:25:46 | 28 | 150627005 | 75726121 | YES | NO | 
| CJupiterImplAbsJupiter | NO | AbsJ!Spec (NO) | 2018-12-15 | 10 | | 28 | 150627005 | 75726121 | YES | NO |
| XJupiterImplCJupiter | NO | XCRefinement | 2018-12-10 | 10 | 07:56:15 | 28 | 150627005 | 75726121 | YES | NO |

## 2 Clients `{c1, c2}` + 4 Chars `{a, b, c, d}`
| Protocol | Fairness | Property | Date | # Workers | Checking Time | Diameter | # States | # Distinct States | Symmetry for Char | Symmetry for Client |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

## 3 Clients `{c1, c2, c3}` + 2 Chars `{a, b}`
| Protocol | Fairness | Property | Date | # Workers | Checking Time | Diameter | # States | # Distinct States | Symmetry for Char | Symmetry for Client |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CJupiterImplAbsJupiter | NO | AbsJ!Spec   | 2018-12-25 | 10 | 05:49:07 | 33 | 206726218 | 74737027 | YES | NO |
| XJupiterImplCJupiter | NO | CJ!Spec | 2018-12-26 | 10 | 08:25:21 | 33 | 206726218 | 74737027 | YES | NO |

## 3 Clients `{c1, c2, c3}` + 3 Chars `{a, b, c}` [Bounded; State Constraints]
| Protocol | Fairness | Property | Date | # Workers | Checking Time | Diameter | # States | # Distinct States | Symmetry for Char | Symmetry for Client |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

## 4 Clients `{c1, c2, c3, c4}` + 2 Chars `{a, b}`
| Protocol | Fairness | Property | Date | # Workers | Checking Time | Diameter | # States | # Distinct States | Symmetry for Char | Symmetry for Client |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

## 4 Clients `{c1, c2, c3, c4}` + 3 Chars `{a, b, c}`
| Protocol | Fairness | Property | Date | # Workers | Checking Time | Diameter | # States | # Distinct States | Symmetry for Char | Symmetry for Client |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
