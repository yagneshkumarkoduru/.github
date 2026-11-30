# Contributing

This is the default contributing guide for repositories under
[github.com/yagneshkumarkoduru](https://github.com/yagneshkumarkoduru). Most
repositories have their own `CONTRIBUTING.md` with exact setup and test
commands; that file takes precedence over this one.

## Evidence rules

Every number in a README, evidence file, figure or paper draft must:

1. come from a committed artifact (JSON, CSV or log) written by a committed
   script, not typed by hand;
2. record the seed(s), the exact command and the environment (OS, language
   and package versions, hardware or toolchain);
3. carry exactly one evidence label:

| Label | Use it when the number comes from |
| --- | --- |
| **measured** | a run on real data, real hardware, a GPU, a QPU or open-source CAD tools |
| **simulation** | a physics, cycle or cost model; not hardware |
| **model** | an analytical, op-count or synthesis estimate |
| **synthetic** | synthetic benchmark data or synthetic streams |

4. keep negative results: a worse number or a failed claim is reported and
   documented, not removed;
5. contain no secrets, tokens, absolute local paths or personal data.

## Accessibility

Docs and figures follow [ACCESSIBILITY.md](ACCESSIBILITY.md): meaningful alt
text for every figure, colour-blind-safe plots, no information carried by
colour alone, readable figure fonts, and tables instead of images for numbers.

## Proposing changes

1. Open an issue first for anything beyond a small fix.
2. Fork, branch from `main`, keep the pull request focused.
3. Run the repository's tests and make sure CI passes.
4. Fill in the pull request template, including the evidence table.

By taking part you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).
Security problems go through [SECURITY.md](SECURITY.md), never a public issue.
Contributions are licensed under the license of the repository they go to.
