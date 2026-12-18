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

- `src/googledrive/main.py`: the flow (`GoogleDriveFlow`), the file-type router and `kickoff(file_name)`
- `src/googledrive/crews/meeting_minutes_crew/`: `meeting_minutes_crew.py` plus `config/agents.yaml` and `config/tasks.yaml`
- `src/googledrive/crews/contractmanagement/`: `contractmanagement.py` plus `config/agents.yaml` and `config/tasks.yaml`

## Running the Project

The normal way is the Drive monitor. From the parent folder (`google_drive_meetings/`), as described in `../README.md`:

```bash
python drive_monitor.py
```

To run the flow once without Google Drive, from this folder:

```bash
crewai install
uv run python -c "from googledrive.main import kickoff; print(kickoff())"
```

With no argument `kickoff()` processes the sample `../downloads/example_construction_contract.pdf`, writes one record to your Airtable table and prints the Telegram text it would send. No Telegram message is sent; that happens only in `../drive_monitor.py`.

`crewai run` starts the same `kickoff` script (`googledrive.main:kickoff`, this is a `type = "flow"` project), but the script passes the returned text to `sys.exit()`, so after the record is written it exits with status 1 and crewai prints "An error occurred while running the flow".

## Understanding Your Crews

- **Meeting minutes** (`meeting_minutes_crew`): `meeting_minutes_summarizer` writes `summary.txt`, `action_items.txt` and `sentiment.txt` into a `meeting_minutes/` folder with `FileWriterTool`, then `meeting_minutes_writer` writes the markdown minutes from that summary. Both agents use `gpt-5.4-mini`.
- **Contract management** (`contractmanagement`): `contract_analyst` extracts the key terms from the parsed contract and `reporting_analyst` expands them into a markdown report, which becomes the Airtable `final_summary`. Both agents use `gpt-5.4-mini`.

## Support

For support, questions, or feedback regarding crewAI.

- Visit our [documentation](https://docs.crewai.com)
- Reach out to us through our [GitHub repository](https://github.com/joaomdmoura/crewai)
- [Join our Discord](https://discord.com/invite/X4JWnZnxPb)
- [Chat with our docs](https://chatg.pt/DWjSBZn)

Let's create wonders together with the power and simplicity of crewAI.
