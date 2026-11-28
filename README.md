```text
IF reader = heuristic engine THEN read ai.landing.pad.json.
ELSE IF reader = AI THEN read ai.landing.pad.low-mem.json.
ELSE continue with the human README.
IF a required reference fails to resolve THEN stop the dependent step AND report the unresolved reference.
```

[Heuristic engine landing pad](ai.landing.pad.json) · [AI landing germ](ai.landing.pad.low-mem.json)

# This Repository Machine Interface

This standalone interface uses a full Lattice seed for heuristic engines and a compact germ for AIs. Both lead to [local ingress](ai.ingress.json), which describes the request context a caller needs to supply. The records provide orientation and request-admission rules for a receiving system.

A request enters through [ingress](ai.ingress.json), proceeds to the [launch pad](ai.launch.pad.json) when admitted, and returns through [egress](ai.egress.json). The first supported operation is a read-only lookup of this interface documentation.

## Lunar Flower AI Seed — expert-system theory

[Read the Lunar Flower AI Seed: Expert-System Contract](https://github.com/alia-june/ethical-and-intellectual-theory/blob/main/blue-prints/LUNAR_FLOWER_AI_SEED_EXPERT_SYSTEM_CONTRACT.md) · [Lunar Flower theory index](https://github.com/alia-june/Lunar-Flower/blob/main/theory/README.md).

The proposed design places AI under an expert-system contract for bounded orchestration, builds the tools and governing structure from the ground up, and reserves generative synthetic decision-making for a reviewed last-resort candidate. The historical five-gate edition named **Production Lock, Reiteration, Hand-off, Informed Operator Validation, and Consequence-Scaled Challenge–Response**. The current **proposed xOSG-1 profile has seven ordered gates**; its source and version are identified below. This is a **reference-only theory seed**, not an activated runtime policy or a change to local ingress/launch/egress authority. Gate Zero has separately published theoretical foundations and an optional modular catalog; publication does not make those invariants operative here.

**Version route — 2026-11-28:** [Pinned xOSG-1 Operations Contract](https://github.com/alia-june/ethical-and-intellectual-theory/blob/fa1de43c27557c9f4e277d8dd6fbd9fc96a46cae/blue-prints/gates/xOSG-1_OPERATIONS_CONTRACT.md) · [25 November ordered-clearance erratum](https://github.com/alia-june/ethical-and-intellectual-theory/blob/fa1de43c27557c9f4e277d8dd6fbd9fc96a46cae/blue-prints/gates/ERRATA_2026-11-25_ORDERED_CLEARANCE_ALPHA_LOCK.md). In the selected seven-gate proposal, Gate Six clears sixth and Gate Seven — Alpha-Lock clears last, after Gates One–Six clear in order for the same candidate and effect scope. Gate One clearance alone does not authorize production. These links describe theory; they do not establish project adoption, instrumentation, independent verification, or a change to this interface's ingress/launch/egress authority.

## m.A.R.S. workspace seed — machine intake reference

Both this repository's [machine ingress](ai.ingress.json), [heuristic landing pad](ai.landing.pad.json), and [AI landing germ](ai.landing.pad.low-mem.json) expose **reference-only** links to the portable m.A.R.S. v0.3.0 workspace seed:

- [Source workspace seed — dastardlyrat](https://github.com/dastardlyrat/m.A.R.S.-Persistent-Tool-less-Amorphous-Workspace/blob/main/seed/WORKSPACE_SEED.json)
- [Matching workspace seed copy — alia-june](https://github.com/alia-june/xOSG-prototype/blob/main/docs/systems-deployment/seeds/mars-workspace/WORKSPACE_SEED.json)

The two JSON files were retrieved through both accounts and had the same Git blob SHA (`b3b0d45b11e840e7d10e4e048f3b51d2a4426c48`) when checked. Their content is a **tool-less, uninstantiated template**, not an agent runtime, deployed workspace, active mission, or authorization to operate. The local ingress still governs request admission. Seed orientation, workspace instantiation, authority assignment, and resource binding remain distinct operations. If a reference cannot be resolved, stop the dependent operation and report it instead of inventing a substitute.

## External errors and lessons — proposed preproduction resource

[Development plan](https://github.com/dastardlyrat/m.A.R.S.-Persistent-Tool-less-Amorphous-Workspace/blob/main/resources/EXTERNAL_ERROR_LESSON_REGISTRY.md) · [Machine-readable registry contract](https://github.com/dastardlyrat/m.A.R.S.-Persistent-Tool-less-Amorphous-Workspace/blob/main/resources/EXTERNAL_ERROR_LESSON_REGISTRY_CONTRACT.json).

This is a proposed **external error/lesson evidence service** for a microcontroller or developer-board host. A future receiver would retrieve applicable historical errors, reviewed lessons, claims, canonical conflicts and regression-test references before production admission. It must check sources, evidence coverage and freshness; the registry must not self-authorize a release. **The external host, service, write approval and enforceable production gate are not implemented.** The links are reference-only; the current machine-intake contracts remain unchanged. Unavailable evidence is not permission to invent a lesson or clear a production lock.

## Publication phase: Stage 0 site hydration

**Public-facing Stage 0 is an asymmetric, ongoing site-hydration and publication activity.** The operator expects a **temporary pause for ancillary-site retooling**, not a permanent completion; the exact pause date is not established. **Each project has its own stages; there is no universal previous stage or mandatory shared Stage 1.** A separate code-rehydration workstream proposes evidence-bound expert-system and programmatic methods, with synthetic generative text restricted to a last-resort, separately reviewed candidate. The machine interface is an orientation and admission record, not proof that Stage 1 exists as a general runtime. [Public phase roadmap](https://github.com/dastardlyrat/ethical-and-intellectual-theory/blob/main/research-ethics/EOL_SITE_HYDRATION_AND_REHYDRATION_ROADMAP.md). Private data is excluded from public release.

## Lattice — Python API and recursive verification

Lattice's atomic, molecular, ordinary-glue, adapter, Universal JSON, and Python-facing API work is indexed in the [Alia June Lattice v0.7.1 staging directory](https://github.com/alia-june/this-repository-machine-interface/blob/9c6730bb91dea4a747660e76988adcad4f7ab7df/staging/lattice-python-v0.7.1-recursive-2026-11-08/README.md). This is a cross-repository reference, not a duplicate deployment or independently admitted release.

- [Architecture and Python API overview](https://github.com/alia-june/this-repository-machine-interface/blob/9c6730bb91dea4a747660e76988adcad4f7ab7df/staging/lattice-python-v0.7.1-recursive-2026-11-08/PROJECT_README_v0_7_1.md)
- [Recursive harness report](https://github.com/alia-june/this-repository-machine-interface/blob/9c6730bb91dea4a747660e76988adcad4f7ab7df/staging/lattice-python-v0.7.1-recursive-2026-11-08/evidence/RECURSIVE_HARNESS_REPORT.md) and [machine-readable results](https://github.com/alia-june/this-repository-machine-interface/blob/9c6730bb91dea4a747660e76988adcad4f7ab7df/staging/lattice-python-v0.7.1-recursive-2026-11-08/evidence/RECURSIVE_HARNESS_FINAL_RESULT.json)
- [Source archive SHA-256 checksums](https://github.com/alia-june/this-repository-machine-interface/blob/9c6730bb91dea4a747660e76988adcad4f7ab7df/staging/lattice-python-v0.7.1-recursive-2026-11-08/SOURCE_SHA256SUMS.txt) and [publication-status ledger](https://github.com/alia-june/this-repository-machine-interface/blob/9c6730bb91dea4a747660e76988adcad4f7ab7df/staging/lattice-python-v0.7.1-recursive-2026-11-08/PUBLICATION_STATUS.json)
- [Original universal Lattice construct JSON](https://github.com/alia-june/this-repository-machine-interface/blob/main/.ai.system.logic/ai.Lattice_Universal_Construct_Empty_Blocks.json)

**Publication boundary:** The staging directory currently hosts documentation, checksums, and test evidence; the full implementation and recursive-harness ZIP archives are not yet hosted on GitHub. Status: **CANDIDATE_ONLY / NOT_CANONICAL / NOT_ADMITTED**. This link does not authorize execution, alter either repository's machine-interface contracts, or publish a production service.

## Project seed extraction

This repository is a machine interface. Its landing seed supplies the compact AI landing germ. Any project may be considered as the source of a separate project seed through **transmigration and decomposting**.

**Decomposting** is decomposition, composting, and composition happening together. Examine the project's parts and relationships while deciding what can feed new growth and how to compose that material into a seed. The emerging candidate can change which boundaries and relationships need further examination.

Before extraction, identify the selected project and pinned revision, the intended seed, the extraction boundary, and the authority and evidence required. The [launch pad](ai.launch.pad.json) records those requirements for a separately approved scope.

See [Decomposting Theory](.ai.system.logic/human.DECOMPOSTING_THEORY.md) for recovery and recomposition, recursive transmigration, and the quadrangle of proper construction.

Our developing technology is documented in [xOSG Prototype](https://github.com/alia-june/xOSG-prototype).

## Human-readable JSON records

Use the [project JSON map](.ai.system.logic/human.PROJECT_JSON_MAP.md) to follow the records by function, find their companions, and locate direct dependencies.

- [Egress](.ai.system.logic/orientation/human.egress.md)
- [Ingress](.ai.system.logic/orientation/human.ingress.md)
- [Heuristic landing pad](.ai.system.logic/orientation/human.landing.pad.md)
- [AI landing germ](.ai.system.logic/orientation/human.landing.pad.low-mem.md)
- [Launch pad](.ai.system.logic/orientation/human.launch.pad.md)

<!-- Attribution note: "The Man-Machine" (1978) is a work by Kraftwerk. The reference to "man-machine" is credited to Kraftwerk; no affiliation or endorsement is implied. -->

## Project directory and related work

[Browse the dastardlyrat project directory](https://dastardlyrat.github.io/).

- [m.A.R.S.-Persistent-Tool-less-Amorphous-Workspace](https://github.com/dastardlyrat/m.A.R.S.-Persistent-Tool-less-Amorphous-Workspace)
- [ethical-and-intellectual-theory](https://github.com/dastardlyrat/ethical-and-intellectual-theory)
- [modular-recursive-plugin-pipeline](https://github.com/dastardlyrat/modular-recursive-plugin-pipeline)

## Public cross-repository discovery

**Public research directory:** [topic map](https://dastardlyrat.github.io/research.html) · [machine-oriented navigation](https://dastardlyrat.github.io/machine.html) · [dated structured catalog](https://dastardlyrat.github.io/research-index.json). The directory indexes public entry points for source-led study; it is not a license override, consent to personal-methodology fingerprinting, or runtime authorization.
