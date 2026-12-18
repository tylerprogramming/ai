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

- Modify `src/deep_fried/config/agents.yaml` to define your agents
- Modify `src/deep_fried/config/tasks.yaml` to define your tasks
- Modify `src/deep_fried/crew.py` to add your own logic, tools and specific args
- Modify `src/deep_fried/main.py` to add custom inputs for your agents and tasks

## Running the Project

To kickstart your crew of AI agents and begin task execution, run this from the root folder of your project:

```bash
crewai run
```

This command initializes the deep_fried Crew, assembling the agents and assigning them tasks as defined in your configuration.

This example, unmodified, will run the create a `report.md` file with the output of a research on LLMs in the root folder.

## Understanding Your Crew

The deep_fried Crew is composed of multiple AI agents, each with unique roles, goals, and tools. These agents collaborate on a series of tasks, defined in `config/tasks.yaml`, leveraging their collective skills to achieve complex objectives. The `config/agents.yaml` file outlines the capabilities and configurations of each agent in your crew.

## Support

For support, questions, or feedback regarding the {{crew_name}} Crew or crewAI.

- Visit our [documentation](https://docs.crewai.com)
- Reach out to us through our [GitHub repository](https://github.com/joaomdmoura/crewai)
- [Join our Discord](https://discord.com/invite/X4JWnZnxPb)
- [Chat with our docs](https://chatg.pt/DWjSBZn)

Let's create wonders together with the power and simplicity of crewAI.
