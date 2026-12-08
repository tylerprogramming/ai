# Day04 Crew

> **Note:** Updated for CrewAI 1.15; the code may differ slightly from the video.

Welcome to the Day04 Crew project, powered by [crewAI](https://crewai.com). This project demonstrates how to set up a multi-agent AI system for automated news analysis and report generation.

## Project Overview

The Day04 Crew project focuses on creating an automated workflow for analyzing news articles and generating comprehensive reports. It utilizes multiple AI agents, each with specific roles and responsibilities, to collaborate on tasks related to news gathering, analysis, and report writing.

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

The main components of the Day04 Crew project are located in the `src/day_04` directory:

- `config/agents.yaml`: Defines the AI agents and their roles.
- `config/tasks.yaml`: Specifies the tasks to be performed by the agents.
- `crew.py`: Sets up the CrewAI workflow and integrates agents and tasks.
- `main.py`: The entry point of the application, orchestrating the entire process.
- `tools/custom_tool.py`: Defines `CustomSerperDevTool`, which searches Serper's news endpoint for the past day (needs `SERPER_API_KEY`). The researcher agent pairs it with `ScrapeWebsiteTool` from `crewai_tools`.

## Running the Project

To start the news analysis and report generation process, run this command from the root folder of your project:

```bash
poetry run python src/day_04/main.py
```

This command initializes the Day04 Crew, assembling the agents and assigning them tasks as defined in your configuration.

## Understanding Your Crew

The Day04 Crew has two AI agents, defined in `config/agents.yaml`:

1. Researcher (`researcher`): searches the past day's news on the topic with `CustomSerperDevTool` and can open articles with `ScrapeWebsiteTool`.
2. Reporting Analyst (`reporting_analyst`): turns the research into a detailed markdown report with each article's title, summary, URL and image.

They run sequentially through the two tasks in `config/tasks.yaml` (`research_task`, then `reporting_task`). The topic is set in `main.py` (`'ai agents'`).

## Output

The project generates a `report.md` file in the folder you run it from, containing the final news analysis report produced by the AI agents.

## Support

For support, questions, or feedback regarding the Day04 Crew or crewAI:
- Visit our [documentation](https://docs.crewai.com)
- Reach out to us through our [GitHub repository](https://github.com/joaomdmoura/crewai)
- [Join our Discord](https://discord.com/invite/X4JWnZnxPb)
- [Chat with our docs](https://chatg.pt/DWjSBZn)

Explore the power of automated news analysis with crewAI!
