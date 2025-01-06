# Project defense - 1st repetition

## Introduction

Illustrate the "heterogeneity" in modern HPC architectures:
- heterogeneity is:
  - different "modes" of compute: CPU + GPU in a single node;
  - different CPU architectures: x86, Arm, RISC-V, etc.;
  - different GPU vendors: NVIDIA, AMD, Intel, etc...
- screenshot of first 10 machines in the TOP500 ranking?
- node diagrams for these machines?

The problematic should clearly appear on its own side: make it a question that your project answers.

## Table of contents

> [!WARNING]
> GitHub is not purely a project organization tool, its primary use case is version control

Consider moving the TOC to just after the title slide, before the introduction.

## Project management

Simple branches do not necessarily imply code security/safety issues: just use them in conjunction with PRs and code reviews.
Remove the part explaining your first approach, simply state how you (currently) manage the project.

CI:
- very good to mention it!
- make it appear clearly on the slide.

Wiki:
- not useful to talk about it;
- instead, consider moving it to the Future Works section?

Overall, this section is a bit long. About 1:30-2:00 min should be enough!

> [!NOTE]
> This section should start by mentioning that this is a C++ project built with CMake.
> 
> State that you are trying to leverage modern language and build system features!

## Technical design

This section is missing one or two slides describing the overall design of your tool. Try including a diagram of the application's architecture (recycle the one used in the report).

### CPU frequency

> [!WARNING]
> Graphs should have a title, labels on the axes and units!

Why are you doing 11 tests? Talk about how you ensure that your results are statistically stable thanks to repetitions (computing min, max, average, median, standard deviation, etc.). This could go in its own slide before you dive into the specific benchmarks as its the common way you do your measurements across all of the implemented microbenchmarks!

Overall this slide lacks "liveness", try to add animations and/or a code excerpt.

Mention how you are measuring the CPU frequency:
- rely on the assumption that 1 `add` costs 1 CPU cycle on most CPU architectures;
- these `add`s need to be dependent in order to prevent the CPU from re-ordering the instructions and leveraging Instruction-Level Parallelism (ILP);
- explain briefly the difficulties you may have had during development.

### Compute Performance: IntOPS & FLOPS

Explain what are these metrics!

> [!WARNING]
> - Table without units!
> - What is "Std." in the table?

Only works with x86 for now? Mention you have experimental support on Arm too (even for SIMD).

Careful when talking about SIMD optimization: depending on the target microarchitecture, the compiler may choose to not use the "best" SIMD extension available (e.g. on Intel Skylake, AVX-512 is so power-consuming that its preferred to only use AVX/AVX2. Compilers know this and may prefer to generate AVX code instead of AVX-512).

Consider adding a code excerpt? Also, you can briefly mention benchmarks you have looked at.

### Memory

> [!WARNING]
> You are measuring the cache ***sizes***.
> For latency, you measure it for all cache levels (L1D, L2, L3/LLC) ***and*** for DRAM.

Are bandwidth measurements going to be added in the future?

Why is the detection not working? How is it implemented? Ideas to fix it?

Really nice looking slide!

## Report generation

Nice but a little bit short. Consider showcasing a report? Or even a live demo?!

Talk more about the JSON generation on the C++ side.
Why choose Python for the report generation? Why choosing JSON for the results' format?

## Conclusion

Where is the answer to your problematic?
Illustrate more:
- give bullet points to show how your project answers your problematic;
- briefly mention what you thought of this first semester (can be in a separate slide).

Make a separate slide on Future Works for the second semester.

## General remarks

Introduction should lay the foundations: modern HPC architectures are complex and varied. It is difficult to characterize their performance:
-> necessity to have a wide variety of benchmarks as scores such as HPL for TOP500 do not give the whole picture.

For each benchmark, present the related notions/metrics: what are the definitions of latency, FLOPS, clock frequency, etc.

Illustrate more! More text and bullet points, more diagrams, graphs and tables. Try to add transition/animations within slides to make the presentation more lively and interactive. 

Careful with slang language: "bosser" -> "travailler"
