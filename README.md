# Doclify

An AI-powered **CLI tool** that automatically generates, updates, and manages your project's README and codebase documentation. Doclify scans your project files, generates intelligent summaries using an LLM (via Groq), and compiles them into a comprehensive, professional README.

## Features

- Scans your project respecting `.gitignore` rules
- Generates AI-powered summaries for each source file
- Compiles a full professional README from per-file summaries
- Safely backs up existing `README.md` → `README-prev.md` before overwriting
- Caches file summaries in `.doclify/` to avoid redundant API calls
- `update` command for regenerating docs for specific files or from cache
- `models` command to list all available Groq models in real time
- Configurable via `doclify.yaml` (model, provider, included/excluded files)

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| Click | CLI framework |
| Groq API | LLM inference for summarization |
| Rich | Terminal output formatting |
| PyYAML | Config file parsing |
| pathspec | `.gitignore`-aware file scanning |

## Project Structure

```
llm-doclify-cli-for-docs/
├── doclify/
│   ├── components/
│   │   ├── init.py         # Project initialization & doclify.yaml creation
│   │   ├── run.py          # Full documentation generation pipeline
│   │   ├── update.py       # Incremental update for specific files
│   │   ├── config.py       # Config update helpers
│   │   └── models.py       # List available Groq models
│   ├── config/constants.py # Default config values
│   ├── pipelines/supervisor.py  # CLI entry point (Click commands)
│   ├── prompts/
│   │   ├── batch_summary.txt    # Prompt for per-file summaries
│   │   └── final_summary.txt    # Prompt for compiling the README
│   ├── schema/schema.py    # Config schema definition
│   └── utils/              # File scanning, extraction, LLM, README utilities
├── main.py                 # Direct runner
└── pyproject.toml          # Package metadata & CLI entry point
```

## Getting Started

### Prerequisites

- Python 3.10+
- A [Groq API key](https://console.groq.com/)

### Installation

```bash
git clone https://github.com/smunir25/llm-doclify-cli-for-docs.git
cd llm-doclify-cli-for-docs
pip install -e .
```

Or install directly:

```bash
pip install doclify
```

Create a `.env` file in your project root:

```env
GROQ_API_KEY=your_groq_api_key
```

## Usage

### Initialize a project

```bash
doclify init
```

Scans the current directory, creates `.doclify/` cache folder, and generates `doclify.yaml`.

### Generate documentation

```bash
doclify run
```

Reads `doclify.yaml`, summarizes all included files, and writes `README.md`.

### Update docs for a specific file

```bash
doclify update src/utils.py
```

Pass `.` to regenerate README from existing cache without new API calls:

```bash
doclify update .
```

### Set default model

```bash
doclify set default llama-3.3-70b-versatile
```

### List available models

```bash
doclify models
```

### Override model at runtime

```bash
doclify run --model llama-3.3-70b-versatile --provider groq
```

## License

This project is licensed under the GNU Affero General Public License. See [LICENSE](LICENSE) for details.
