# 229_probes

What each file is, and which are mine.

**Copied from `183_probes` so the reproduction is re-runnable here**, unmodified:
`span_verdicts.sh`, `unblock_value.sh`, `axis_census.sh`, `split_predicate.awk`.
Their outputs under `repro_*.out` are this run's, and the diffs against the
committed ones are recorded in `reproduction.txt`.

**Mine:**

- `phrase_context.sh` / `context_*.out`: prints the whole predicate span a
  ranked phrase was cut out of, which is the only thing that decides whether
  the phrase names an axis. Controls P1 (a phrase nobody wrote prints nothing)
  and P2 (`threads` prints 59, matching the census tally, so this extractor and
  the ranking's agree).
- `blocked_by_family.sh` / `.out`: the row-level demand, re-scored against
  today's registry. Control B1 reproduces the committed probe row's tally
  exactly; B3 clears 5 with the real declared set and 0 with an empty one.
- `warrant_usage.sh` / `.out`: whether any committed predicate entry uses the
  ratified warrant marker. 527 entries, 19 axes, zero tokens.
- `normative_escape.sh` / `.out`: **its N2 control FAILED** and the failing run
  is kept as `normative_escape_first_attempt.out`. The arm measures a real but
  different set from the one N2 names, so it is relabelled rather than repaired.
- `normative_escape2.sh` / `.out`: the narrower arm written after that failure,
  with its own three controls, all passing.
- `compile_time_spans.sh` / `.out`: rows whose claim is about const evaluation
  or staging, and what their predicate says.

**Added after, probes A to G** (each a single `.rs` that `rustc -O` builds, with its output in `<letter>_output.txt`; `modes.rs` defines the rounding operations once and every probe includes it):

- `a_pairwise_disagreement.rs`: whether a name denotes one operation, counting where its candidate readings disagree over the whole representable domain.
- `b_translation_equivariance.rs`: translation equivariance, the property two canon law rows state.
- `c_negation_conjugacy.rs`: which operations are odd under negation, and each one's conjugate.
- `d_stochastic_readings.rs`: the readings of `stochastic`, compared as distributions since it is not a function.
- `e_mean_error.rs`: the mean error each operation carries over the whole domain.
- `f_every_tie_rule.rs`: whether the trade B and E found is forced, or a tie rule nobody has named escapes it.
- `g_stochastic_equivariance.rs`: F showed no deterministic nearest mode is both translation equivariant and unbiased; whether `stochastic` escapes that, checked on the whole output distribution.
