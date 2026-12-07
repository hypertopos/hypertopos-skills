---
name: gds-sphere-designer
description: End-to-end sphere design and construction — from data discovery through pattern strategy, YAML generation, build, calibration, and iterative tuning. Use when user asks to "design a sphere", "build a sphere", "create a sphere from my data", "optimize my sphere", "set up hypertopos", "generate sphere.yaml", "import my data into GDS", "what patterns should I build", "why is my recall low", "too many false positives", "how to split dimensions", "which dimensions should I use", "my anomaly rate is wrong", "review my sphere design", or "what's wrong with my detection". Covers both conceptual design (WHAT) and materialization (HOW).
license: Apache-2.0
compatibility: Requires hypertopos CLI (pip install hypertopos). No live MCP session needed for design phases.
metadata:
  author: Karol Kedzia
  version: 0.14.0
  mcp-server: hypertopos
---

# GDS Sphere Designer Skill

End-to-end sphere design and construction. From raw data to navigable geometry.

**Profiles:** `full` — `recalibrate`, `composite_risk` and the calibration tools are outside the default `investigator` profile; start the server with `--profile full` or set `HYPERTOPOS_MCP_PROFILE=full`.

## Core principle

**Fewer focused dimensions on an isolated entity line outperform mega-patterns.**
A focused pattern (3-8 dims) on an isolated line consistently beats a
mega-pattern (10+ dims) on a shared line -- both in recall and precision.
Cross-line composite scoring can close the remaining gap.

**The agent writes the YAML, not the user.** Ask questions about the data, generate
`sphere.yaml`, build, verify. The user's job is to answer questions and approve.

---

## Workflow checklist

Copy this list and tick it off while working:

- [ ] Phase 1: every table classified (anchor / event / lookup), keys and FKs confirmed
- [ ] Phase 2: one concern per pattern, 3-6 dims each, isolated entity line where needed
- [ ] Phase 3: `description` set on the sphere, every line and every pattern
- [ ] Phase 4: fast build (`--no-chains --no-temporal`) verified before temporal and chains
- [ ] Phase 4: anomaly rate near target, calibration health good, `profiling_alerts` reviewed
- [ ] Phase 4: `hypertopos sphere validate --strict` passes
- [ ] Phase 5: per-pattern recall checked against ground truth when labels exist

---

## Phase 1 -- Discover

Understand the data before designing anything.

Ask the user:

1. **What data files do you have?** Format (parquet, CSV), location, approximate size.
2. **What are the main entity tables?** (customers, accounts, products, suppliers)
3. **What are the event/transaction tables?** (orders, transactions, GL entries, shipments)
4. **How do events connect to entities?** Which columns are foreign keys?
5. **What numeric columns matter?** (amount, price, quantity, balance)
6. **Is there temporal data?** (dates, timestamps -- needed for drift detection)

If user provides DDL, schema description, or sample data -- extract answers automatically.

### Schema extraction shortcuts

If user can run queries:
```sql
SELECT column_name, data_type FROM information_schema.columns WHERE table_name = 'orders';
SELECT COUNT(*) FROM orders;
SELECT * FROM orders LIMIT 5;
```

If user has parquet files:
```python
import pyarrow.parquet as pq
print(pq.read_schema("data/orders.parquet"))
```

### Decision tree

For each table:

```
Table has unique business keys + entity properties?
  -> YES -> anchor line (customers, products, accounts)
  -> NO  -> Does it have FK references to anchors + timestamps?
    -> YES -> event line (transactions, orders, shipments)
    -> NO  -> Reference/lookup table -> anchor line (small)
```

### Mapping rules

| Data concept | GDS concept |
|-------------|-------------|
| Entity table (customers, products) | anchor line |
| Transaction/fact table | event line |
| FK column on event -> entity | relation (direction: in) |
| NOT NULL FK | required: true |
| NULLABLE FK | required: false |
| Numeric column on event (amount, price) | event_dimension |
| Aggregate per entity (count, sum, avg) | derived_dimension |
| Pair of FKs on same event | candidate composite_line |
| Date/timestamp column | temporal config |

---

## Phase 2 -- Design

### Pattern strategy: one concern per pattern

Each pattern should capture ONE logical concern:

| Concern | Example dims | What it detects |
|---------|-------------|-----------------|
| Behavioral activity | tx_count, burst_daily, n_categories | How active is the entity? |
| Financial stress | penalty_interest, balance_volatility, min_balance | Is the entity in distress? |
| Exposure/risk | balance_to_loan, income_coverage | Is the entity overextended? |
| Relationships | pair patterns, composite lines | Who does the entity transact with? |

Mixing concerns in one pattern dilutes signal -- behavioral dims dominate
because they have higher variance, pushing stress/risk dims below theta.

### Dimension budget: 3-6 dims per pattern

Ask for each dim: "does this help detect THIS concern?" If no, it belongs
in a different pattern. 1 dim = too little (delta_norm rarely exceeds theta).
10+ dims = too much (signal diluted by noise). Sweet spot: 3-6 per isolated concern.

### Entity line isolation (NB-Split)

**The most impactful design decision.** Patterns on a shared entity line
inherit ALL precomputed dimensions from that line's table.

```
SHARED LINE (accounts):
  behavior_pattern -> gets 8 behavioral + 6 stress + 4 loan = 18 dims
  stress_pattern   -> gets 6 stress + 8 behavioral + 4 loan = 18 dims
  Both diluted. Neither focused.

ISOLATED LINES:
  behavior_pattern on accounts       -> gets 8 behavioral dims only
  stress_pattern on accounts_stress  -> gets 6 stress dims only
  Each focused. Signal preserved.
```

Create an isolated line: same source, different line ID. Zero code change,
only YAML:

```yaml
lines:
  accounts:
    source: accounts
    key: primary_key
  accounts_stress:
    source: accounts      # same data
    key: primary_key      # same keys
```

**Rule:** If a pattern needs exactly N dims, give it its own entity line.

**NB-Split per direction:** When the same entity line appears in multiple
relation roles (e.g. zones as both pickup and dropoff), create NB-Split
lines per direction (`zones_pickup`, `zones_dropoff`). Each direction has
different aggregate behavior — merging them dilutes both signals. Example:

```yaml
lines:
  zones_pickup:
    source: zones
    key: zone_id
  zones_dropoff:
    source: zones      # same data
    key: zone_id       # same keys
```

This applies whenever an event has two FKs pointing to the same entity type
(from/to accounts, origin/destination warehouses, buyer/seller parties).

Full NB-Split design patterns, expected impact table, and cross-line bridging
details are in [references/design-patterns.md](references/design-patterns.md).

### Derived dimension heuristics

For each anchor entity, derive from its event data:

| Feature | Metric | What it captures |
|---------|--------|------------------|
| Activity volume | `count` | How active is this entity? |
| Total monetary | `sum:<amount_col>` | Total value |
| Average transaction | `avg:<amount_col>` | Typical transaction size |
| Volatility | `std:<amount_col>` | How variable are transactions? |
| Peak value | `max:<amount_col>` | Largest single transaction |
| Counterparty diversity | `count_distinct:<fk_col>` | How many distinct partners? |
| Daily burst | `count:window=1d:agg=max` | Peak daily activity |
| Monthly burst | `count:window=30d:agg=max` | Peak monthly activity |
| Inter-event-time mean | `iet_mean` | Average gap between events |
| Inter-event-time regularity | `iet_std` | How regular are event intervals? |

**Rule of thumb:** Start with 8-12 derived dimensions. Too few = weak signal. Too many = noise.
Good starting set: count + sum + avg + std + max + 2-3 count_distinct + burst_monthly.

**Multi-FK patterns:** When an event has two FKs to the same anchor line (e.g. `from_account` / `to_account`), use `anchor_fk` to disambiguate:
```yaml
derived_dimensions:
  - from_pattern: tx_pattern
    features:
      - tx_out_count: count
  - from_pattern: transactions
    anchor_fk: to_account
    features:
      - tx_in_count: count
```

### Composite pattern dimension selection

For composite patterns (entity-pair), always include at least one
per-transaction metric (avg, max) alongside aggregate metrics (count, sum, std).
Aggregate-only dims miss targeted anomalies. See [references/design-patterns.md](references/design-patterns.md).

### Ground truth alignment

When labeled outcomes exist (default, churn, fraud), validate each pattern
independently:

1. Which pattern best separates labeled entities? (`contrast_populations` by MAX |d|)
2. Bottom-up recall: check each labeled entity for `is_anomaly` per pattern
3. The best detector may not be the pattern you expected

Match pattern concern to detection goal. A behavioral pattern will have low
recall on financial distress. A stress pattern will catch distress but miss
behavioral fraud.

### High-variance dims drown drift

If one dimension has 40x the variance of others, temporal drift ranking
will be dominated by that dimension. Check `anomaly_dimensions` on a few
top anomalies. If one dim contributes >80% of delta_norm across most
anomalies, remove or isolate it. For temporal, isolate relational dims
(count_distinct, diversity) into their own pattern.

### Build-time feature blocks

These `sphere.yaml` features are described in [references/yaml-features.md](references/yaml-features.md).
Read the matching section when the design needs one of them:

- **Dimension kind tags** — how each dim gets `bernoulli` / `poisson` / `gaussian`, and how to fix a wrong kind.
- **Bootstrap confidence tuning** — `bootstrap_iterations` and when to change it.
- **Generalized dimension blocks (g/t/s)** — `geo_properties`, `metric_properties`, `semantic_dim`.
- **Label-aware calibration** — the top-level `label_audit:` block.
- **Declarative compliance rules** — `conformance_rules:` on a pattern.
- **Edge table design** — when an edge table pays off, explicit `edge_table` config, anti-patterns.
- **Aliases** — population segments as cutting planes.

### Advanced features

AML-specific features (precomputed dims, graph features, chain lines, scoring axes)
are documented in [references/advanced-features.md](references/advanced-features.md).

### Common patterns by domain

Full domain-specific patterns (financial, supply chain, SaaS, GL) are in
[references/domain-patterns.md](references/domain-patterns.md).

---

## Phase 3 -- Configure

### Choose source tier

| Tier | When | Example |
|------|------|---------|
| **1: Single file** | Clean parquet/CSV | `path: data/customers.parquet` |
| **1c: File + transforms** | CSV with wrong types | `path: data/tx.csv` + `transform:` block |
| **2: Multi-file join** | Entity data across files | `path:` + `join:` with file/on/columns |
| **3: Python script** | Complex transforms, NaN, dates | `script: prepare_accounts.py` |

Use Tier 3 for: non-standard date formats, computed columns, complex joins,
NaN sentinel values. Everything else: Tier 1 or 2. Script must export
`def prepare() -> pa.Table`.

### Generate sphere.yaml

Write the YAML following this template. Include `description` fields -- they help
agents understand the sphere when navigating.

```yaml
version: "0.1.0"

sphere_id: my_sphere
name: "Human-readable name"
description: "What this sphere represents and what questions it can answer."

sources:
  # ... (from source tier decisions)

lines:
  events:
    source: events_source
    key: event_id
    role: event
    description: "What each row represents."
  entities:
    source: entities_source
    key: entity_id
    role: anchor
    fts: true
    description: "What each entity is."

patterns:
  event_pattern:
    type: event
    entity_line: events
    description: "What this geometry captures."
    relations:
      - line: entities
        direction: in
        key_on_entity: entity_id
        required: true
        # edge_max: 10  # optional: continuous mode (default: null = binary 0/1)
    event_dimensions:
      - column: amount
    anomaly_percentile: 95

  entity_pattern:
    type: anchor
    entity_line: entities
    description: "Behavioral profile of each entity."
    derived_dimensions:
      - from_pattern: event_pattern
        features:
          - event_count: count
          - total_amount: sum:amount
          - avg_amount: avg:amount
          - amount_std: std:amount
          - max_amount: max:amount
          - burst_monthly: "count:window=30d:agg=max"
    relations: auto
    anomaly_percentile: 95
    gmm_n_components: 3

temporal:
  - pattern: entity_pattern
    event_line: events
    timestamp_col: date
    window: 90d
```

---

## Phase 4 -- Build + Verify

### Build

```bash
hypertopos build --config sphere.yaml --output my_sphere/ --force --verbose
```

### Iterative build (fast feedback loop)

```bash
# Step 1: Geometry only -- fast iteration on dimensions + calibration
hypertopos build --config sphere.yaml --force --verbose --no-chains --no-temporal

# Step 2: When geometry looks good, add temporal
hypertopos build --config sphere.yaml --force --verbose --no-chains

# Step 3: Full build with chains
hypertopos build --config sphere.yaml --force --verbose
```

### Verify

```
open_sphere("my_sphere")
sphere_overview()                    # Check: anomaly_rate ~5%, calibration.status = ok (theta patterns: calibration_health = good), profiling_alerts, has_temporal
get_sphere_info()                    # Check: score_dims / score_axes on the continuous anchor patterns
get_sphere_info()                    # Check: all lines present, total_rows correct
get_line_profile("entities", "key_property")  # Check: value distribution makes sense
find_anomalies("entity_pattern", top_n=3)     # Check: anomalies have meaningful dimensions
```

### CI / pre-deploy verification

`hypertopos sphere validate --strict`, `hypertopos sphere health --exit-code-on-critical`
and `hypertopos sphere diff` check a built sphere without an MCP session. Gate order and
flags are in [references/operations.md](references/operations.md).

### Profiling alerts as design signal

After build, `sphere_overview` emits `profiling_alerts` when a dimension
has max/p99 ratio > 1.5:

- **Extreme ratio (>3.0):** A handful of entities dominate the dimension scale. Check with `find_anomalies(rank_by_property=dim)`. If genuine, keep. If noise, cap or remove.
- **Same alert on multiple patterns:** Both patterns declare the same dim -- design smell. Each dim should belong to one concern.
- **Moderate alerts (1.5-3.0) on financial data:** Expected -- heavy-tail distributions. Focus on extreme alerts first.

**Rule:** after every rebuild, check `profiling_alerts` before evaluating recall.

---

## Phase 5 -- Iterate

After initial build, the user may want to:

1. **Add more dimensions** -- edit `derived_dimensions`, rebuild with `--no-chains --no-temporal`
2. **Add composite lines** -- add `composite_lines` section for entity pair analysis
3. **Tune thresholds** -- adjust `anomaly_percentile`, `gmm_n_components`, rebuild geometry only
4. **Add temporal** -- add `temporal` section, rebuild with `--no-chains`
5. **Track properties** -- add `tracked_properties` for data quality monitoring
6. **Add aliases** -- segment the population with cutting planes

Each change = edit YAML -> `hypertopos build --force` -> verify. Use skip flags for fast iteration.

### Phase 5b — Incremental ingest

New or changed rows under a fixed design go through `GDSBuilder.incremental_update`
(or `hypertopos sphere ingest`) instead of a full rebuild. Read
[references/operations.md](references/operations.md) before running one: branch staging,
unsupported pattern types, `recalibrate` / `reindex`, batched ingestion with
`finalize_incremental`, and when to full-rebuild instead.

### Per-cohort calibration

`group_by_property` gives independent mu/sigma/theta per subgroup. Use when
subgroups have different normal behavior (e.g. monthly vs weekly accounts).
Effect is marginal when the population is homogeneous.

Add `score_per_group: true` when each group should also be scored against its
own calibrated reference (anomaly_score, conformal_p and is_anomaly become
within-group). Each group then carries its own alarm budget. Requires
`group_by_property`; aim for groups of ~1,000+ members. Groups too small to flag
a member (39 at the 95th percentile, 199 at the 99th) are pooled; entities from unseen groups fall back to the population reference.
The geometry column `score_group` names which reference scored each entity.
`recalibrate` refits every group's reference when the population moves.

### Composite scoring

`composite_risk` combines p-values across patterns via the Wilson harmonic-mean
p-value (HMP) — robust under positive dependence between p-values, which is
exactly the regime where patterns derived from the same event line share
derived dimensions and fire together on the same entity. `passive_scan` screens
the full population.

- **When it helps:** patterns capture genuinely independent signals. A default may be normal in behavior but anomalous in stress.
- **Cross-line bridging:** `composite_risk` and `passive_scan` auto-bridge across sibling lines (same `source` in sphere.yaml).
- **When it doesn't help:** patterns share dims AND entity line. Even with HMP's dependence robustness, adding composite over near-identical patterns adds no orthogonal information.

**Rule:** test single-pattern recall first. If <95% and you have independent
patterns, add composite_risk. If already >95%, composite adds marginal value.

### Shared dims across injection types

If two anomaly types inflate the same dimension, the combined population shift
raises mu/sigma and neither stands out. Detection requires multi-pattern
triangulation -- confirm via a different pattern where only one source contributes.

---

## Calibration recommendations

| Parameter | Default | When to change |
|-----------|---------|----------------|
| `anomaly_percentile` | 95 | Lower (90) for more sensitive detection, higher (99) for fewer flags |
| `dimension_weights` | uniform (unset) | `kurtosis` amplifies heavy-tailed dimensions (weights >= 1); on a `delta_norm`-scored event pattern it can rank real anomalies worse than uniform weights, so set it only after comparing both on labelled or reviewed cases |
| `gmm_n_components` | 3 | Increase if population has distinct sub-groups (e.g. retail vs corporate) |
| `group_by_property` | null | Set when sub-populations have different normal behavior (e.g. per-country) |
| `score_per_group` | false | Add with `group_by_property` to score each group against its own reference; each group has its own budget |
| `tracked_properties` | null | Set for data quality tracking (which entities have null properties) |
| `bootstrap_iterations` | 200 | Set to 0 to skip (fast iteration); raise to 500 for production stable-anomaly confidence |

---

## Troubleshooting

Symptom → fix tables for build, calibration and design problems are in
[references/troubleshooting.md](references/troubleshooting.md). Read it when a build fails
or is slow, the anomaly rate is off, or detection looks wrong.

---

## Unsupervised ceiling

Unsupervised anomaly detection has a hard ceiling -- entities that are
geometrically normal but labeled "bad" for external reasons cannot be caught
by any individual pattern. Cross-line HMP composite can recover a subset
(borderline in 2+ patterns), but genuine quiet outliers remain undetectable.
This is a data completeness problem, not a sphere design problem.

**Ceiling = per-pattern ceiling, not composite ceiling.** Design independent
patterns covering orthogonal concerns, then use `composite_risk` to combine.

---

## Examples

For real-world sphere config examples (banking, supply chain) and quick request-to-build
walkthroughs, see [references/examples.md](references/examples.md).

