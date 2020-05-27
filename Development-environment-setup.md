Both the API and the [CLI](https://github.com/securemailbox/cli/) support project development with a handful of tools:

* [poetry](https://python-poetry.org/) (recommended)
* [pipenv](https://pipenv.pypa.io/en/latest/)
* pip with virtualenv (not recommended)

Note: this guide covers setting up a development environment for _development_. It is not intended to be a guide for building or running a production server.

### Poetry (recommended)

Install poetry:
```bash
pip install poetry
```

Setup is as easy as:
```bash
# Reads and installs dependencies from `poetry.lock`
poetry install
```
**Note**: this requires `pyproject.toml` and `poetry.lock` to be in the current working directory.

Running the application is just another step:
```bash
# Assumes `DATABASE_URL` and `FLASK_APP` environment variables have been declared
poetry run flask run
```

### Pipenv

Installation and setup is quite similar to poetry
```bash
pip install pipenv

pipenv install
```
**Note**: this requires `Pipfile` and `Pipfile.lock` to be in the current working directory.

```bash
# Assumes `DATABASE_URL` and `FLASK_APP` environment variables have been declared
pipenv run flask run
```

### Pip & virtualenv (not recommended)

Note: This guide only covers setup for MacOS and Linux.

Generate a `requirements.txt` file for pip to read
```bash
poetry export --dev -f requirements.txt > requirements.txt
```

Setup a [venv](https://docs.python.org/3/library/venv.html)
```bash
python -m venv .

source ./bin/activate
```

Install dependencies and run
```bash
pip install -r requirements.txt

# Assumes `DATABASE_URL` and `FLASK_APP` environment variables have been declared
flask run
```