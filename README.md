# JellyShelf

JellyShelf automatically organizes Jellyfin media into synchronized genre collections.

## Planned features

- Connect to Jellyfin through its HTTP API
- Read movie and television metadata
- Create configured genre collections
- Add and remove collection members automatically
- Run on a configurable schedule
- Deploy through Docker Compose

## Development setup

Clone the repository and create a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -e ".[dev]"

python -m jellyshelf
pytest
ruff check .
cp config/config.example.yml config/config.yml
