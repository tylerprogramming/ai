# Day05 Crew

> **Note:** Updated for CrewAI 1.15; the code may differ slightly from the video.

Welcome to the Day05 Crew project, powered by [crewAI](https://crewai.com). This project demonstrates how to set up a multi-agent AI system that researches the latest news on a topic and writes a report, then wraps that crew in a CrewAI Flow.

## Project Overview

The Day05 Crew reuses the Day 4 news crew (a researcher and a reporting analyst) and adds `MyFlow.py`, a Flow that chooses a trending AI topic with an LLM call, runs the crew on it, saves the report and asks the LLM for the single most important story.

## Installation

Ensure you have Python >=3.10 <3.14 installed on your system. This project uses [Poetry](https://python-poetry.org/) for dependency management.

First, if you haven't already, install Poetry:

```bash
pip install -U "poetry>=2.0"   # Poetry 2.0+ reads the PEP 621 [project] table in pyproject.toml
```

Next, navigate to your project directory and install the dependencies:

```bash
poetry install
```

### Configuration

**Add your `OPENAI_API_KEY` and `SERPER_API_KEY` into the `.env` file** (see `../.env.example`)

## Project Structure

The main components of the Day05 Crew project are located in the `src/day_05` directory:

- `config/agents.yaml`: Defines the two AI agents and their roles (Researcher, Reporting Analyst).
- `config/tasks.yaml`: Specifies the tasks to be performed by the agents.
- `crew.py`: Sets up the CrewAI workflow and integrates agents and tasks.
- `main.py`: The entry point of the application, orchestrating the entire process.
- `MyFlow.py`: The Flow version: picks a trending topic, runs the crew on it, saves the report and picks the most important story.
- `tools/custom_tool.py`: Defines `CustomSerperDevTool`, which searches Serper's news endpoint for the past day (needs `SERPER_API_KEY`). The researcher agent pairs it with `ScrapeWebsiteTool` from `crewai_tools`.

## Running the Project

To run the crew on its own (topic `'meta ai'`, set in `main.py`), run this command from the root folder of your project:

```bash
poetry run python src/day_05/main.py
```

To run the Flow version (picks a trending AI topic, runs the crew, saves `news/news.md`, and renders the flow diagram `my_flow_plot.html`; CrewAI 1.15 writes it to a temporary folder, opens it in your browser and prints its path):

```bash
poetry run python src/day_05/MyFlow.py
```

This command initializes the Day05 Crew, assembling the agents and assigning them tasks as defined in your configuration.

## Understanding Your Crew

The Day05 Crew has two AI agents, defined in `config/agents.yaml`:

1. Researcher (`researcher`): searches the past day's news on the topic with `CustomSerperDevTool` and can open articles with `ScrapeWebsiteTool`.
2. Reporting Analyst (`reporting_analyst`): turns the research into a detailed markdown report with each article's title, summary, URL and image.

They run sequentially through the two tasks in `config/tasks.yaml` (`research_task`, then `reporting_task`).

## Output

`main.py` prints the crew's news report to the console; `MyFlow.py` also saves it to `news/news.md`.

## Support

For support, questions, or feedback regarding the Day05 Crew or crewAI:
- Visit our [documentation](https://docs.crewai.com)
- Reach out to us through our [GitHub repository](https://github.com/joaomdmoura/crewai)
- [Join our Discord](https://discord.com/invite/X4JWnZnxPb)
- [Chat with our docs](https://chatg.pt/DWjSBZn)

Explore the power of automated news research with crewAI!
