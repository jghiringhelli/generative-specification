# Generative Specification

Community home for the Generative Specification methodology — the first programming discipline of the pragmatic dimension, designed for a stateless reader.

- [White Paper](docs/white-paper/GenerativeSpecification_WhitePaper.md) — the focused publication paper (the Zenodo/arXiv version, derived from the Compendium)
- [Compendium](docs/white-paper/GenerativeSpecification_Compendium.md) — the canonical, comprehensive source; the white paper, essays, and submissions derive from it
- [Zenodo preprint](https://doi.org/10.5281/zenodo.19637142) — current published build
- [Ambient Engineer — articles and essays](https://ambientengineer.substack.com)
- [Experiment Supplement](docs/white-paper/GS_Experiment_Supplement.md)
- [Practitioner Protocol](docs/white-paper/GenerativeSpecification_PractitionerProtocol.md)

---

## Join in

Generative Specification is an open working draft. Three ways in, from the smallest:

- **Tell us what is unclear** on any page: [open an issue](https://github.com/jghiringhelli/generative-specification/issues/new/choose).
- **Take a small task** labelled [`first contribution`](https://github.com/jghiringhelli/generative-specification/labels/first%20contribution).
- **Ask or propose** in [Discussions](https://github.com/jghiringhelli/generative-specification/discussions).

How to contribute, and the one question every change is asked: [CONTRIBUTING.md](CONTRIBUTING.md). The method itself is at [genspec.dev](https://genspec.dev).

---

## Repository Structure

```
docs/
  white-paper/          Primary research documents
                          GenerativeSpecification_Compendium.md   — canonical source (everything derives from it)
                          GenerativeSpecification_WhitePaper.md    — derived publication paper (Zenodo/arXiv)
                          GenerativeSpecification_WhitePaper.pdf   — current published build (PDF)
                          GS_Experiment_Supplement.md             — extended experiment data
                          GenerativeSpecification_PractitionerProtocol.md — how-to guide
                          REVIEWING.md                            — how to challenge a claim
  recipes/              Step-by-step guides for common GS scenarios
                          (brownfield, greenfield, migration, bug-fix, takeover, hardening)
  templates/            Reusable specification artifacts
                          project-constitution.md, module-constraints.md, workspace-claude.md

experiments/
  ax/                   Multi-agent adversarial study (eight conditions, AX series)
    notes/              Raw source notes and data used to write the paper
    naive/              Condition 1: no specification, no tooling
    control/            Condition 2: competent prompting, no GS
    treatment/          Condition 3: GS v1 (ForgeCraft treatment)
    treatment-v2..v6/   Conditions 4–8: incremental GS improvements
    realworld-spec/     RealWorld Conduit API spec (hurl files)
    EXTERNAL_ANALYSIS.md  Independent external tool validation across all 8 conditions
    RESULTS.md          Scored results table
  rx/                   Replication experiment — any reader can reproduce
    spec/               The committed GS document (conduit-gs.md)
    runner/             run.sh / run.ps1 — clone, install, run
    evidence/           Pre-committed output (jest-output.json, build logs)
    score/              Rubric and scoring logic

quality-gates/          Community-maintained gate library
  gates/                One YAML file per gate, mapped to a GS property
  schema.yaml           Gate definition schema
  CONTRIBUTING.md       How to propose a new gate

domains/                Domain-specific GS guidance (CLI, fintech, game, ML, creative)
scripts/                Repository utilities
```

---

## What Is Here

### Experiments

| Experiment | Description | Status |
|---|---|---|
| [**AX**](experiments/ax/) | Multi-agent adversarial study. Naive to expert prompting to treatment v1–v6 with ForgeCraft. Establishes quality gradient as a function of specification completeness under controlled conditions. Eight conditions. RealWorld Conduit API benchmark. | Complete |
| [**RX**](experiments/rx/) | Replication Experiment. Independent verification: given the committed GS document, any developer with Docker and an Anthropic API key can reproduce 104 passing tests against a live PostgreSQL instance. | Complete |

---

### Quality Gates

The gate library lives in its own repository: [pragma-works/quality-gates](https://github.com/pragma-works/quality-gates). It holds 103 gates in one schema, each mapped to one of the seven GS properties, with a validator and a template. Anyone can propose a gate by pull request or issue.

- [Browse the gates](https://github.com/pragma-works/quality-gates/tree/master/gates)
- [How to contribute a quality gate](https://github.com/pragma-works/quality-gates/blob/master/CONTRIBUTING.md)
- [Gate schema](https://github.com/pragma-works/quality-gates/blob/master/schema.json)
- [How to choose gates for your project](https://genspec.dev/setup/)

---

### Production Evidence Repositories

Filtered exports of the production codebases used in the experiments. Prior and subsequent history is omitted. Copyright belongs to the respective owners.

| Repository | Description | Role in Paper |
|---|---|---|
| [**brad-gs-build**](https://github.com/jghiringhelli/brad-gs-build) | BRAD legal intelligence engine. 37 commits, Feb 27-Mar 4. Built from scratch under GS methodology. | Case study ss4.1 |
| [**scp-gs-experiment**](https://github.com/jghiringhelli/scp-gs-experiment) | SafetyCore Pro quality gate pass. 4 experiment commits, Mar 16-18. Test files and config only. | Adversarial experiment ss5 |

Commit timestamps are cryptographically signed by GitHub. BRAD shows the full build arc from initial commit to production-grade application in 6 days. SCP shows the experiment window: expert-prompt control condition followed by the GS quality gate pass.

### White Paper

The published preprint is at [doi.org/10.5281/zenodo.19637142](https://doi.org/10.5281/zenodo.19637142). The source and ancillary files are in [`docs/white-paper/`](docs/white-paper/). Community review is open -- see [REVIEWING.md](docs/white-paper/REVIEWING.md) for how to challenge a claim, propose a correction, or map an issue to a section.

---

## Reproducing the Experiments

### RX (any reader can reproduce)

Requirements: Docker, Node.js 20+, Anthropic API key.

```bash
git clone https://github.com/jghiringhelli/generative-specification
cd generative-specification/experiments/rx
docker compose up -d postgres
./runner/run.sh
cat evidence/jest-output.json   # verify: numFailedTests === 0
```

The GS document (`experiments/rx/spec/conduit-gs.md`) is committed verbatim. ForgeCraft produced it, but you do not need ForgeCraft to run this experiment. The document is the reproducible artifact.

### AX (verify from committed evidence)

The pre-run evidence (scores, evaluation transcripts, session logs) is in `experiments/ax/`. The pre-registration commit timestamps prove rubric and design were locked before any experimental run. Clone the repository and inspect the commit history.

---

## ForgeCraft

[ForgeCraft](https://github.com/jghiringhelli/forgecraft-mcp) implements the GS methodology as a local MCP server. It reads from this repository's `quality-gates/` library. Open source, free to use.

```bash
npx forgecraft-mcp setup .
```

---

## Community Convergence

The structural argument developed in ss10 of the white paper: when a practitioner community contributes to a shared GS methodology under quality gates, the specification floor across all governed domains rises monotonically and cannot retreat while quality gates hold. That argument applies to this repository. The quality gate library improves with every accepted contribution. ForgeCraft inherits the improvement. Projects governed by ForgeCraft inherit it in turn.

---

## Licensing

Two licences apply, by kind of content:

| What | Licence | File |
|---|---|---|
| Documents: the Compendium, the white paper and its derivatives, the essays and guides under `docs/`, the course and learning pages, and the genspec.dev site | [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) | [LICENSE](LICENSE) |
| Code and prompts: experiment runners, scripts, the quality-gate library (`quality-gates/`), and the prompts used in the experiments | [MIT](https://opensource.org/licenses/MIT) | [LICENSE-CODE](LICENSE-CODE) |

Reuse with attribution: cite the work as in the Citation section below (`CITATION.cff` has the same data). Material that other people wrote and that this repository only reproduces (for example the output of a third-party tool, or a quotation) stays under its own terms.

## Citation

```
Ghiringhelli, J. C. (2026). Generative Specification: A Pragmatic Programming Paradigm for the Stateless Reader (1.1). Zenodo. https://doi.org/10.5281/zenodo.19637142
```

Contact: jcghiri@gmail.com - [linkedin.com/in/jghiringhelli](https://linkedin.com/in/jghiringhelli) - [genspec.dev](https://genspec.dev) - [ambientengineer.substack.com](https://ambientengineer.substack.com)