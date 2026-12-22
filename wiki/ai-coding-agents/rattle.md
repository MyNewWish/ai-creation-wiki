# Rattle (Anthropic): a language where AI writes code and proofs

> Sources: Anthropic, rattle GitHub README, collected 2026-12-19; 终将Ai行 (WeChat), GitHub突破1万Star！Anthropic开源新编程语言Rattle, 2026-12-19
> Raw: [rattle-readme](../../raw/ai-coding-agents/rattle-readme.md); [2026-12-19-rattle-ai-writes-code-and-proofs](../../raw/ai-coding-agents/2026-12-19-rattle-ai-writes-code-and-proofs.md)
> Updated: 2026-12-22

## Overview

Rattle is a Rust-like, dependently typed programming language that Anthropic open-sourced (Apache-2.0) on 12月18日. Its aim is end-to-end verification: memory safety by default, scaling up to functional-correctness proofs, carried all the way down to the executable's bytes running on an x86 processor model.

According to the WeChat article it had passed 1.1万 stars a day later. The article's framing: AI now writes code faster than anyone can check it, and tests only cover the cases you tried. Rattle lets the model write a **machine-checked proof** alongside the code.

The README is blunt about its status: it is a **research preview**, "Not maintained and not accepting contributions", and not security audited.

## How it works

- **Contracts.** Functions carry `requires` (preconditions) and `ensures` (guarantees) contracts, written in **AnTT**, a dependent type theory and proof assistant. Example: a `Vec` accessor with no bounds check, because every caller must prove the index is in range.
- **Proof down to the binary.** The compiler's intermediate representation (MIR) has formal semantics, and contracts become proof obligations over it. A verified backend lowers MIR to an x86 Linux executable.
  - From MIR down to the binary is proved.
  - From source to MIR, the article notes, the compiler front end is still trusted.
- **Three parts:**
  - the `rattle/` compiler and standard library;
  - `antt/`;
  - `x86-model/`, a formal model of x86 processors and Linux in Lean and AnTT.
- **Goals beyond correctness:**
  - 10x faster debug builds than Rust;
  - under 100ms from an edit to a binary in incremental mode;
  - a fully verified O3 backend.
- **Agent support.** The repo ships two agent skills for working with Rattle through an AI model.

## Demos

- **Verified programs:**
  - a verified compiler for a small expression language;
  - a verified zlib that decompresses whole files about 1.5x as fast as libdeflate, in a preliminary benchmark;
  - a ray tracer proved from the physics over real numbers down to floating point, SIMD and threads.
- **AnTT's checker:**
  - nearly all of Lean's Mathlib, over 230,000 theorems, translated and checked;
  - a Lean proof of the Generalized Riemann Hypothesis checked as 1.4 GB of proof terms.
- **The x86 model** boots Linux and runs GCC, Python, Java, nginx and Doom.

## What a proof does not give you

The article's main lesson is for non-programmers building software with AI. Its example is a reconciliation app with a rule that the order amount must equal the amount received. A platform fee (100元 paid, 98元 received) then sends every order to manual review, even though every line is "correct". **Proofs check the rules, not whether the rules are complete**; business experts still have to judge that.

The README adds its own limits:
- known holes in AnTT and Rattle;
- bootstrapping depends on the unverified AnTT and the Rust toolchain;
- the x86/Linux model matches reality only by testing;
- C calls through FFI are taken as axioms;
- only x86-64 Linux is supported.

For everyday AI coding the article offers a lighter substitute: a prompt asking the agent to
- turn requirements into checkable acceptance rules;
- state each feature's preconditions and guaranteed results;
- hunt for miscalculation, data loss and double-processing cases;
- test normal, abnormal and edge cases;
- actually run the tests, list expected against actual, and list separately whatever went untested.

## See Also

- [tibo.dog and pstack](../ai-game-creation/tibo-dog-pstack.md), TLA+ formal verification of game state machines
- [Don't generate the whole game first](../ai-game-creation/eight-stage-ai-game-workflow.md), evidence-based acceptance for agents
- [T3 Code](t3code.md)
- [Muse Glimmer 1.5 (Meta)](muse-glimmer-1-5.md): open-weight ~30B coding model run locally with muse-inference and Pi/OpenCode
- [Bob](../ai-3d-and-motion/bob.md): a 3D modeling and path-tracing engine written in Rattle, with proved safety
