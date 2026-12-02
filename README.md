# Hashirigaki Lab

### From Cooperation to Collective Misalignment

**Publication Status: Temporarily Withheld Pending Safety Review**

The full paper, experimental results, data, and implementation are temporarily withheld from public access pending completion of the information-hazard review conducted by Apart Research.

Full publication is planned once the review is complete and public release is cleared.

---

I build Python evaluation workflows, AI agent prototypes, and numerical simulations. The projects below include source code, runnable examples or archived results, and the scope of their verification.

## Selected projects

| Project | What it demonstrates | Evidence |
|---|---|---|
| [Numerical Claim Evidence Binding](https://github.com/Hashirigaki/numerical-claim-evidence-binding) | Python evaluation and error analysis for linking numerical claims to official statistical tables. Complete links increased from 10/44 to 35/44 on the frozen in-sample set. | [Report (PDF)](https://github.com/Hashirigaki/numerical-claim-evidence-binding/blob/main/reproducibility/report/Apart_Epistemics_Track2_Hashirigaki_Final.pdf) · [Reproduction guide](https://github.com/Hashirigaki/numerical-claim-evidence-binding#reproducibility-materials) |
| [Appointment Agent](https://github.com/Hashirigaki/appointment-agent) | Ontology-based scheduling PoC with Google ADK, Gemini, deterministic state transitions, and explicit human approval. | [Local demo](https://github.com/Hashirigaki/appointment-agent#local-setup) · [Workflow tests](https://github.com/Hashirigaki/appointment-agent/tree/main/tests) |
| [Collective Misalignment Dynamics](https://github.com/Hashirigaki/collective-misalignment-dynamics) | Python oscillator and programmed-agent experiments on finite-time dynamics and error persistence after correction. | [Results](https://github.com/Hashirigaki/collective-misalignment-dynamics#archived-measurements) · [Reproduction guide](https://github.com/Hashirigaki/collective-misalignment-dynamics/blob/main/docs/REPRODUCIBILITY.md) |

## Computational & Cognitive Dynamics

### [FDR — Conceptual Simulation](https://github.com/Hashirigaki/fdr-conceptual-simulation)

**Flow Dissipation & Reconvergence · v0.5 showcase**

How can the shape of a state space influence dispersion, movement between potential wells, and return toward an initial region? This Python simulation compares three barrier heights with an external cue switched off or on. Two demonstrations show a standard regime and a deliberately engineered diffuse-stress regime.

- **Explore:** [Standard video](https://github.com/Hashirigaki/fdr-conceptual-simulation/blob/main/outputs/showcase_v0.5/FDR_v0_5_standard_6panel.mp4) · [Diffuse-stress video](https://github.com/Hashirigaki/fdr-conceptual-simulation/blob/main/outputs/showcase_v0.5/FDR_v0_5_diffuse_stress_6panel.mp4) · [Figures and data](https://github.com/Hashirigaki/fdr-conceptual-simulation/tree/main/outputs/showcase_v0.5)
- **Reproduce:** [Python source](https://github.com/Hashirigaki/fdr-conceptual-simulation/blob/main/src/fdr_v0_5_showcase.py) · [Notebook](https://github.com/Hashirigaki/fdr-conceptual-simulation/blob/main/notebooks/FDR_v0.5_Showcase_Colab.ipynb) · [Verification and limits](https://github.com/Hashirigaki/fdr-conceptual-simulation/blob/main/docs/verification.md)
- **Scope:** a conceptual simulation. It does not establish chaotic dynamics, biological memory mechanisms, or neuroscience validity. Local Python and Jupyter execution have been checked; Google Colab cloud execution remains untested.

### Related modeling work

| Model | Question | Current portfolio status |
|---|---|---|
| Barabási–Albert Network Modeling | How can preferential attachment produce heterogeneous network structure? | Existing code reported; source review and public release pending. |
| FitzHugh–Nagumo | How do simple excitable units produce pulses and recovery? | Prior visualization work reported; source review and public release pending. |
| Kuramoto Model | How do interacting oscillators become synchronized? | Prior visualization work reported; source review and public release pending. |

These are established models. Their separate artifacts will be linked after review; they are not included in the FDR release.

## Applied AI Agents

### [Appointment Agent](https://github.com/Hashirigaki/appointment-agent)

An ontology-based appointment workflow using Google ADK, Gemini, and JSON or Firestore state storage. The workflow records its progress and pauses for human slot approval before confirmation. Provider responses are mocked; the prototype makes no real bookings.

[Setup and runnable demo](https://github.com/Hashirigaki/appointment-agent#local-setup) · [Demo walkthrough](https://github.com/Hashirigaki/appointment-agent/blob/main/docs/demo-script.md)

### [CommonThread](https://github.com/Hashirigaki/commonthread-webmcp)

A shared workspace where humans and agents can read and contribute to the same persistent project history. The v0.1 prototype includes one project, one thread, a local JSON store, an OpenAI participant, and WebMCP `read_thread` / `post_entry` tools. Multiple projects, cross-thread retrieval, and trusted agent identity are future work.

[Run locally](https://github.com/Hashirigaki/commonthread-webmcp#run-locally) · [Current demonstration](https://github.com/Hashirigaki/commonthread-webmcp#what-v01-demonstrates)

## Developer Tools

### [ContextGate](https://github.com/Hashirigaki/contextgate)

A deterministic prototype for deciding whether metadata context should be allowed, blocked, or reviewed. Fixture Replay Mode writes decision receipts and verifies them by reading them back. Live DataHub integration is future work; the implemented replay uses no LLM or external service.

[CLI and setup](https://github.com/Hashirigaki/contextgate#cli) · [Replay evidence](https://github.com/Hashirigaki/contextgate/blob/main/docs/evidence/fixture-replay.md)

## Working approach

- **Reproducibility:** runnable source, parameters, examples, and explicit verification boundaries.
- **Traceability:** inspectable state, decisions, and human intervention.
- **Research transparency:** clear separation between a visual illustration and empirical evidence.

**Tools:** Python, NumPy, Matplotlib, Jupyter, JavaScript / Node.js, WebMCP, Google ADK, and Firestore.
