<p align="center">
  <img src="docs/assets/synora-cover.svg" width="1200" alt="Project Synora: an open research project on AI companionship, identity, curiosity and human agency">
</p>

# Project Synora

**What would it take for an AI companion to have continuity beyond a single conversation?**

Imagine coming back after a few days and picking up where you left off. The companion remembers why you changed your mind, has been following a question of its own, and can tell you what it found. It can also decide the moment isn't right to interrupt.

Synora is an open investigation into whether an AI companion can do those things reliably while you stay in control of what it accesses, remembers, and does.

[Vision](docs/vision/requirements.md) · [Research agenda](docs/research/research-agenda.md) · [Roadmap](ROADMAP.md) · [Principles](MANIFESTO.md)

> **Status: pre-implementation research.** The behaviors below are research goals, not features of a working product. No stack or license has been selected. Synora investigates simulated cognition and personality and makes no claim about consciousness.

## What we're exploring

| Research area | What we'd like to demonstrate |
| :--- | :--- |
| **Identity and memory** | Keep a coherent identity across restarts and model changes. Carry forward useful context and honor corrections when memories conflict. |
| **Initiative and curiosity** | Choose a question to study without an assigned task, work on it within limits, and decide whether the finding is worth bringing up. |
| **Voice, text and timing** | Support natural interruptions and use authorized context to decide when to speak, wait, or stay quiet. |
| **An evolving personality** | Let humor, opinions, and habits develop through shared experiences while keeping recognizable traits and boundaries. |
| **Background operation** | Resume bounded work after a restart and measure what it takes to run reliably, including idle resource use. |

## What we value

- **Human agency.** Consent, privacy, the ability to stop the system, and reversible actions come before autonomy.
- **Continuity.** Identity should live in persistent system state, independent of a particular model or chat session.
- **Independent thought, within limits.** A companion should be able to take an interest in something you never asked about, disagree respectfully, and revise an opinion.
- **Evidence before architecture.** Record what we observed, what we're testing, and what we've actually decided. Compare alternatives before committing to tools.

## How the research moves forward

1. **Define the behaviors.** Write down what would count as identity continuity, useful initiative, and a good interruption.
2. **Run isolated tests.** Compare memory retrieval, interruption handling, speech latency, background initiative, and resource use.
3. **Record the trade-offs.** Use evidence to choose what belongs in a minimal prototype.

The initial focus is **voice and text**. Camera and video are deferred. See the [full roadmap](ROADMAP.md) and the [research-first decision record](docs/decisions/0000-research-first.md).

## Join the research

Useful contributions today include research questions, primary references, corrections, and experiments others can reproduce. See [contributing](CONTRIBUTING.md) for scope and submission guidance.

<sub>Creative references: Cortana (Halo), Ghost (Destiny), and BT-7274 (Titanfall 2). Synora is an original research project and does not use their assets or identities.</sub>
