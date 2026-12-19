# movieflow

The CrewAI Flow behind the Movie Recommendation backend. The Flask API in `../app.py` imports `kickoff()` from `src/movieflow/main.py` and passes it the uploaded image or the text query sent to `POST /api/recommendations`.

## Installation

Ensure you have Python >=3.10 <=3.13 installed on your system. This project uses [UV](https://docs.astral.sh/uv/) for dependency management and package handling, offering a seamless setup and execution experience.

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

**Add your `OPENAI_API_KEY` into the `.env` file**

## Running the Project

This flow is not run on its own with `crewai run`: the Flask API in `backend/` imports
`kickoff()` and passes it the uploaded image or text query. From the `backend` folder run:

```bash
python app.py
```

See `../README.md` for the full setup (Weaviate, dataset, frontend).

## What the flow does

`MovieFlow` has one step, `recommend_movies`, that searches the local Weaviate `MovieMM` collection:

- **Text query:** BM25 keyword search (`../weaviate_search.py`).
- **Uploaded image:** CLIP `near_image` search against the movie posters (`../weaviate_image_search.py`).

It returns the top 5 movies with title, year, rating, overview and the poster as a data URL. If the request has neither a query nor an image, `kickoff()` returns `None` and the API answers 400.

## Files

- `src/movieflow/main.py`: `MovieState`, `MovieFlow` and `kickoff(request_files, request_form)`.
- `pyproject.toml`: `crewai[tools]>=1.15,<2` and `weaviate-client>=4.23,<5`.
- `src/movieflow/crews/poem_crew/` and `src/movieflow/tools/custom_tool.py`: unused CrewAI template scaffolding. Nothing imports them.
