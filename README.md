# Deep Research Agent

An asynchronous multi-agent research assistant that:
- plans web searches from a user query,
- runs parallel web searches,
- writes a detailed markdown report,
- optionally emails the report as HTML,
- and exposes everything through a simple Gradio UI.

## Project Structure

- `deep_research.py` - Gradio entrypoint and UI
- `research_manager.py` - Orchestration logic (plan, search, write, email)
- `planner_agent.py` - Creates a structured search plan
- `search_agent.py` - Performs web search and summarizes results
- `writer_agent.py` - Writes the final long-form report
- `email_agent.py` - Sends report by email using SendGrid

## Requirements

- Python 3.10+
- OpenAI account/API access
- SendGrid account/API key (only needed if emailing reports)

## Setup

1. Clone the repository.
2. Create and activate a virtual environment.
3. Install dependencies.
4. Configure environment variables.
5. Run the app.

### Install Dependencies

```bash
pip install openai-agents gradio python-dotenv sendgrid pydantic
```

### Environment Variables

Create a `.env` file in the project root. You can start from `.env.example`.

Required for core app:
- `OPENAI_API_KEY`

Required only for email sending:
- `SENDGRID_API_KEY`

Recommended for email customization:
- `SENDGRID_FROM_EMAIL` (must be a verified sender in SendGrid)
- `SENDGRID_TO_EMAIL`

## Run

```bash
python deep_research.py
```

This launches a local Gradio interface in your browser.

## Suggested `.env` Example

```env
OPENAI_API_KEY=your_openai_api_key
SENDGRID_API_KEY=your_sendgrid_api_key
SENDGRID_FROM_EMAIL=verified_sender@example.com
SENDGRID_TO_EMAIL=recipient@example.com
```

## Push To GitHub

```bash
git init
git add .
git commit -m "Initial commit: deep research agent"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo-name>.git
git push -u origin main
```

## Notes

- `email_agent.py` will use default sender/recipient values if env values are not set.
- Keep `.env` out of git (add it to `.gitignore`).
