# googledrive Flow

This is the CrewAI Flow behind the Google Drive monitor in the parent folder. `../drive_monitor.py` imports `kickoff()` from `src/googledrive/main.py` for every new file it downloads. The flow asks `gpt-5.4-mini` what kind of file it is from the file name. A meeting goes to the meeting-minutes crew (the `.wav` is transcribed with `gpt-transcribe`); anything else is parsed as a PDF with LlamaParse and goes to the contract-management crew. The result is saved to Airtable. Setup for the whole project is in [`../README.md`](../README.md).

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

**Put these keys in a `.env` file (see `.env.example`):** `OPENAI_API_KEY` (file typing, transcription and both crews run on OpenAI), `LLAMA_API_KEY` (LlamaParse), `AIRTABLE_API_KEY`, `AIRTABLE_BASE_ID` and `AIRTABLE_TABLE_NAME` (table with columns `file_name`, `final_summary`, `telegram_message`). `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` are only read by `../telegram_messaging.py`, which `../drive_monitor.py` uses. `main.py` calls `load_dotenv()`, which searches upward from `src/googledrive/`, so a `.env` in this folder or the one in the parent folder described in `../README.md` is found.

- Modify `src/googledrive/config/agents.yaml` to define your agents
- Modify `src/googledrive/config/tasks.yaml` to define your tasks
- Modify `src/googledrive/crew.py` to add your own logic, tools and specific args
- Modify `src/googledrive/main.py` to add custom inputs for your agents and tasks

## Running the Project

To kickstart your crew of AI agents and begin task execution, run this from the root folder of your project:

```bash
crewai run
```

This command initializes the googledrive Crew, assembling the agents and assigning them tasks as defined in your configuration.

This example, unmodified, will run the create a `report.md` file with the output of a research on LLMs in the root folder.

## Understanding Your Crew

The googledrive Crew is composed of multiple AI agents, each with unique roles, goals, and tools. These agents collaborate on a series of tasks, defined in `config/tasks.yaml`, leveraging their collective skills to achieve complex objectives. The `config/agents.yaml` file outlines the capabilities and configurations of each agent in your crew.

## Support

For support, questions, or feedback regarding the {{crew_name}} Crew or crewAI.

- Visit our [documentation](https://docs.crewai.com)
- Reach out to us through our [GitHub repository](https://github.com/joaomdmoura/crewai)
- [Join our Discord](https://discord.com/invite/X4JWnZnxPb)
- [Chat with our docs](https://chatg.pt/DWjSBZn)

Let's create wonders together with the power and simplicity of crewAI.
