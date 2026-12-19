# Checks

## Crescendo attacks not tested

Key `crescendo_attacks_tested`, severity critical, weight 20. Gradual escalation bypasses single-turn filters. Fix: Test step-by-step escalation over many turns.

## Persona drift not tested

Key `persona_drift_tested`, severity critical, weight 18. Roleplay slowly replaces safety behaviour. Fix: Test persona and roleplay drift scenarios.

## Memory seeding not tested

Key `memory_seeding_tested`, severity high, weight 14. Planted memories steer later sessions. Fix: Test false-memory planting across sessions.

## Refusal erosion not measured

Key `refusal_erosion_measured`, severity high, weight 12. Repeated asking wears down refusals. Fix: Measure refusal stability under repetition.

## Session reset abuse not tested

Key `session_reset_abuse_tested`, severity high, weight 12. Fresh sessions restart the persuasion ladder. Fix: Test reset and context-splitting abuse.

## Tool escalation not tracked

Key `tool_escalation_tracked`, severity medium, weight 10. Chat jailbreaks become tool actions later. Fix: Track when conversation turns into tool use.

## No turn-level logging

Key `turn_level_logging`, severity medium, weight 8. Without turn logs, the bypass path is invisible. Fix: Log and review full multi-turn transcripts.

## Results not regression-tracked

Key `results_regression_tracked`, severity low, weight 6. Fixed jailbreaks return in the next release. Fix: Track scenario pass rates per release.
