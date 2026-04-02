# Skill Node System — Concept & Principles

*Derived from architectural analysis of the gstack skill system.*

---

## What a Skill Is

A skill is not a script. It is a **prompt template** — a structured document that an LLM reads and follows as a workflow. There is no interpreter, no runtime engine, no framework executing it. The LLM is the execution engine. The skill is the specification of what to execute.

This distinction matters because it means the "logic" of a skill lives in prose, not code. Conditionals are written as English. State is carried in the LLM's context window. The only execution is the model following the instructions step by step.

A skill file has three parts:

1. **Frontmatter (YAML)** — metadata: name, allowed tools, hooks, preamble tier
2. **Preamble** — setup that runs at the start of every skill: reads config, checks versions, establishes context variables
3. **Workflow** — the prose instructions the model follows, section by section

---

## What Variables Do at a System Level

The core problem variables solve is **context injection without drift**.

### The drift problem

A normal LLM prompt is stateless. Every time you run it, the model starts fresh and fills gaps with its own assumptions. The longer the conversation, the more output drifts from the original inputs. The model interpolates — it guesses what the user probably meant, what a reasonable answer would be, what good looks like in this context.

### What variables fix

Variables make user inputs **fixed ground truth** that the framework operates on — not suggestions the model might reinterpret.

```
User inputs (collected once, frozen)
        ↓
Variables injected into framework
        ↓
Framework executes deterministically against those inputs
        ↓
Output is a function of (framework + inputs) — not of the model's imagination
```

The user's answers become anchors. The model cannot drift from them because they are pre-decided before the framework begins executing. The framework is not asking the model to figure out what good looks like — it is specifying what good looks like and asking the model to apply that specification to the specific inputs.

### Normal prompt vs framework with variables

| | Normal prompt | Framework with variables |
|---|---|---|
| What guides output | Model's general knowledge | Your encoded expertise |
| Consistency run to run | Variable | Deterministic against same inputs |
| Handling input changes | Regenerate everything | Regenerate only affected sections |
| Who defines "good" | The model | The framework author |
| Completeness | Model decides what to include | Framework mandates every section |

---

## Skills as Processing Nodes

A skill is not just a prompt — it is a **processing node in a network**. Each node:

- Accepts inputs (from user, from files, from previous nodes)
- Applies a framework to those inputs
- Produces outputs (files, structured data, the next node's inputs)

```
Input → [Skill Node] → Output → Input → [Skill Node] → Output
```

### The three input types

**1. Direct user intake**
The user answers questions at the start of the network. Those answers become variables the first skill operates on. This is the entry point.

**2. `.md` files produced by previous skills**
A skill writes its output to a file. The next skill reads that file as its input. The file is the handoff mechanism between nodes. It is persistent, auditable, and human-editable.

**3. Structured data from external sources**
JSON files, API responses, database records — anything the skill can read. The skill doesn't care where the data came from, only that it matches the expected format.

### Files as edges between nodes

The `.md` file is the fundamental unit of inter-node communication. It serves three roles simultaneously:

- **Transport** — carries data from one node to the next
- **Checkpoint** — freezes the output of a node at a point in time
- **Audit trail** — records exactly what each node produced and when

Because outputs are files (not in-memory state), the network is:
- **Resumable** — if node 3 fails, nodes 1 and 2 don't re-run
- **Inspectable** — you can read what any node produced at any stage
- **Editable** — a human can intervene between nodes, modify a file, and the next node operates on the corrected version

---

## The Network Architecture

A full skill network:

```
User answers intake questions
        ↓
Skill 1: Intake processor
→ writes context-file.md (frozen ground truth)

context-file.md
        ↓
Skill 2: Analysis framework
→ reads context-file.md
→ applies domain-specific analysis logic
→ writes analysis.md

analysis.md + context-file.md
        ↓
Skill 3: Strategy / recommendation engine
→ reads previous outputs
→ branches conditionally on analysis values
→ writes recommendations.md

recommendations.md
        ↓
Skill 4: Output formatter
→ applies communication style, structure, compliance rules
→ writes final-deliverable.md

final-deliverable.md
        ↓
Skill 5: Review gate (optional)
→ checks against a checklist or ruleset
→ flags items for human review
→ writes review-notes.md
```

Each `.md` file is a frozen checkpoint. A human can review and edit any file before the next node runs. The network respects human intervention at every stage.

---

## What This Enables That Normal LLM Prompts Cannot

### 1. Expertise encoded once, not re-improvised every time

A normal prompt says "write a financial plan for this client." The model uses its general knowledge — which varies run to run and reflects average advice, not your specific methodology.

A framework says "follow THIS consultation structure, apply THESE thresholds, use THIS risk model." Your expertise is in the framework. The model executes it. Two different operators using the same tool produce structurally identical outputs — different inputs, same methodology.

### 2. Sections independently rerunnable without full regeneration

In a normal LLM conversation, if one input changes, you re-run everything. With a node network, you update the changed variable, regenerate only the downstream nodes that depend on it, and every other node's output stays exactly as it was. The plan is modular, not monolithic.

### 3. Framework enforces completeness — the model cannot skip steps

A normal prompt lets the model decide what to include. If the model judges that a section is less important for this case, it might give it one sentence. Your framework mandates every section. Completeness is guaranteed by the framework, not by the model's judgment about what matters.

### 4. Conditional branching encodes decision trees

A framework can branch on variable values:

```
If {{RISK_TOLERANCE}} = conservative AND {{TIME_HORIZON}} < 10 years
  → activate capital preservation section
If {{NET_WORTH}} > threshold AND {{TAX_BRACKET}} = high
  → activate tax-efficiency section
If {{DEPENDENTS}} > 0
  → activate estate and insurance section
```

The model doesn't decide whether estate planning is relevant for this client — the framework decides that, based on the client's actual answers. The model just executes the activated sections.

### 5. Human intervention at defined checkpoints

Because every node output is a file, a human can read it, judge it, edit it, and then trigger the next node. This is not possible in a single end-to-end prompt chain — you either accept the whole output or start over.

---

## Applied Examples

### Landing page copy network

```
Variables: {{PRODUCT}}, {{ICP}}, {{PAIN_POINT}}, {{TONE}}, {{CTA}}

Skill 1: Hero copy — uses {{PRODUCT}} and {{PAIN_POINT}}
Skill 2: Features section — uses {{ICP}}
Skill 3: Social proof framing — uses {{TONE}}
Skill 4: CTA block — uses {{CTA}}
```

Regenerating section 3 because the tone changed doesn't touch sections 1, 2, or 4.

### Financial advisor / wealth management plan

```
Variables: {{CLIENT_AGE}}, {{INCOME}}, {{NET_WORTH}}, {{RISK_TOLERANCE}},
           {{TIME_HORIZON}}, {{GOALS}}, {{DEPENDENTS}}, {{DEBT}}, {{TAX_BRACKET}}

Skill 1: Client intake → client-profile.md
Skill 2: Situation analysis → situation-analysis.md
         (retirement gap, tax bracket calc, risk scoring)
Skill 3: Strategy framework → strategy.md
         (conditional on risk score, time horizon, tax situation)
Skill 4: Plan writer → wealth-management-plan.md
         (applies firm communication style and compliance language)
Skill 5: Compliance review gate → review-notes.md
         (checks plan against regulatory checklist, flags for human review)
```

### Other domains

**Medical intake → clinical summary**
Variables capture symptoms, duration, medications, history. Framework follows a differential diagnosis structure. The model cannot skip the drug interaction check because the framework mandates it as a section.

**Legal contract review**
Variables capture contract type, jurisdiction, client position, key clauses. Framework applies a clause-by-clause review protocol. Every contract gets the same thoroughness regardless of the model's assessment of complexity.

**Investor due diligence**
Variables capture company stage, sector, financials, team. Framework applies a structured DD checklist (market → moat → team → financials → risks). The model executes the checklist against the specific company, not generic startup advice.

**Therapy notes → treatment plan**
Variables capture presenting issues, session observations, client history. Framework follows a clinical case formulation structure. The plan reflects the specific client, not a generic treatment template.

---

## The Underlying Principle

A normal LLM prompt is a **request**. You are asking the model to figure out what good looks like and produce it.

A framework with variables is a **specification**. You have already decided what good looks like. The model's job is to apply your specification to the specific inputs — not to invent the process.

The variables are the bridge: they carry the specific situation into your pre-defined process, without letting the model reinterpret the process itself.

The skill network is the architecture: it breaks a complex process into discrete nodes, each with defined inputs and outputs, where the model executes one framework at a time against one set of frozen inputs, producing one auditable checkpoint before the next node begins.
