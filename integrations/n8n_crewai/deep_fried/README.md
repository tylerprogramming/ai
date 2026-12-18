# deep_fried Flow

This is the CrewAI Flow behind the n8n + CrewAI example in the parent folder. `../app.py` (a small Flask API that n8n calls) imports `kickoff(data)` from `src/deep_fried/main.py` for every customer-feedback request. The flow appends the request to `log.txt`, then one agent writes a funny, light-hearted reply email and a second agent checks it. Setup for the whole project, including the n8n node, is in [`../README.md`](../README.md).

## Installation

Ensure you have Python >=3.10 <3.14 installed on your system (the range in `pyproject.toml`). This project uses [UV](https://docs.astral.sh/uv/) for dependency management and package handling, offering a seamless setup and execution experience.

First, if you haven't already, install uv:

```bash
pip install uv
```

Next, navigate to your project directory and install the dependencies:

(Optional) Lock the dependencies and install them by using the CLI command:
```bash
crewai install
```

### Customizing

**Add your `OPENAI_API_KEY` to a `.env` file.** Both agents run on `gpt-5.4-mini`. When the flow runs inside `../app.py`, the `.env` in `n8n_crewai/` described in `../README.md` is used (it also holds `N8N_SHARED_SECRET`). For a run from this folder, a `.env` here works too; `.gitignore` already excludes it.

- `src/deep_fried/main.py`: the flow (`DeepFriedFlow`), its state (the feedback fields n8n sends), the sample feedback and `kickoff(data=None)`
- `src/deep_fried/crews/deep_fried_crew/`: `deep_fried_crew.py` plus `config/agents.yaml` and `config/tasks.yaml`

## Running the Project

The normal way is through n8n: start `python app.py` in the parent folder and point the n8n HTTP Request node at it, as described in `../README.md`.

To run the flow once with the sample feedback in `main.py` (no n8n, no Flask), from this folder:

```bash
crewai install
uv run python -c "from deep_fried.main import kickoff; print(kickoff())"
```

It appends the feedback to `log.txt` in the current folder and prints the reply email.

`crewai run` starts the same `kickoff` script (`deep_fried.main:kickoff`, this is a `type = "flow"` project), but the script passes the returned reply to `sys.exit()`, so after the reply is generated it exits with status 1 and crewai prints "An error occurred while running the flow".

## Understanding Your Crew

The `DeepFriedResponseCrew` runs two tasks in order: `response_generator` writes a funny, light-hearted reply from `arrival_rating`, `comments`, `feedback`, `overall` and `timestamp`, and `response_checker` checks that it is both. Both agents use `gpt-5.4-mini` (`config/agents.yaml`).

## Support

For support, questions, or feedback regarding crewAI.

- Visit our [documentation](https://docs.crewai.com)
- Reach out to us through our [GitHub repository](https://github.com/joaomdmoura/crewai)
- [Join our Discord](https://discord.com/invite/X4JWnZnxPb)
- [Chat with our docs](https://chatg.pt/DWjSBZn)

Let's create wonders together with the power and simplicity of crewAI.
