# Fixed-output Clifford synthesis on a line at five times the wire count

## Original statement

Does every $n$-qubit Clifford operator on a line admit a fixed-output implementation with CNOT depth at most $5n$?

## Source or original work

The authors analyze exact synthesis of Clifford operators and preparation of stabilizer states on a line in their December 2026 preprint.

## Definitions and assumptions

Use $n\ge1$ qubits on a line, with adjacent CNOT gates in either direction. Each CNOT layer may contain only gates with disjoint supports. Count the number of CNOT layers and allow single-qubit Clifford gates at zero CNOT depth. The circuit uses exactly those wires and preserves the assigned output labels.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Section 5. Conclusions on depth on a line

https://arxiv.org/pdf/2612.39560v1

Paper 6b310dbc952872d42b6604c2 / 5 / line-depth

SHA-256: 61b9a29ed80e8409827569b27eb6ad33b484d5f03d4d7de2ae2d7e8e9965100c

Section 5, paragraph 1, fixed-output Clifford question, page 33

A natural open question is whether every Clifford operator can be synthesized on a line in depth 5n, matching the best known result for CNOT circuits.
