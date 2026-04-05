# Bootstrap Guide for New Domains

This guide is written to be used interactively with an LLM assistant. Drop this document and a description of your pipeline into Claude (or any capable model) and work through the six steps below. The templates in the appendix give the model enough structure to guide you without requiring it to invent the methodology from scratch.

The methodology applies to any data-consuming pipeline — LLM-based or not. The questionnaire and templates are written to be domain-agnostic; the model will adapt them to your specific stack and data shape.

---

## How to use this guide

Paste this entire document into your context window, then add a message like:

> "I want to build a synthetic test data pipeline for [brief description of your
> pipeline and what it does]. Please use the methodology in this document to guide
> me through the bootstrap process, starting with the domain discovery questions
> in Step 1."

The model will work through the questionnaire with you, then help you produce a populated catalog, scenario files, and skeleton generation approach tailored to your domain — whether the consumer is an LLM, an ML model, a rules engine, or something else.

---

## Step 1 — Domain Discovery Questionnaire

Before touching any code, answer these questions. They determine every downstream decision — schema design, archetype catalog, injection strategy, and test matrix shape. Work through them with your LLM assistant; it should ask follow-up questions where your answers are ambiguous.

**About your pipeline:**

1. What is the pipeline's job in one sentence? *(e.g., "generates a weekly summary report from customer support ticket history", "classifies incoming support tickets by priority and category", "validates and transforms incoming order records before loading to the warehouse")*
2. What does the input look like — a single document, a JSON record, rows from a database query, a sequence of events, or something else?
3. What does the output look like, and how do you know when it is correct?
4. What does failure look like in production today? *(wrong output, missed edge case, bad classification, compliance violation, silent data corruption, fabricated content, downstream breakage — be specific about which failure modes matter most)*
5. Is the consumer an LLM, a trained ML model, a rules engine, an ETL transform, or something else? This determines how ground truth `expected_behaviour` is defined and how the test assertions are structured.

**About your data:**

6. How many real input samples do you have access to, and can you share them (even redacted) with the model during this session?
7. Are there known quality tiers or segments in your data? *(e.g., new vs. tenured customers, enterprise vs. SMB accounts, high-volume vs. low-volume)*
8. What fields or data elements are most commonly missing or degraded in real inputs?
9. Are there any fields that are *always* absent in production despite being in the schema? *(This is the most important archaeology question — the answer is often surprising and always shapes the catalog.)*

**About constraints:**

10. Are there compliance, safety, or business rules that the pipeline must never violate? These become your hard gates.
11. Is there a scoring or evaluation system already in place, or does one need to be designed alongside the synthetic data pipeline?

---

## Step 2 — Catalog Bootstrap Template

After the archaeology step, populate this template. Every field has a comment explaining what to put there. The model can help you fill this in based on your answers to Step 1.

See `catalog/messiness_catalog_template.json` for the full annotated schema.

**Minimum viable catalog:** one field gap entry (the most impactful missing field), two archetypes (one realistic, one aspirational clean baseline), and three profiles (`clean`, `typical`, `adversarial`). Start there and expand as you run the first test matrix.

---

## Step 3 — Scenario File Template

Each scenario YAML describes one type of real entity the pipeline must handle. You need at least two scenarios: a well-documented representative case and a sparse/unknown case. The model can generate drafts of these based on your domain description.

See `scenarios/scenario_template.yaml` for the full annotated template.

**A good scenario stresses a specific part of the generator.** If the scenario's default data density and context would produce a record indistinguishable from an existing scenario, reconsider whether the new scenario adds coverage.

---

## Step 4 — Skeleton Generation

Choose the simplest generator that produces realistic, internally consistent inputs for your domain:

| Data type | Skeleton generation approach |
|---|---|
| Narrative / rich JSON | LLM with a detailed schema prompt |
| Flat tabular records | Statistical faker (Faker, Mimesis, SDV) |
| Relational multi-table | LLM for narrative coherence + programmatic FK wiring |
| Time-series / events | Parameterized generator with configurable density |
| Documents / text | Template + LLM fill, or domain-specific doc generator |

If you are using an LLM for skeleton generation, adapt the prompt template in `prompts/skeleton_generation_sys.txt`.

**Key things to get right in your skeleton prompt:**

- "Populate ALL fields" is critical — defects are injected after the fact; a skeleton that already has gaps makes injection unreliable.
- "Use realistic but fictitious values" prevents the model from copying real data it was trained on.
- "Internally consistent" is the hardest constraint to enforce — add explicit examples of consistency requirements for your domain (e.g., "all order_ids referenced in shipments must appear in the orders array").

---

## Step 5 — Ground Truth Schema

Every generated synthetic record must be paired with a `ground_truth.json`. See `ground_truth/ground_truth_template.json` for the full annotated schema.

The `expected_behaviour` block is what turns a synthetic record into an assertion. Fill it carefully — it is the specification the pipeline is tested against, not a post-hoc description of what happened.

---

## Step 6 — Bootstrap Sequence

Work through these in order. Don't skip ahead — each step produces the input for the next.

1. **Archaeology** — analyze 50–100 real samples; produce frequency tables and cluster structure
2. **Catalog** — name the clusters, define archetypes, encode co-occurrence rules, define profiles
3. **Scenarios** — define 2–5 entity types that stress different pipeline behaviors
4. **Skeleton generator** — choose the right tool, write the prompt or config, validate one output manually
5. **Injection** — implement programmatic injection functions; identify which archetypes need LLM coherence passes
6. **Ground truth** — for each profile, define `expected_behaviour`; run one cell of the test matrix and validate assertions

**Common failure modes at each step:**

| Step | What goes wrong | Fix |
|---|---|---|
| 1 — Archaeology | You analyze too few samples and miss the rarest (most dangerous) archetypes | Bias your sample toward known failure cases from production, not random samples |
| 2 — Catalog | Archetypes are too fine-grained and overlap | Ask: "would these produce different failure modes in the pipeline?" If no, merge them |
| 3 — Scenarios | Scenarios are too similar — the test matrix has low coverage | Every scenario should stress a different pipeline behavior |
| 4 — Skeleton | Skeleton is internally inconsistent or implausible | Add explicit consistency examples to the skeleton prompt; validate invariants programmatically |
| 5 — Injection | LLM injection produces non-deterministic defects | Move to programmatic injection; use LLM only for narrative/semantic defects |
| 6 — Test matrix | `adversarial` doesn't trigger the hard gate | The gate threshold or detection logic is wrong — treat this as a calibration signal for the scorer, not the generator |
