<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
# awesome-pvs
PVS specifications, proof workflows, type-correctness conditions and libraries.

## Start with one theory

- [PVS source and installation guidance](https://github.com/SRI-CSL/PVS) — Choose a release and record the version that typechecks your theory.
- [NASA PVS Library](https://github.com/nasa/pvslib) — Find a theory with its supporting lemmas and check the library's required PVS version before replaying its proofs.
- [PVS project](https://pvs.csl.sri.com/) — Find the specification-language and prover documentation when interpreting a generated type-correctness condition.

For a first exercise, declare a function with a nonzero-real argument. Call it with a variable declared as an unrestricted real and inspect the type-correctness condition that this variable is nonzero. Then give the caller's variable the nonzero subtype and compare the obligations. Record the theory, library revision and proof command if you run it.

Sources reviewed 8 December 2026. The exercise awaits execution evidence. A curator is welcome. Suggest additions through this repository's issues or pull requests with the source, audience and version constraints. Original annotations use CC BY-SA 4.0. Linked projects retain their own licences.
