# Synthetic Test Data Bootstrap

A methodology and starter template set for building synthetic test data pipelines that reflect what your production data actually looks like — not what you imagined it would look like.

This repo accompanies the article *Your Test Generator Is Already Lying to You*. It contains the templates and prompt scaffolding described in the bootstrap guide, genericized for any domain.

---

## The problem this solves

Every team that builds a data-consuming pipeline eventually builds a test data generator. And every team that builds a test data generator eventually watches it become useless — not broken, useless. The generator still runs, but production keeps finding new ways to fail that the generator never anticipated.

The root cause: the defect catalog was invented, not observed. The generator encodes what engineers imagined bad data looked like. Production delivers what bad data actually looks like. No amount of generator maintenance closes that gap.

This methodology fixes it by doing archaeology first — analyzing what your real data actually looks like before generating anything — and encoding the observed patterns into a catalog that can be kept current as production evolves.

---

## How to use this repo

Drop `bootstrap-guide.md` and a description of your pipeline into Claude (or any capable model) and work through the six steps interactively. The templates here give the model enough structure to guide you without requiring it to invent the methodology from scratch.

Starting prompt:

```
I want to build a synthetic test data pipeline for [brief description of your
pipeline and what it does]. Please use the bootstrap guide in this repo to guide
me through the process, starting with the domain discovery questions in Step 1.
```

Paste the contents of `bootstrap-guide.md` into the context window alongside your prompt.

---

## Repo structure

```
synthetic-test-data-bootstrap/
  README.md                          ← this file
  bootstrap-guide.md                 ← step-by-step methodology guide
  catalog/
    messiness_catalog_template.json  ← catalog schema with inline documentation
  scenarios/
    scenario_template.yaml           ← scenario file template
  ground_truth/
    ground_truth_template.json       ← ground truth manifest schema
  prompts/
    skeleton_generation_sys.txt      ← LLM skeleton generation system prompt
    llm_analyst_sys.txt              ← LLM-as-analyst archaeology prompt
```

---

## The methodology in brief

**1. Archaeology before generation.** Analyze 50–100 real input samples before writing a single line of generator code. Use clustering (k-means or embedding-based) to find natural defect groupings. Use an LLM to name the clusters and define what each means for your pipeline.

**2. Build a catalog, not a list of test cases.** The catalog encodes named, reusable defect patterns (archetypes) with frequency data and co-occurrence rules. Individual test cases go stale; a catalog grounded in real patterns can be refreshed.

**3. Two-stage injection.** Code handles structural defects (nulling fields, clearing arrays, shifting dates — anything that needs to be exact and auditable). LLMs handle semantic defects (contradictions between fields, garbled narrative content — anything that requires understanding the content). Never use an LLM for structural injection.

**4. Ground truth manifests are the test harness.** Every generated record must be paired with a manifest recording exactly what was broken and what correct pipeline behavior should be. Synthetic data without ground truth is interesting but not useful.

**5. Keep the catalog current.** Re-run archaeology on new production samples periodically. When the scorer flags a failure mode that doesn't match any existing archetype, that's a signal the catalog is incomplete — not a signal to patch the generator.

---

## What this methodology does not solve

- **Scorer-as-judge circularity.** If the same model class generates and scores outputs, shared systematic biases will be invisible. Human spot-checks on a random sample remain necessary.
- **Skeleton implausibility.** LLM-generated skeletons are internally consistent but not always realistic. Synthetic data complements real-data testing; it doesn't replace it.
- **Statistical power.** At small N per test cell, score differences are within noise. Decide your minimum N before running the first batch.
- **Rubric completeness.** Rubrics measure what they measure. A well-structured output scores well even if the content is shallow. Human review remains the ceiling.

---

## Contributing

Domain-specific archetype catalogs and scenario files are the most valuable contributions. If you've run this methodology on a domain (e-commerce, support tickets, healthcare records, etc.) and produced a populated catalog, a PR adding it under `examples/[domain]/` is welcome.

---

## License

MIT
