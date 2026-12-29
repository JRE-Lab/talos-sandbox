# TALOS Sandbox

An interactive browser demo that walks through how [TALOS](https://github.com/JRE-Lab/TALOS) plans, checks and rolls back a software update.

![The Critic rejects a plan that would take down both servers in a pair](docs/images/critic-blocks-plan.png)

## What is real and what is not

| Part | Status |
|---|---|
| Fleet of three Windows servers | Simulated in memory |
| The six scenarios | Scripted by hand to show one idea each. They are not recordings of AI runs |
| Health checks and the audit chain | Real code, run and tested here |
| Live mode (off by default) | Calls a real OpenAI model through a reference adapter in this repo. It is separate from the TALOS agents |

The version that manages Windows machines over WinRM is in the [TALOS](https://github.com/JRE-Lab/TALOS) repo.

## Why it matters

Letting an AI agent change production servers is risky. The demo shows the controls that make it safer: a second agent that can reject a plan, fixed health limits that the AI cannot override, automatic rollback, and a log that shows when a past entry was edited.

## Scenarios

| Scenario | What to look for |
|---|---|
| Clean rollout | One test server first, then the rest, with every check passing |
| Block the bad plan | The Critic rejects a plan that updates both servers in a pair at once |
| Catch the regression | A bad build fails its checks on the test server and is rolled back |
| Escape to ring | The fault appears only after wider release, so the group is rolled back |
| Regression and auto-heal | After rollback, a diagnosis step picks a fixed build |
| Verify the audit | Change one log entry and the chain check fails at that entry |

![The fleet healthy on the fixed build after an automatic rollback](docs/images/auto-heal.png)

## Run it

You need Python 3.12 or newer. No API key is needed.

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app
```

Open http://localhost:8000 and pick a scenario.

Run the tests:

```bash
pytest -q
```

## How it works

- `app/main.py` is a FastAPI server for the page, the scenarios and the audit check.
- `replays/*.json` holds the scripted events. The browser plays them back.
- `tools/sim_backend.py` simulates the servers, and `tools/gates.py` applies the health limits.
- `app/live.py` limits optional live mode by budget, rate, input length and one run at a time.

More detail: [specification](docs/SPEC.md) and [deployment guide](docs/DEPLOY.md).

## Status

A finished demo. The 81 tests cover the simulator, the health limits, the scenario files and the audit chain. Live mode has not been re-tested for this release, and the Docker setup has not been tested recently.

Designed, directed and tested by James Elliott, built with AI coding tools.

## License

No open source license has been chosen yet, so all rights are reserved.
