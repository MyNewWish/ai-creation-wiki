# GitHub突破1万Star！Anthropic开源新编程语言Rattle，让AI写代码的同时证明代码正确

> Source: https://mp.weixin.qq.com/s/eOA0xdPJgrrTUtVY0Jm64g (WeChat article by 终将Ai行)
> Collected: 2026-12-19
> Published: 2026-12-19

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English (names and numbers verbatim), plus a few short quotes. Read the original at the source link above.

## Facts stated by the article

- On 12月18日 Anthropic published a new programming language, Rattle; by 12月19日 the GitHub repo had passed 1.1万 stars. It aims to let AI write code together with a machine-checkable mathematical proof of which requirements the program meets under stated conditions.
- Motivation: AI writes code faster than people can check it; tests cover the cases tried (1000 simulated bills) but not whether, e.g., one bank transaction can ever be matched to two orders. Formal verification states requirements as mathematical rules and proves the program satisfies them.
- Illustrative (not an official product) reconciliation example with three rules: one bank transaction matches at most one order; match only when amounts are equal; every order appears in the result. `requires` states preconditions (each transaction has a unique id); `ensures` states guaranteed results (no transaction id appears twice among matches). AI can help write code and proofs.
- Rattle looks like Rust and comes with a proof assistant called AnTT. From MIR to an x86 executable the compiler backend must prove meaning is preserved; source to MIR still trusts the compiler front end.
- Published examples: a verified compiler, a zlib decompressor and a ray tracer. In a preliminary test the verified zlib decompressed whole files about 1.5倍 as fast as libdeflate — only for that test.
- Limit: proofs check rules, not whether the rules are complete. If the platform deducts a 2元 fee (customer pays 100元, merchant gets 98元), the equal-amount rule marks it for manual review even with every line correct. Business experts must judge rule completeness. Anthropic says Rattle is a research preview and not security audited.
- A prompt to add to requirements for ordinary users: turn requirements into checkable acceptance rules; state preconditions and guaranteed results for each feature; find cases causing miscalculation, data loss or double processing; design normal, abnormal and edge-case tests; actually run the tests and list expected vs actual; list unrun tests, unverifiable features and remaining risks separately. This improves acceptance but is not a mathematical proof.
