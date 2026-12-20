# ISAKit

Now that formal verification of machine code is becoming more widespread thanks to AI agents, we should be using a standardized set of ISA semantics for our proofs that are derived from official vendor sources via optimized tools, and the goal of ISAKit is to deliver such tools.

The main component of the ISAKit project is an MLIR-based compiler for ISA specification languages that can convert semantics into Lean and SMT-LIB for use in interactive and automated proofs, or C for simulation and testing.

This GitHub organization holds all the repositories relevant to the project.

* [isakit/isakit](https://github.com/isakit/isakit): the ISAKit compiler (unreleased).
* [isakit/isakit-test-suite](https://github.com/isakit/isakit-test-suite): the test and benchmarking suite for generated ISA simulators.
* [isakit/aws-lc-proofs](https://github.com/isakit/aws-lc-proofs): demo proofs of routines in the AWS-LC cryptography library using ISAKit-derived Lean semantics.
* [isakit/qbe-equiv](https://github.com/isakit/qbe-equiv): demo SMT proofs of cross-ISA equivalence checking of QBE using ISAKit-generated semantics.

