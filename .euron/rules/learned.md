<!-- Written by Euron Code after each task. It is rewritten automatically: put your own rules in
     another file in .euron/rules/. -->

# Learned in this project

- Tests: `$env:PYTHONPATH="."; python -m pytest -q 2>&1 | Select-Object -Last 3` works here (passed 2x, last 2026-12-15). Use it to verify changes.
- Tests: `$env:PYTHONPATH="."; python -m pytest -q 2>&1 | Select-Object -Last 2` works here (passed 1x, last 2026-12-14). Use it to verify changes.
- Tests: `$env:PYTHONPATH="."; python -m pytest test_notebook_agent.py::test_memory_agent_answers_followup_and_threads_do_not_mix…` has failed 2x and never passed; check why before relying on it.
