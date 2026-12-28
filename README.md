# AI Status App

A lightweight FastAPI service for reporting application health and version information. It is intended as a small DevOps example project for local development, testing, container workflows, and CI/CD exercises.

## Features

- FastAPI application with automatic interactive API documentation
- Health check endpoint for monitoring
- Application version endpoint
- Root endpoint for a simple connectivity check
- Automated tests using pytest and FastAPI TestClient
- Pinned Python dependencies

## Requirements

- Python 3.11 or newer
- Windows, macOS, or Linux

## Project Structure

```text
ai-status-app/
├── app/
│   ├── __init__.py
│   └── main.py
├── tests/
│   ├── __init__.py
│   ├── test_main.py
│   └── test_version.py
├── .gitignore
├── AGENTS.md
├── README.md
└── requirements.txt
```

## Setup

### 1. Create a virtual environment

Windows (PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Run the Application

Start the development server from the project root:

```powershell
python -m uvicorn app.main:app --reload
```

The server is normally available at:

- API: http://127.0.0.1:8000

To listen on all network interfaces:

```powershell
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000
```

## API Endpoints

| Method | Path | Description | Example response |
| --- | --- | --- | --- |
| `GET` | `/` | Basic service greeting | `{"message":"Hello from my DevOps project"}` |
| `GET` | `/health` | Reports service health | `{"status":"ok"}` |
| `GET` | `/version` | Reports the application version | `{"version":"0.1.0"}` |

Example requests:

```powershell
Invoke-RestMethod http://127.0.0.1:8000/
Invoke-RestMethod http://127.0.0.1:8000/health
Invoke-RestMethod http://127.0.0.1:8000/version
```

## Tests

Run the complete test suite from the project root:

```powershell
python -m pytest -q
```

The tests verify that the health endpoint returns HTTP 200 with the expected status and that the version endpoint returns HTTP 200 with the expected application version.

## Dependencies

- FastAPI: web framework
- Uvicorn: ASGI server
- HTTPX: HTTP client support
- pytest: test runner

Dependency versions are pinned in `requirements.txt` to keep builds reproducible.

## Environment and Generated Files

The repository ignores local virtual environments, Python cache directories, pytest cache, environment files, and VS Code settings:

```text
.venv/
__pycache__/
.pytest_cache/
.env
.vscode/
```

Do not commit secrets or credentials. Keep local configuration in `.env` or your deployment platform's secret store.

## Development Notes

- FastAPI automatically exposes OpenAPI documentation at `/docs` and `/redoc`.
- The application entry point is `app.main:app`.
- Use the virtual environment interpreter to ensure pytest and Uvicorn use the repository dependencies.

## Git Workflow

The following commands record local changes and share them with a remote repository such as GitHub.

### `git add`

`git add` selects changed or new files for the next commit. It adds the files to Git's staging area but does not create a commit or upload anything.

```powershell
git add README.md app/main.py
```

Use `git add .` to stage all changed files in the current repository. Always review staged changes before committing.

### `git commit`

`git commit` creates a local snapshot of the staged changes and records a short descriptive message. The commit is stored in the repository's history but is not yet sent to GitHub or another remote.

```powershell
git commit -m "Document Git workflow"
```

### `git push`

`git push` sends local commits to a configured remote repository and updates the corresponding remote branch. Before pushing, a remote such as `origin` must already be configured.

```powershell
git push origin main
```

A typical workflow is:

```powershell
git add .
git commit -m "Describe the change"
git push origin main
```

Check which files are staged or changed at any time with:

```powershell
git status
```

## License

Add a license file before publishing or distributing this project if reuse terms are required.