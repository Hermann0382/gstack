# Skill Node System — Implementation Spec

*Precise guide for building a multi-node skill network using the gstack skill architecture.*

---

## Overview

A skill node system is a set of skill directories, each containing a `SKILL.md` (or `SKILL.md.tmpl`), where:

- Each skill is one processing node
- User-collected variables are the inputs
- `.md` files written to disk are the edges between nodes
- The final skill produces the deliverable

This spec covers: directory structure, skill file anatomy, variable conventions, intake patterns, processing node patterns, file handoff conventions, conditional branching, review gates, and a complete worked example.

---

## 1. Directory Structure

```
your-system/
├── intake/
│   └── SKILL.md               # Node 1: collect user inputs
├── analysis/
│   └── SKILL.md               # Node 2: apply analysis framework
├── strategy/
│   └── SKILL.md               # Node 3: generate recommendations
├── output/
│   └── SKILL.md               # Node 4: format deliverable
├── review-gate/
│   └── SKILL.md               # Node 5: compliance / quality check
├── templates/
│   ├── client-profile.md      # output template for node 1
│   ├── analysis.md            # output template for node 2
│   └── final-report.md        # output template for node 4
└── data/
    └── runs/                  # runtime: one folder per client/job
        └── {client-slug}/
            ├── client-profile.md
            ├── situation-analysis.md
            ├── strategy.md
            ├── final-report.md
            └── review-notes.md
```

Each node skill is isolated in its own directory. The `data/runs/{slug}/` folder is the shared workspace — every node reads from and writes to it.

---

## 2. Skill File Anatomy

Every `SKILL.md` has the same three-part structure:

```markdown
---
name: intake
description: |
  MANUAL TRIGGER ONLY: invoke only when user types /intake.
  Collects client information and writes client-profile.md.
allowed-tools: Read, Write, AskUserQuestion, Bash
---

## Preamble (run first)

[Context setup — detect working directory, load any existing state]

---

## Step 1: [First action]
...

## Step 2: [Second action]
...

## Output
Write results to `data/runs/{{SLUG}}/output-file.md`
```

### Frontmatter fields

| Field | Purpose |
|-------|---------|
| `name` | Skill identifier — matches the `/command` user types |
| `description` | Shown to the LLM; include `MANUAL TRIGGER ONLY` to prevent auto-invocation |
| `allowed-tools` | Which tools the LLM can use in this skill |
| `hooks` (optional) | Shell commands that run before/after tool calls |

---

## 3. Variable Conventions

### Naming

Use `SCREAMING_SNAKE_CASE` for all variables to distinguish them from prose:

```
{{CLIENT_NAME}}
{{RISK_TOLERANCE}}
{{TIME_HORIZON}}
{{ANNUAL_INCOME}}
```

### Three categories of variables

**Intake variables** — collected from the user in Node 1, written to the profile file, never changed after that:
```
{{CLIENT_NAME}}, {{CLIENT_AGE}}, {{INCOME}}, {{NET_WORTH}}
{{GOALS}}, {{RISK_TOLERANCE}}, {{TIME_HORIZON}}, {{DEPENDENTS}}
```

**Derived variables** — computed by analysis nodes from intake variables:
```
{{RISK_SCORE}}          — computed from {{RISK_TOLERANCE}} + {{TIME_HORIZON}}
{{RETIREMENT_GAP}}      — computed from {{INCOME}} + {{NET_WORTH}} + {{TIME_HORIZON}}
{{TAX_BRACKET}}         — derived from {{INCOME}} + {{FILING_STATUS}}
```

**Control variables** — booleans that activate or deactivate sections:
```
{{NEEDS_ESTATE_SECTION}}      — true if {{DEPENDENTS}} > 0 or {{NET_WORTH}} above threshold
{{NEEDS_TAX_SECTION}}         — true if {{TAX_BRACKET}} = high
{{NEEDS_INSURANCE_REVIEW}}    — true if {{DEPENDENTS}} > 0 and {{HAS_COVERAGE}} = false
```

### Variable resolution order

1. Variables defined in the current node's section instructions
2. Variables read from the profile `.md` file (previous node output)
3. Variables computed inline during the current node's execution

---

## 4. Node 1: The Intake Skill

The intake skill's only job is to collect inputs and write them to a frozen profile file. It should not analyze, recommend, or interpret — only collect and record.

### Pattern

```markdown
---
name: intake
description: |
  MANUAL TRIGGER ONLY: invoke only when user types /intake.
allowed-tools: AskUserQuestion, Write, Bash
---

## Preamble

```bash
# Establish working slug for this client/job
read -p "Client identifier (no spaces, e.g. smith-john-2025): " SLUG
mkdir -p data/runs/$SLUG
echo "WORKSPACE: data/runs/$SLUG"
```

## Step 1: Collect core profile

Use AskUserQuestion to collect the following. Ask in groups of 3-4 — do not ask all
at once. Confirm each group before moving to the next.

**Group A — Identity**
- Full name
- Age
- Employment status (employed / self-employed / retired / other)

**Group B — Financial position**
- Annual gross income
- Total net worth (approximate range is fine)
- Total outstanding debt
- Primary assets (property, investments, business, other)

**Group C — Goals and timeline**
- Primary financial goal (retirement / wealth building / education / protection / other)
- Time horizon for primary goal (years)
- Secondary goals if any

**Group D — Risk and constraints**
- Risk tolerance (conservative / moderate / aggressive) — explain each before asking
- Any hard constraints (e.g. ethical investing, liquidity needs, existing commitments)
- Number of financial dependents

## Step 2: Confirm inputs

Repeat back all collected inputs as a formatted summary. Ask:
"Does this accurately reflect your situation? Any corrections before we continue?"

Apply any corrections before proceeding.

## Step 3: Write profile file

Write all confirmed inputs to `data/runs/{{SLUG}}/client-profile.md` using this format:

```markdown
# Client Profile
Generated: {{DATE}}
Slug: {{SLUG}}

## Identity
- Name: {{CLIENT_NAME}}
- Age: {{CLIENT_AGE}}
- Employment: {{EMPLOYMENT_STATUS}}

## Financial Position
- Annual income: {{INCOME}}
- Net worth: {{NET_WORTH}}
- Total debt: {{DEBT}}
- Primary assets: {{ASSETS}}

## Goals
- Primary goal: {{PRIMARY_GOAL}}
- Time horizon: {{TIME_HORIZON}} years
- Secondary goals: {{SECONDARY_GOALS}}

## Risk Profile
- Risk tolerance: {{RISK_TOLERANCE}}
- Hard constraints: {{CONSTRAINTS}}
- Dependents: {{DEPENDENTS}}
```

## Output

Confirm to the user: "Profile written. Run /analysis to continue."
```

### Key rules for intake nodes

- **Collect only, do not interpret.** No analysis, no preliminary recommendations.
- **Confirm before writing.** Always show a summary and get explicit confirmation.
- **Write atomic facts.** Each variable gets its own labeled line. No prose summaries.
- **The file is the contract.** Once written, downstream nodes treat it as immutable truth.

---

## 5. Node 2+: Processing Skill Pattern

Processing nodes read from previous output files, apply a framework, and write new output files.

### Pattern

```markdown
---
name: analysis
description: |
  MANUAL TRIGGER ONLY: invoke only when user types /analysis.
allowed-tools: Read, Write, Bash
---

## Preamble

```bash
# Locate the client workspace
SLUG=$(ls -t data/runs/ | head -1)   # most recent, or prompt if ambiguous
PROFILE="data/runs/$SLUG/client-profile.md"
[ -f "$PROFILE" ] || { echo "ERROR: No profile found. Run /intake first."; exit 1; }
cat "$PROFILE"
```

Read the profile output above. Extract and hold in context:
{{CLIENT_AGE}}, {{INCOME}}, {{NET_WORTH}}, {{DEBT}}, {{RISK_TOLERANCE}},
{{TIME_HORIZON}}, {{DEPENDENTS}}, {{PRIMARY_GOAL}}

## Step 1: Compute derived variables

**Retirement gap analysis**
- Estimated retirement need = current income × 0.8 × estimated years in retirement (25 if age < 50, 20 otherwise)
- Current trajectory = net worth compounded at conservative growth rate (4% real) over time horizon
- Gap = retirement need − current trajectory
- Record as {{RETIREMENT_GAP}} (positive = shortfall, negative = surplus)

**Risk score (1-10)**
- Start at 5
- +2 if risk_tolerance = aggressive, -2 if conservative
- +1 if time_horizon > 20 years, -1 if < 10 years
- -1 if dependents > 0
- -1 if debt > 30% of net worth
- Clamp to 1-10
- Record as {{RISK_SCORE}}

**Tax bracket estimate**
- Apply current bracket thresholds to {{INCOME}}
- Record as {{TAX_BRACKET}} (low / medium / high / very-high)

**Section activation flags**
- {{NEEDS_ESTATE_SECTION}} = true if dependents > 0 OR net_worth > $500,000
- {{NEEDS_TAX_SECTION}} = true if tax_bracket = high OR very-high
- {{NEEDS_DEBT_SECTION}} = true if debt > 20% of net worth

## Step 2: Write analysis file

Write to `data/runs/{{SLUG}}/situation-analysis.md`:

```markdown
# Situation Analysis
Generated: {{DATE}}
Client: {{CLIENT_NAME}}

## Derived Variables
- Risk score: {{RISK_SCORE}}/10
- Retirement gap: {{RETIREMENT_GAP}}
- Tax bracket: {{TAX_BRACKET}}

## Section Flags
- Estate section: {{NEEDS_ESTATE_SECTION}}
- Tax section: {{NEEDS_TAX_SECTION}}
- Debt section: {{NEEDS_DEBT_SECTION}}

## Narrative Summary
[2-3 sentences summarising the client's overall financial position and primary challenge]
```

## Output

Confirm: "Analysis complete. Run /strategy to continue."
```

### Key rules for processing nodes

- **Always validate the input file exists before proceeding.** Fail loudly if it doesn't.
- **Show the values you extracted** at the top of your execution — makes debugging easy.
- **Derive all computed variables explicitly** — show the calculation, not just the result.
- **Write derived variables in the same labeled format** as intake variables — downstream nodes read them the same way.

---

## 6. Conditional Branching

Branching is written as English decision steps, not shell conditionals. The LLM follows the decision tree.

### Pattern

```markdown
## Step 3: Asset allocation

Read {{RISK_SCORE}} and {{TIME_HORIZON}} from situation-analysis.md.

Apply the following allocation framework:

**If risk_score >= 7 AND time_horizon >= 15 years:**
- Growth allocation: 80% equities / 15% bonds / 5% alternatives
- Sub-allocation: 60% domestic / 40% international within equities

**If risk_score 4-6 OR time_horizon 8-14 years:**
- Balanced allocation: 60% equities / 30% bonds / 10% alternatives
- Sub-allocation: 70% domestic / 30% international within equities

**If risk_score <= 3 OR time_horizon < 8 years:**
- Conservative allocation: 30% equities / 55% bonds / 10% cash / 5% alternatives
- Sub-allocation: 80% domestic / 20% international within equities

**Additionally, if {{NEEDS_ESTATE_SECTION}} = true:**
Include a liquidity reserve of 6-12 months expenses in cash/cash equivalents.
Set aside 5-10% of portfolio in permanent life insurance consideration (see estate section).
```

### Additive sections (activated by flags)

```markdown
## Section: Tax Efficiency
*Include this section only if {{NEEDS_TAX_SECTION}} = true. Skip entirely if false.*

Given {{TAX_BRACKET}} = high/very-high, prioritise:
1. Max contribution to tax-advantaged accounts before taxable accounts
2. Asset location strategy: hold bonds in tax-advantaged, equities in taxable
3. Tax-loss harvesting protocol for taxable accounts
4. Consider Roth conversion strategy if {{TIME_HORIZON}} > 15 years
```

---

## 7. File Handoff Convention

Every node should follow this file I/O contract:

### Reading
```markdown
## Preamble

```bash
SLUG=$(cat .current-slug 2>/dev/null || ls -t data/runs/ | head -1)
echo "WORKSPACE: data/runs/$SLUG"
cat "data/runs/$SLUG/client-profile.md"
cat "data/runs/$SLUG/situation-analysis.md" 2>/dev/null || echo "ANALYSIS: not yet run"
```
```

### Writing — always append, never overwrite mid-skill
```markdown
Write the complete file content at once at the end of the step.
Do not write partial files and add to them — write the complete output in one Write call.
If the file already exists (re-run scenario), overwrite it entirely with the new version.
Append a `Last updated: {{DATE}}` line at the top so reruns are traceable.
```

### Dependency declaration (in frontmatter comments)
```yaml
---
name: strategy
# depends-on: client-profile.md, situation-analysis.md
# produces: strategy.md
---
```

This is documentation only — it tells a human reading the skill what the node expects.

---

## 8. Review Gate Pattern

A review gate node reads the final output and checks it against a checklist. It does not rewrite — it flags.

```markdown
---
name: review-gate
description: |
  MANUAL TRIGGER ONLY: invoke only when user types /review-gate.
  Checks the final plan against the compliance checklist. Does not modify the plan.
allowed-tools: Read, Write
---

## Preamble

```bash
cat data/runs/$SLUG/wealth-management-plan.md
```

## Step 1: Run compliance checklist

Check the plan above against each item. Mark PASS, FAIL, or N/A:

**Regulatory**
- [ ] No specific securities recommended by name without suitability documentation
- [ ] Risk disclosures present for all investment recommendations
- [ ] Past performance disclaimers present where returns are referenced
- [ ] Client acknowledgement section present at end of plan

**Completeness**
- [ ] All activated sections (from {{NEEDS_*}} flags) are present and non-empty
- [ ] Asset allocation adds up to 100%
- [ ] All goal-specific recommendations trace back to a stated client goal
- [ ] Action steps have priority order and timeframes

**Accuracy**
- [ ] All dollar figures are consistent across sections
- [ ] Risk score cited in plan matches situation-analysis.md
- [ ] Time horizon cited in plan matches client-profile.md

## Step 2: Write review notes

Write to `data/runs/{{SLUG}}/review-notes.md`:

```markdown
# Review Gate Report
Date: {{DATE}}
Reviewer: gstack /review-gate

## Result: PASS / FAIL / PASS_WITH_FLAGS

## Checklist
[paste completed checklist]

## Flags Requiring Human Review
[list any FAIL items with specific location in plan and recommended correction]

## Notes
[any observations not captured by the checklist]
```

## Output

If all items PASS: "Plan cleared. Ready to deliver to client."
If any item FAIL: "Plan has {{N}} items requiring review. See review-notes.md before delivery."
```

---

## 9. Worked Example: Financial Advisor Network

### Complete node map

```
/intake         → data/runs/{slug}/client-profile.md
/analysis       → data/runs/{slug}/situation-analysis.md
/strategy       → data/runs/{slug}/strategy.md
/plan           → data/runs/{slug}/wealth-management-plan.md
/review-gate    → data/runs/{slug}/review-notes.md
```

### Invocation sequence

```
User: /intake
  → answers questions
  → client-profile.md written
  → "Run /analysis to continue"

User: /analysis
  → reads client-profile.md
  → computes risk score, retirement gap, tax bracket, section flags
  → situation-analysis.md written
  → "Run /strategy to continue"

[Optional: human reviews situation-analysis.md, edits if needed]

User: /strategy
  → reads client-profile.md + situation-analysis.md
  → applies conditional allocation framework
  → activates/skips sections based on flags
  → strategy.md written
  → "Run /plan to continue"

User: /plan
  → reads all three files
  → formats complete wealth management plan
  → applies firm communication style from templates/style-guide.md
  → wealth-management-plan.md written
  → "Run /review-gate before delivering"

User: /review-gate
  → reads wealth-management-plan.md
  → runs compliance checklist
  → review-notes.md written
  → PASS or list of items needing human review
```

### Rerun scenarios

**Client updates income figure:**
```
Edit client-profile.md → update {{INCOME}}
Run /analysis          → recomputes tax bracket and retirement gap
Run /strategy          → may change allocation if risk score changed
Run /plan              → regenerates plan with new figures
Run /review-gate       → re-checks compliance
```

Nodes 1 does not re-run. The profile file is the source of truth — you edit it directly.

**Advisor wants different tone on plan:**
```
Edit templates/style-guide.md
Run /plan only → regenerates with new style
Run /review-gate → re-checks
```

Nodes 1–3 do not re-run. Strategy and analysis are unchanged.

---

## 10. Anti-Patterns to Avoid

| Anti-pattern | Problem | Correct approach |
|---|---|---|
| Intake node makes recommendations | Mixes collection with analysis — outputs are polluted by model judgment before the framework runs | Collect only. Analyse in a separate node. |
| Variables defined as prose, not labeled fields | Next node can't reliably extract them | Always write `- Variable name: value` format |
| Node overwrites previous node's output file | Destroys checkpoint — can't go back | Each node writes to its own file |
| Branching written as bash conditionals | Shell state doesn't persist between skill code blocks | Write branching as English decision steps |
| Analysis node asks clarifying questions | Breaks the frozen-input contract | All input collection happens in intake. If analysis finds ambiguity, it writes a flag in the output file and the human decides before strategy runs. |
| Single mega-skill that does everything | Can't rerun individual stages, can't inspect intermediate outputs, can't intervene | One skill per node, one output file per skill |
| No review gate | Completeness and accuracy not verified before delivery | Always end with a review gate, even a minimal one |

---

## 11. Extending the System

### Adding a new node

1. Create a new skill directory with `SKILL.md`
2. Define which files it reads (depends-on) and which it writes (produces)
3. Insert it into the invocation sequence
4. Update the node map at the top of this spec

### Adding a new variable

1. Add it to the intake skill's collection steps
2. Add it to the profile template
3. Reference it by name in any downstream node that needs it
4. Document it in the variable list in this spec

### Parallelising nodes

If two nodes don't depend on each other's output, they can run simultaneously:

```
/analysis-financial  → financial-analysis.md  ┐
/analysis-risk       → risk-analysis.md        ├── both read client-profile.md only
/analysis-estate     → estate-analysis.md      ┘
        ↓
/strategy            → reads all three analysis files
```

In practice with a single LLM session, run them sequentially. In an automated pipeline, they can be parallelised as separate sessions that all write to the same `data/runs/{slug}/` workspace.

### Persisting the system across clients

Each client gets their own `data/runs/{slug}/` directory. The slug is derived from the client name + date at intake. Historical runs are never deleted — they accumulate as an audit trail.

To start a new client: `/intake` — it creates a new slug automatically.
To return to an existing client: at preamble, list available slugs and let the user select.
