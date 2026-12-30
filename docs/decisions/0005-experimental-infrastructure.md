# ADR-005: First-principles engineering and early hardware-in-the-loop infrastructure

Status: Accepted direction

Make HIL infrastructure an early milestone alongside deterministic software and integration tests. Agents should be able to build, flash, control and observe nodes, capture simultaneous analogue outputs, compare algorithms, and reproduce and report experiments. Requirements and measured results drive technology decisions. Existing audio networking standards and algorithms are useful references and benchmarks, not mandatory choices. First-principles invention is welcome when it can be verified; use established, reviewed cryptography and other security-critical primitives.

Use off-the-shelf platforms before custom PCBs. Hardware validates timing, RF performance, real clocks, DAC behaviour and resource constraints; simulation verifies algorithms and fault scenarios in controlled conditions. See [bench plan](../hil-test-bench.md).
