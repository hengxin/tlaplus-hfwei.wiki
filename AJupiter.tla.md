# TLA+ AJupiter (`AJupiter.tla`)

The model for the Jupiter protocol presented by Attiya et al., 2018.

## Model of AJupiter

## Specifications of AJupiter

## Model Checking AJupiter

### For Weak/Strong List Specification
#### Requirements of Model

- All inserted elements are distinct.
  - Using a single global source for issued operations.
  - Generate op sequence for each client
- Ins and Del should be legal. 
  - Excluded at Do(c) step.
  - Changed to legal operations at Do(c) step. [Now I use this method.]
    - Problem: the same priority value for one client
- Check wlspec at the terminated state.

### ToCheck
- \A a, b \in S
  - \A a \in S: \A b \in S \ {a}:

### Problems
- AJupiter.dot vs. AJupiter_linveness.dot (syntax error in it)
- How many times: "Termination" is satisfied?

### TODO
- [x] Priority in model automatically generated 
- [ ] Uniqueness of Insertions (using cid + seq)
- [ ] Uniqueness of Messages (mid: uid + seq)
  - Set of messages vs. Bag of messages
- [x] History variable for AJupiter
  - [x] AJupiterH.tla
- [ ] AJupiter with fixed inputs for each replia
  - AJupiterFixedInput
  - simulation mode
  - simulation-guided testing (generating all possible interleavings due to communication)
- [ ] Refactor
  - [ ] common "xForm" for Rev(c) and SRev