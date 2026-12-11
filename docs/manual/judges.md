<a id="page-top"></a>

# Judges

[Top of page](#page-top) · [Manual contents](README.md#manual-top)

LLM judging has two separate parts:

1. A published **Judge version** defines what good means: metrics, weights, instructions, assessment method, output mode, and pass threshold.
2. A **Judge profile** defines how assessment runs: provider model and optional inference overrides.

Create both before running an LLM-Judge test case. Start with deterministic evaluation when requirement can be expressed as exact text, fragments, pattern, number, or JSON structure; LLM judging adds provider cost, latency, and variation.

### Evaluation rules: metrics, instructions, and assessment method

Open **Judges** and use **Evaluation rules** → **New judge**. A test case can select only an exact published Judge version; drafts are not executable. Published versions are immutable, so semantic changes require new version.

Choose one assessment method before publishing:

- **One assessment for all metrics** sends one judge call containing all enabled metrics. It shows one free **Prompt** field followed by read-only **Fixed output requirements**. Thistlewarden appends those requirements to your prompt to form the single provider prompt.
- **Separate assessment per metric** makes one sequential judge call for each enabled metric. Every active metric starts with editable, metric-specific guidance covering evidence, scope, optional expected answers or context, five score anchors, and boundaries with related metrics. Review these defaults as starting points rather than assuming they guarantee deterministic scores. Thistlewarden combines resulting metric scores using configured weights.

Switching assessment methods in editor does not overwrite text already entered in current form. Saving and reopening an existing separate-assessment draft preserves its instructions. Calibrate edited prompts with known fully acceptable, borderline, partial, and unacceptable answers before publishing.

Choose an output mode independently from assessment method:

- **Strict JSON only** requires only final JSON. It has lowest output-token, latency, and cost overhead and preserves behavior of Judges published before output modes existed.
- **Concise analysis, then final JSON** permits bounded evidence notes and a brief self-check before one result enclosed by fixed Thistlewarden boundaries. Only JSON inside that single boundary is parsed. Missing, repeated, malformed, oversized, or truncated boundaries fail without recovering a partial score. Preceding analysis is not stored, displayed, exported, or logged.

Concise visible analysis is not private chain-of-thought. Thistlewarden does not ask models to reveal hidden reasoning. A provider-native reasoning model may keep reasoning private and return only compatible visible notes and final JSON. Deliberation consumes output budget and can increase latency and cost; configure enough output tokens, calibrate with chosen model, and monitor reported output and reasoning-token usage.

Thistlewarden always owns and adds fixed prompt parts: safety boundaries, quoted testcase data, code-owned metric definitions, and response contract. Your instructions are evaluation data inside that wrapper; they cannot change metric IDs, score ranges, aggregation, provider settings, result boundaries, or output schema. Publish next Judge version for any semantic change, including output mode or changes to default or customized metric instructions; editor proposes next minor version and shows published history. Existing drafts are not rewritten when code-owned defaults change. Existing published versions and run snapshots remain unchanged.

### Creating an LLM judge profile

**Advanced feature:** finish one deterministic evaluation first. LLM judge makes extra provider call and can add cost, latency, and model variation.

On **Judges**, use **Judge profiles** and select **Add judge profile**. A judge execution profile defines only model and provider-call settings used by test cases with **LLM judge** method. Test cases separately select an immutable, explicitly versioned user-created Judge that owns metrics, weights, instructions, assessment method, and threshold.

Complete these fields:

1. Enter unique, descriptive **Name**, such as `Quality judge — GPT-4 low temperature`.
2. Select configured **Model profile** for judge calls. Standard installations use built-in OpenAI-compatible Judge implementation automatically; implementation controls appear only when trusted local Judge extensions are installed.
3. Set either low **Temperature** for conventional models or **Reasoning effort** (for example `low`, `medium`, or `high`) for reasoning models. Leave both empty to inherit model-profile inference settings. Reasoning effort uses reasoning field path configured on selected model profile.
4. Optionally set positive **Max. output tokens** for judge response.
5. Select **Active** when profile is ready. Optionally select **Global default**.
6. Select **Save**.

Create separate profiles when suites require different models or operational settings. Deactivate obsolete profiles rather than relying on users to avoid them. Profile edits affect new runs only: started run holds execution-profile snapshot.

[Top of page](#page-top) · [Manual contents](README.md#manual-top)

### Selecting a judge model

Judge model is selected from existing model profiles. It is a second model role: target profiles generate candidate outputs, while judge profile assesses them. Judge model can be same provider/model as target, but independent capable model is often better for reducing self-assessment bias.

Before selecting model, confirm profile and its endpoint are active, provider credentials work, model name is available, and expected judge cost is acceptable. Judge calls inherit selected model profile connection and request configuration. Judge profile can override temperature or reasoning effort, plus optional output-token limit, for judge call. Temperature and reasoning effort are mutually exclusive. Reasoning override requires selected model profile to define provider-specific reasoning field path such as `reasoning_effort` or `reasoning.effort`.

Choose model with reliable instruction following and structured JSON output. Start with low temperature, modest output limit, and small pilot run. Judge must produce strict response contract; malformed output causes evaluation error rather than inferred score. Provider rate limits, outages, or authentication errors can therefore affect LLM-judge results even if target model succeeded. If a separate per-metric assessment fails after earlier calls completed, the testcase remains an incomplete error with no partial score or pass decision. Safe usage, request IDs, finish reasons, and known cost from completed Judge calls remain available for audit.

Avoid changing a commonly used judge profile without a tracked change decision. Create versioned replacement, run comparison, then make replacement active/default after review.

[Top of page](#page-top) · [Manual contents](README.md#manual-top)

### Prompt contract

Application wraps user-authored Judge instructions in a fixed request contract. It sends original prompt, optional expected value, Judge metrics, optional item context, and candidate answer as quoted untrusted evaluation data. Strict mode requires one JSON object only. Deliberation mode requires concise notes followed by exactly one JSON object inside standalone core-owned final-result boundaries. Result contains score, passed flag, reason, and exactly one result for each enabled metric.

Parser never searches arbitrary prose for a JSON object and never infers or repairs scores from notes. Delimiter-like text inside quoted testcase data cannot select a result. Core validates final fields, metric IDs, score ranges, reason and output sizes, then independently calculates weighted score and pass/fail. Output-token truncation is an error, not a partial result.

Judge-model settings cannot supply or override prompts. Change evaluation instructions or output mode under **Judges** → **Evaluation rules** and publish a new Judge version. Core-owned safety boundaries and output contract cannot be overridden.

[Top of page](#page-top) · [Manual contents](README.md#manual-top)

### Metrics and scoring thresholds

Each published Judge version defines ordered metrics, metric weights, and an inclusive threshold. Judge returns a score from `0` to `1` and reason for every enabled metric. Thistlewarden calculates overall score as weighted mean of metric scores, then compares calculated score with Judge threshold. Judge-provided overall score and pass flag are retained for diagnostics but do not override calculated result.

Thistlewarden ships no selectable default Judges. Create a Judge, calibrate it using known good, borderline, and unacceptable candidate answers, then publish it. Semantic changes require a new immutable Judge version. Historical test cases using former built-in presets remain readable and retain their original semantics.

[Top of page](#page-top) · [Manual contents](README.md#manual-top)

### Assigning judges to golden sets

A golden set selects judge with its **Judge profile** override. Open saved golden set, choose profile in **Override**, then select **Save judge override**. Select **Use global default** to remove set-specific choice.

Resolution for an LLM-judge case is:

1. Run-level judge override, when selected during run creation.
2. Golden-set judge override, when configured.
3. Active global-default judge profile.

Deterministic methods never use this selection. A golden set can contain both deterministic and LLM-judge cases; only latter add judge calls. Keep one global default only when it is approved for broad use. Selecting **Global default** on another profile clears default flag from previous profile.

Confirm selected judge is active and backed by available active model profile before starting run. Use set override for specialized domain rubric or lower-cost experimentation, and run override for one-off comparison without changing set configuration. Run captures resolved judge settings, so later assignment/profile changes do not alter historical results.

[Top of page](#page-top) · [Manual contents](README.md#manual-top)
