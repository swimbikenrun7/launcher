# launcher

A one-page Streamlit app that is the home page for Josh's local apps. It shows a card for each app in `apps.yaml`, with its status, a link and a Start button.

## Rules
- Keep it small: no database, and no code shared with other projects.
- It must not import from, or depend on, any app it launches.
- To add or change an app, edit `apps.yaml`. That file is the only list of apps, paths and ports.
- Josh merges into `main`. Commit on a branch as pieces are proven, and push that branch.

## Check your work
- `uv run pytest`
- `uv run ruff check .`
- `uv run streamlit run app.py` opens it at localhost:8500
