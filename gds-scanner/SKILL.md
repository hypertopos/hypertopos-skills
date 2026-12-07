---
name: gds-scanner
description: Advanced anomaly detection — cross-pattern discrepancy, geometric neighbor contamination, temporal trajectory shape, population segment shift. These scans find anomaly types invisible to standard find_anomalies and passive_scan. Use when the sphere has multiple patterns covering the same entity line, temporal data, or categorical properties (nation, segment). Requires hypertopos MCP server.
license: Apache-2.0
compatibility: Requires hypertopos MCP server. Designed for Claude Code and compatible agents.
metadata:
  author: Karol Kędzia
  version: 0.14.0
  mcp-server: hypertopos
---

# GDS Scanner

A GDS scanner looks for anomaly types invisible to standard `find_anomalies`
and `passive_scan`: cross-pattern discrepancies, geometric neighbor
contamination, non-linear temporal trajectories, and population segment
shifts.

Each scan below targets a distinct anomaly category. Standard detection
finds entities that are anomalous — these scans find entities that are
anomalous in ways standard detection cannot see. Covering all four gives
the most complete picture; skipping one leaves that category unchecked.

**Profiles:** `full` — the `detect_*` scans and `find_drifting_entities` are outside the default `investigator` profile; start the server with `--profile full` or set `HYPERTOPOS_MCP_PROFILE=full`.

> **Note:** Prefer the `detect_*` tools over the manual recipes below — they encapsulate these
> workflows in a single call. Key algorithm differences from manual recipes:
>
> - `detect_neighbor_contamination` uses **inverted search** — starts from anomalous
>   entities, finds their normal neighbors, checks contamination rate. More effective
>   than the manual "sample normals → check neighbors" approach. The `sample_size`
>   parameter means "anomalous entities to start from", not "entities per group".
> - `detect_trajectory_anomaly` uses **full temporal scan** — streams all temporal data,
>   classifies every entity's trajectory shape, ranks by `wasted_motion`
>   (path_length - displacement). No need to manually call `find_drifting_entities` at
>   multiple rank offsets. The `displacement_ranks` parameter is deprecated/ignored;
>   `top_n_per_range` is a total results cap.

---

## Scan checklist

- [ ] Scans chosen from "Choosing which scans to run"; the alias scan run whenever aliases exist
- [ ] Every chosen scan run, preferring its `detect_*` tool where one exists
- [ ] Each category without a finding reported as "not detected", never silently skipped

## Alarm budget, diverse selection, and the cell gate

On a calibrated pattern (non-empty `score_dims`), large-population scans start from a calibrated statement: `is_anomaly` means `conformal_p ≤ 1 − anomaly_percentile/100`, so at the 95th percentile a 100K-entity population carries about 5K flags a clean population would also produce. Budget downstream cross-pattern and contamination work for that load: work the list in `anomaly_score` order (the default), or keep only the entities whose `conformal_p` is well below the budget. There is no entity-level FDR to switch on. On a pattern flagged by θ there is no budget and no `conformal_p` (`calibration.guarantee` is `"none"`): prune by `delta_norm` against θ there. Use `select="diverse"` to surface the distinct types of anomaly present in the population rather than ranking purely by severity; this applies submodular facility location to maximize geometric coverage across the result set, which is critical when the scan feeds into segment shift or trajectory shape analysis where variety matters more than extremity.

```
find_anomalies(pattern_id, top_n=50, select="diverse")
-> candidate set spanning distinct anomaly signatures
```

On patterns without the calibrated score (event, GMM, discrete) and populations <= 50K (where bootstrap confidence is computed), `min_confidence` is a second-pass filter:

```
find_anomalies(event_pattern_id, top_n=50, min_confidence=0.7)
-> stable-anomaly subset for downstream cross-pattern and contamination analysis
```

For mixed-type patterns (check `dimension_kinds` in sphere_overview — look for a mix of poisson/gaussian/bernoulli), compare the two scores every result already carries:

```
find_anomalies(pattern_id, top_n=50)
-> each polygon has delta_norm (L2) and bregman_divergence (distribution-aware)
```

Bregman divergence scores each dimension according to its statistical kind (KL for counts, KL for binary, squared z-score for continuous). On patterns with heterogeneous dimension types, an entity with a high `bregman_divergence` but a modest `delta_norm` is one L2 under-ranks because it treats all dimensions identically. `explain_anomaly` attributes `delta_norm` (not the divergence) per dimension: `top_dimensions[].pct_of_total` is each dim's share of `delta_norm²`, tagged with its `kind`.

Coverage first, pruning second: the diverse call spans the anomaly types, the `conformal_p` / `min_confidence` cut prunes borderline detections before expensive multi-pattern verification — unstable anomalies inflate false discrepancy signals.

**Multi-resolution FDR — spatial × temporal hierarchies.** When the pattern declares `fdr_hierarchy:` (spatial) and/or `fdr_temporal_hierarchy:` (temporal) in `sphere.yaml`, `find_anomalies` accepts `fdr_resolution="<spatial_level>"` and `fdr_temporal_resolution="<temporal_level>"` with `fdr_alpha` to gate returned anomalies to cells enriched in `is_anomaly` (per-level BH/Storey FDR over cells, Storey by default). Use `fdr_resolution` to surface "this bank / this region is the hot-spot" (population-level rate spike in a sub-group), `fdr_temporal_resolution` for "this epoch fired" (time window with elevated density no single entity shows). Combined → intersection: an entity survives only when its cell cleared every named level on BOTH axes. Watch for degenerate levels (single-cell levels rejecting nothing) — drop to single-axis mode before raising alpha.

**Which dimension drove a flag.** `explain_anomaly` splits the evidence (`bits = −log2 conformal_p`) over the scoring axes and then over the dimensions (`top_dimensions[].bits`, with `pct_of_total` in percent), so root cause reads the driving dimension for each survivor straight from the explanation. `anomaly_dimensions` on `find_anomalies` rows carry the same split as `{dim, z, pct_of_total}` (`{dim, delta, pct_of_total}` on a θ pattern).

**Reliability filter before downstream work.** Every flagged polygon carries `reliability_flags` — two flags fire independently: `single_dim_driven=true` (one dim carries >70 % of `delta_norm²`; likely data-quality artefact rather than multi-dim fraud signal) and `low_confidence_bucket=true` (bootstrap `anomaly_confidence < 0.5`; fragile to resampling). Treat either as a soft hit before feeding into cross-pattern or contamination analysis — unstable anomalies inflate false discrepancy signals.

---

## Choosing which scans to run

| Sphere characteristic | Relevant scan |
|---|---|
| Entity line covered by 2+ patterns | Cross-pattern discrepancy |
| Any pattern with entities | Geometric neighbor contamination |
| Patterns with `has_temporal: true` | Temporal trajectory shape |
| Categorical properties (nation, segment, region) | Population segment shift |
| Sphere has aliases (`get_sphere_info` shows aliases) | Alias anomaly scan — **mandatory** |
| Pattern has edge table (`edge_stats` returns `has_edge_table: true`) | `contagion_score_batch` for neighbor contamination via transaction graph |
| Any anchor pattern with ≥ 5 dims | Topological / local-cycle anomalies — `find_topological_anomalies(pattern, top_n=20, k_neighbors=100)` ranks by local H_1 cycle persistence. Empirical lift is mid-rank, NOT top-N: use as composition input for HMP / `passive_scan`, not a top-N drill-down replacement |

---

## Alias anomaly scan

**Mandatory.** Aliases are derived views with their own geometry — scanning
only base patterns misses alias-specific anomalies. Skipping alias coverage
is the most common cause of incomplete discovery in benchmarks.

For every alias returned by `get_sphere_info()`:

```
find_anomalies(alias_pattern, top_n=20)
attract_boundary(alias, base_pattern, direction="in")
attract_boundary(alias, base_pattern, direction="out")
```

Alias-specific anomalies often surface aggregation-level signals (e.g.,
vendor-level or segment-level deviations) invisible in entity-level base
patterns.

---

## Cross-pattern discrepancy

**What it finds:** entities anomalous in ONE pattern but NORMAL in another.
This is the OPPOSITE of multi-source confirmation (threshold=2).

For each entity line covered by 2+ patterns:

```
passive_scan(line_id, threshold=1)
```

To include near-threshold entities in the discrepancy analysis, add borderline sources:
```
passive_scan(home_line_id=line_id, sources='[
  {"type": "geometry", "pattern_id": "pattern_a"},
  {"type": "geometry", "pattern_id": "pattern_b"},
  {"type": "borderline", "pattern_id": "pattern_a", "rank_threshold": 80}
]')
```

See gds-fraud-investigator skill for full source type reference (`geometry`, `borderline`,
`points`, `compound`).

Filter results to entities with source_count=1. For each:

```
cross_pattern_profile(key, line_id)
explain_anomaly(key, pattern_id)   -> check pct_of_total + kind per dimension
```

What you're looking for: one pattern says "anomalous", another says "normal".
Example: supplier anomalous in pricing but normal in activity. This is a DISTINCT
finding type — do not collapse with multi-source findings.

Use `top_dimensions[].pct_of_total` (each dim's share of `delta_norm²`) to rank
the driving dimensions. In cross-pattern discrepancy cases, the `kind` tags of
the top dims often reveal that a bernoulli or poisson dimension carries
the anomaly signal in one pattern while gaussian dims dominate the other — this
dimension-kind mismatch explains WHY the two patterns diverge on the same entity.

**Common mistake:** using threshold=2 (finds agreement). Here you need threshold=1
(finds discrepancy).

**Complementary:** For spheres with clear cluster structure, `cluster_bridges(pattern_id)` surfaces entities that straddle cluster boundaries — these often manifest as cross-pattern discrepancies (anomalous in one cluster's context, normal in another's).

## Geometric neighbor contamination

**What it finds:** normal entities whose geometric neighbors are systematically
anomalous. The target is NORMAL — invisible to any anomaly scan.

> **Prefer (in order):** (1) `detect_neighbor_contamination` — inverted search, most effective.
> (2) `contagion_score_batch(candidate_keys, pattern_id)` — if edge table available, computes
> exact anomalous/total neighbor ratio via transaction graph. (3) Manual recipe below — fallback.
>
> **As-of retrospective scan:** `contagion_score_batch` (and the other five
> edge-table graph primitives) accepts an optional `timestamp_cutoff` parameter
> (Unix seconds). Use it to re-run the scan as the graph looked on a prior date —
> useful for validating new detection recipes against historical snapshots without
> reopening the sphere at a different manifest version.

**Manual recipe** (fallback): run `find_similar_entities` on at least 10 entities
(5 anomalous + 5 normal).

**From anomalous entities:**

```
For 5 anomalous entities from find_anomalies:
  find_similar_entities(primary_key, pattern_id, top_n=10)
  check_anomaly_batch([neighbor_keys], pattern)
If a NORMAL neighbor has >50% anomalous neighbors, it is a contamination target.
```

**From normal entities:**

```
For 5 normal entities (score_rank_pct 30-70):
  find_similar_entities(normal_key, pattern, top_n=10)
  check_anomaly_batch([neighbor_keys], pattern)
```

Contamination targets are by definition normal — you won't find them
by only checking anomalous entities. Check both directions.

## Temporal trajectory shape

**What it finds:** entities with non-linear temporal trajectories (arch,
V-shape, spike-recovery) that have near-zero displacement — invisible
to top-N drift ranking.

> **Prefer `detect_trajectory_anomaly`** — it performs a full temporal scan,
> streaming all temporal data and classifying every entity's trajectory shape.
> It ranks results by `wasted_motion` (path_length - displacement), which directly
> targets non-linear trajectories. No need to manually probe at multiple displacement
> rank offsets. The `displacement_ranks` parameter is deprecated/ignored; use
> `top_n_per_range` as a total results cap. Use the manual recipe only if `detect_*`
> tools are unavailable.

**Manual recipe** (fallback): run `dive_solid` on entities from DIFFERENT
displacement ranges — not just top-10 or mid-rank. Check at least one entity
from each range:
- Top-5 displacement (likely linear drift)
- Rank 20-50 (moderate — may be non-linear)
- Rank 100-200 (low displacement — arch/V candidates hide here)

```
dive_solid(primary_key, pattern_id)
```

Inspect delta values across slices:
- Monotonic increase = linear drift (already caught by drift detection)
- Up-then-down (arch) or down-then-up (V) = trajectory anomaly
- Flat = no signal (move to next range)

**If flat at rank 20-50, check rank 100-200 before concluding.**
Arch trajectories can have very low displacement.

If arch/V-shape found:

```
find_drifting_similar(primary_key, pattern_id, top_n=20)
```

This recovers the full cohort sharing the same trajectory shape.

Key insight: linear drift has HIGH displacement. Non-linear trajectories
have NEAR-ZERO displacement — they cancel out over time. Searching lower
displacement ranges is the only way to find them.

## Population segment shift

**What it finds:** a specific segment (nation, category, region) that shifted
collectively — individual entities below theta, group centroid moved significantly.

Run after every `find_regime_changes` detection. Do not dismiss a regime change
as "data boundary" without segment analysis first.

```
get_line_schema(entity_line)  -> find categorical properties
```

For each categorical property with <50 distinct values:

```
find_anomalies(pattern, property_filters={"<prop>": "<value>"}, top_n=50)
```

Compare anomaly counts per segment value. The segment with disproportionately
more anomalies = affected group.

**When you find the affected segment, list ALL entity keys in it:**

```
search_entities(entity_line, "<prop>", "<segment_value>")
```

These are ALL entities in the shifted segment — include the full key list
in the report. Do not just say "GERMANY shifted" — list every entity.

**Common mistake:** detect regime change, attribute to data boundary, move on.
Decompose by segment before dismissing.

---

## When things don't work

- **Tool returns empty results** — try different parameters, wider sample,
  or a different pattern. Not all spheres have the data shape these scans expect.
- **Tool errors** — check pattern_id and version, verify sphere is open.
  An unknown parameter name is rejected; the error suggests the closest
  declared name when there is one ("did you mean 'top_n'?") — fix the
  name instead of dropping the argument.
  If the error persists, report it rather than retrying in a loop.
- **No anomalies found** — not every sphere has every anomaly type.
  Report "no signal detected for this scan type" as a valid finding.
- **passive_scan returns 0 results at threshold=1** — the entity line may
  be covered by only one pattern. Cross-pattern discrepancy requires 2+ patterns.
- **find_similar_entities returns few neighbors** — small population or
  extreme outlier. Reduce `top_n` or try a different pattern.
- **dive_solid returns no temporal slices** — the pattern lacks temporal data.
  Skip trajectory shape analysis and note it in the report.

---

## Skill delegation

| Need | Skill |
|---|---|
| Root cause tracing, entity 360, hypothesis testing | gds-investigator |
| Event rates, Simpson's, temporal bursts, drift recipes | gds-detective |
| Drift interpretation, regime change handling | gds-monitor |
| Orientation, profiling, clustering | gds-explorer |
| Single-call detection of all 4 scan types | Use `detect_cross_pattern_discrepancy`, `detect_neighbor_contamination` (inverted search), `detect_trajectory_anomaly` (full temporal scan), `detect_segment_shift` MCP tools directly |
| Multi-resolution / per-dim FDR depth | Full cheatsheet in gds-detective ("Multi-resolution FDR" + "FDR axis selection") |
