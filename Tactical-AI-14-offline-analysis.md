# Offline Analysis

Python tools live under `tools/tactical-ai`.

Implemented skeletons:

- `summarize_match.py`
- `export_logs.py`
- `compare_matches.py`
- `mission_success_report.py`
- `unit_loss_report.py`
- `support_power_value.py`
- `retreat_effectiveness.py`
- `map_heatmap.py`
- `generate_aar_prompt.py`
- `map_annotation_report.py`
- `adaptive_trainer.py`
- `run_skirmish_benchmark.py`

These tools parse OpenRA debug logs containing `TacticalAI` events. `export_logs.py` can also populate a simple SQLite `events` table:

```sh
python3 tools/tactical-ai/export_logs.py openra.log tactical.jsonl --sqlite tactical.sqlite
python3 tools/tactical-ai/generate_aar_prompt.py openra.log
python3 tools/tactical-ai/adaptive_trainer.py --backend auto --directory tactical-ai-training --player Multi0
python3 tools/tactical-ai/run_skirmish_benchmark.py --dry-run --map 5cf5305b4be09af11bf060636b06c3974edc118b
```

External model calls are not part of the Tactical AI runtime. The analysis tools
stay offline/log-driven and do not issue gameplay orders.

`run_skirmish_benchmark.py` is the production smoke/evaluation runner. It can
launch direct skirmish matches for bounded durations, terminate them cleanly,
scan OpenRA exception logs produced during the run, and emit both JSON and
Markdown summaries. Use `--dry-run` in CI-style checks where launching the game
is not desired.
