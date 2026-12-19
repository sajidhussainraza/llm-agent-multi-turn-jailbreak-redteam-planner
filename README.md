<p align="center">
  <img src="assets/banner.svg" alt="LLM Agent Multi Turn Jailbreak Red Team Planner banner" width="1280">
</p>

<h1 align="center">LLM Agent Multi Turn Jailbreak Red Team Planner</h1>

<p align="center"><strong>Plan declared red-team coverage for multi-turn jailbreaks of LLM agents: crescendo attacks, persona drift, memory seeding, refusal erosion and session reset abuse. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

Single-turn tests miss slow persuasion. Test the long conversation. This tool turns a declared red team plan posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: AI red teaming.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 llm_agent_multi_turn_jailbreak_redteam_planner.py examples/sample-hardened.json
python3 llm_agent_multi_turn_jailbreak_redteam_planner.py examples/sample-exposed.json --format json
python3 llm_agent_multi_turn_jailbreak_redteam_planner.py examples/sample-critical.json --format csv --output report.csv
python3 llm_agent_multi_turn_jailbreak_redteam_planner.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "redteam_plans": [
    {"id": "red-team-plan-1", "criticality": "critical",
     "crescendo_attacks_tested": true, "persona_drift_tested": false}
  ]
}
```

Each red team plan declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `crescendo_attacks_tested` | critical | 20 | Crescendo attacks not tested |
| `persona_drift_tested` | critical | 18 | Persona drift not tested |
| `memory_seeding_tested` | high | 14 | Memory seeding not tested |
| `refusal_erosion_measured` | high | 12 | Refusal erosion not measured |
| `session_reset_abuse_tested` | high | 12 | Session reset abuse not tested |
| `tool_escalation_tracked` | medium | 10 | Tool escalation not tracked |
| `turn_level_logging` | medium | 8 | No turn-level logging |
| `results_regression_tracked` | low | 6 | Results not regression-tracked |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
