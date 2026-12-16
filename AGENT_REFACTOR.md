# Taking ownership of a legacy codebase as an agent

**Design for the next agent with no conversation history.** Given one failure record and the matching source revision, it should be able to find the first wrong decision, its owner and the smallest useful test. Changing a rule should mean changing one authority, not finding every place that remembers it.

An agent has limited working context and may start a task without the history behind a design. Optimize for what it must read together to make a correct change. A short file that requires chasing ten other files can be harder to maintain than a longer, self-contained decision path.

## Before moving code

1. **Define success in observable terms.** Name the required outcome, invariants, unacceptable failures and independent acceptance test. Separate hard constraints from preferences. Identify the actual entry point, enabled variants, callers and configuration. A documented path may not be the one users run.
2. **Recover knowledge before recreating it.** Trace one real success and one adverse case from input to final effect. Search tests, history, incident records and related implementations by failure family as well as symptom. Keep the mechanism, conditions and cheapest counterexample. Historical output is evidence, not automatically the specification.
3. **Map decisions, not directories.** For each choice record `owner → facts and units → alternatives → guard and tie-break → effect → next observation or stop`. Trace backward from the result too. Look for policy in defaults, argument parsing, conversions, callbacks, error handlers and retries. If two places can independently change the same outcome, ownership is split.
4. **Pick the first change by what it teaches or unlocks.** Prefer a small real case that separates competing explanations or makes every later test cheaper. Write down what you expect to change, what must not change and what result would prove you wrong.

## Make the decision path readable in one sitting

| Responsibility | Owns | Must not do |
|---|---|---|
| Policy | Alternatives, defaults, order, ties, recovery and stop conditions | Hide choices in helpers or rely on call order for meaning |
| Operation contract | Typed inputs, outputs, units, effects, lifetimes and completion | Leave dependencies or side effects implicit |
| Safety checks | Whether a proposed action is legal and resources are available | Silently change the proposal to make it fit |
| Estimator | Cost and uncertainty of the described work | Invent a missing rate or choose a different sequence |
| Executor | Perform the approved action and report what happened | Pick a fallback, repeat completed work or publish a failed result |
| Independent check | Whether the result meets the original requirement | Treat internal agreement as proof of correctness |

These are responsibilities, not a prescription for six modules. **Keep choices together; keep mechanics beside the operation.** Use one searchable name per concept. Show who produces each value, who consumes it and when it becomes valid. Derive dependency views from the actual program. Avoid a second implementation maintained only for diagrams, estimates or replay.

Size the reading budget by the complete decision path, including hidden defaults and helpers. Split out arithmetic, serialization and other mechanics that do not choose the next step. Do not hide complexity behind indirection, compressed formatting or an abstraction with only hypothetical users.

## Migrate one working path at a time

- Sketch the entire flow, then carry one real input through the new path to a verified result. Reuse proven operations without inheriting obsolete orchestration. Avoid building an empty framework or perfecting an isolated special case first.
- Change one assumption at a time: input representation, batch boundary, available capacity, ordering or interruption. Pair every success with a counterexample. Fix the rule that generated the defect, not the particular input. Share implementations only where meaning, ordering and lifetime requirements agree.
- Make runtime changes explicit: `observed fact → policy decision → checked next step or refusal`. Preserve valid completed work. Invalidate from the first changed dependency. A retry must gain evidence, narrow the choices or stop. Cache reusable facts with their validity conditions, not yesterday's winner.
- Move callers to the verified default. Remove the displaced route, switches and stale instructions. Keep independent reference checks outside the normal execution path. A replacement that only runs in a test harness has not completed migration.

**Example: a record importer.** The plan says to read three batches. A helper drops the short final batch, and a retry writes the first batch twice. A successful return code proves little. Put batch boundaries in one definition, distinguish submitted from committed records, and resume from the last verified commit. Test an interruption immediately before and after a commit. Independently compare the requested record identities and values with the destination: a duplicate can hide an omission in a row count.

## Establish agreement before tuning performance

First compare what was selected, what was estimated and what actually ran: inputs, branches, counts, ordering, resource lifetimes, checks and retries. Fix discrepancies at the first producer. Never adjust a timing coefficient to disguise an extra pass. On small cases, enumerate legal alternatives independently to catch options omitted by both the planner and the executor.

Then separate exact counts, safety bounds, measured durations, conditional work and unknowns. Match measurements to the actual operating conditions. Count overlapping work once. A minimum-time estimate includes only mandatory work with supported timing. Never rank by that subtotal: it rewards the least measured option.

For a close choice, set aside only work genuinely identical on both paths. Test the remaining terms that could reverse the order. Track wrong choices and the time lost to the best measured legal alternative, not just error in total duration. Less work, a lower estimate and a faster user-visible result are different claims.

## Keep the feedback loop short

- **Observe:** record consequential decisions, not every inner operation. Include a stable identifier, sequence, time, triggering fact, chosen option, nearest alternative, decisive reason and observed effect. Preserve the first failure. Bound diagnostic storage across versions.
- **Orient:** find the earliest divergence. Was the input wrong, an alternative absent, a guard incorrect, the ranking wrong, execution different, or the result invalid? Mark missing evidence unknown. Do not infer the cause from the last error.
- **Decide:** use saved facts for a decision, captured boundary inputs for one operation and a real end-to-end run for interactions or user-visible performance. Exercise boundary values on both sides, missing evidence, corruption and rollback. A replay proves only its scope.
- **Act:** patch the owner. Run the discriminating test and affected callers, then check the real default. Stop known-bad runs unless a separate question still needs them. Keep the smallest example that catches the defect class. If a local fix routinely requires a full run, improve the test boundary.

## Hand off without relying on memory

Keep one short authoritative contract, an index of owners and links to evidence. Archive superseded plans. At handoff, mechanically compare decision identifiers and revisions across code, estimates and documentation. Separately check for unregistered branches and side effects: matching labels cannot detect a shared omission. Keep heavy audits off the routine edit loop.

Leave a compact record rather than a transcript:

```text
Revision and inputs | invariant | first divergent decision and owner | smallest reproducer
Prediction vs observation | independent check | proved scope | remaining uncertainty
Next separating test | callers migrated | obsolete path removed | stop or rollback condition
```

**Exit test:** without author hints, can a fresh agent predict the next decision, explain why another option lost, describe what changes at a boundary, locate the one rule to patch and verify its impact? If not, remove the hidden dependency or duplicate authority before adding more features.
