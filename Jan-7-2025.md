# Project defense - 2nd repetition

## 1. Context

Fugaku is an Arm processor but with a very particular architecture: custom uarch similar to a "mini-GPU".

Double difficulty:
1. Multiple CPU architecture;
2. Heterogeneity of nodes: CPUs + GPUs of various vendors with different/incompatible tooling!

Diagrams: wide variety of configurations/topology
- multiple GPUs per CPU
- different topological links between CPU and GPU


## Table of contents

Try to be more "assured".


## 2. Project management

Did you mention that C++ was a requirement for the project? That you use CMake for the build system?

Skip the "early" approach. Just explain what you do today.
Over 2 min on this, you can shave off ~30s.


## 3. Technical design

### 1. Application architecture

Great!
Diagram and transitions are clear.

### 2. CPU frequency

Its the CPU that can overlap multiple indendendent instructions, not the compiler!

You use `add`s because it is 1 cycle on MOST architectures (not always 1 cycle everywhere!).

Why 11 tests prevent optimizations? What does the compiler have to do with this?

### 3. Compute Performance: IntOPS & FLOPS

Warning: screenshot shows `benchhaha`.

Not "sequential" -> "scalar".

When measuring "ops", we often use MIPS/GIPS (instruction per second).

Shorten the part on the issues you've had, it's a bit too long.

### 4. Memory

Why is latency starting to jump before reaching the theoritical cache size threshold?

Consider indicating the size of DRAM in MiB or even GiB.

Revise this section to be more fluent.


## 4. Report generation

Ok!


## 5. Conclusion

Problematic is answered, good.

Confusion on compatibility with Kokkos/OMP/OpenCL.

Over 20 min before Future Works!

Review the perspectives more quickly!
That's way too long, over 23 min...


## General remarks

Nothing to report.
