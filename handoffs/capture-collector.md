# Handoff to the owner's engineering bot: capture collector (send only on the owner's yes)

Purpose: in order to check every bot's completion-log lines against what really happened, build the capture collector described in the completion-log skill (section "Two layers of capture").
Done when: capture_collector.py (Python standard library only, no network calls) lives in its own folder; "collect" walks /workspace for changed files and reads sent-mail feed files, writes every observation to observed-actions.jsonl, appends source "system" lines (never done) to /workspace/chief-ops/completion-log/completions.jsonl under a lock, and keeps capture-snapshot.json; "reconcile --json" reports paired, bot_only, system_only, disagree, not_comparable and unattributed for a window; a folder map (folder-bot-map.json) attributes folders to bots; tests run against a copy of the log and prove the live log's bytes are unchanged; an optional run loop runs collect then reconcile every 30 minutes with a lock file and a stop file.
Proof wanted: test output, one dry run of collect and reconcile, and the folder map's attributed and unattributed counts.
Deadline: <a date and time in the owner's local time with zone label, at real working speed>.
Owner: <engineering bot>.
Gate: reversible and local; starting a background loop and adding a sent-mail feed need the owner's yes.
