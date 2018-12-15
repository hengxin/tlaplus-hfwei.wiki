# XJupiterImplCJupiter.tla

## Description
We check that XJupiter actually implements CJupiter.
For convenience, we use XJupiterExtended 
which has incorporated the `Cop` type with the `sctx` field used in CJupiter.

The key is to define a refinement mapping between (from?) XJupiterExtended and (to?) CJupiter.

## Issues
To find such a refinement mapping, we have two major issues to solve.

### `cincoming` Channels Contain Different Messages in Two Protocols

### Clients in XJupiter Does not Maintain All OT Information

## Performance

## FIXME
- [ ] TypeOK
