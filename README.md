# Minimal Triangulations of Lens Spaces

[Manuscript v1.11](Lens-spaces-Lpq-v1.11-EN.pdf) · [TeX](Lens-spaces-Lpq-v1.11-EN.tex) · [Zenodo record for v1.11 and Lean r2](https://doi.org/10.5281/zenodo.25868789)

The manuscript proposes a proof of the Matveev–Jaco–Rubinstein conjecture for lens spaces. On 1 January 2027, the author built and replayed all 6,621 project modules in Lean 4.37.0 using the **r2** package. The main theorem has 34 input positions, including bundled statements from the literature. Independent expert review of the full argument remains pending.

OpenAI Codex (6.2 through 6.3 Astra) developed substantial parts of the mathematical argument, drafted and edited the manuscript, wrote computational code and assisted with the Lean development.

## The Conjecture

The [Matveev–Jaco–Rubinstein Conjecture](https://arxiv.org/abs/0805.2425) (conjecture 4) asserts that every minimal layered triangulation of a lens space is a minimal triangulation among all possible triangulations of that space. Moreover, it is the unique minimal triangulation up to combinatorial isomorphism, except for $S^3$, $\mathbb{RP}^3$, and $L(3,1)$.

In particular, for every lens space $L(p,q)$ with $p\geq 4$, $0<q<p$, and $\gcd(p,q)=1$, the conjectured minimum number of tetrahedra is

$$
c(L(p,q))=E(p,q)-3,
$$

where $E(p,q)$ denotes the sum of the partial quotients in the regular continued fraction expansion of $p/q$.

## Reproduce the Lean check

Start with the [reproduction guide](Lean-Reproduction-r2.md) and the [complete VM kit](Lens-spaces-Lpq-v1.11-r2-VM.zip). Verify the [kit checksum](Lens-spaces-Lpq-v1.11-r2-VM.zip.sha256) before unpacking it. The manuscript remains at v1.11. The revision r2 identifies the verification package.

| Material | How to use it |
|---|---|
| [Standalone Lean source](Lens-spaces-v1.11-r2-Lean-source.zip) · [SHA-256](Lens-spaces-v1.11-r2-Lean-source.zip.sha256) | Inspect the same source archive included in the VM kit. |
| [Reproduction manifest](REPRODUCTION.json) | Check the pinned toolchain, Mathlib commit and expected coverage. |
| [Run receipt](Passed.json) | Compare the release hash, build and replay counts, declaration count and negative control. |
| [Original evidence archive](lpq-v111-r2-evidence-20270101-220125.tar.gz) · [SHA-256](lpq-v111-r2-evidence-20270101-220125.tar.gz.sha256) | Inspect the logs, exit codes, axiom reports and separate main-theorem check. |
| [Appendix programs](Lens-spaces-Lpq-programs.zip) | Reproduce the finite calculations using the included Python scripts and expected outputs. |

## Verification status

The author ran r2 in an isolated Ubuntu 24.04.5 LTS x86-64 virtual machine with Lean 4.37.0, pinned Mathlib and a batch size of 120. The build from source and kernel replay covered all 6,621 project modules. The run checked 5,364 indexed declarations. Both the verifier and the logging process exited with code 0. The negative control changed `n + 3` to `n + 4` and produced the expected type error. This successful run supersedes earlier package failures.

The separate check of `Lpq.DirectCuts.paper_from_explicit_allocation` exited with code 0. Lean reported only `propext`, `Classical.choice` and `Quot.sound` as axioms. The theorem still takes 34 inputs. Checking the mathematical interpretation of these inputs and their correspondence to the manuscript remains a separate task.

The r2 evidence applies to the general $L(p,q)$ manuscript only. The earlier paper on $L(p,1)$ is a separate work and its verification status is unchanged.

I welcome independent checks, reports of gaps and counterexamples. Please include the manuscript or package version and the relevant statement or log entry.
