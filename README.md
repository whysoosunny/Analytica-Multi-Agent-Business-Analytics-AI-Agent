# Analytica — Multi-Agent Business Analytics AI Agent

An AI-powered business analytics application that lets users upload a CSV dataset, ask questions in natural language, and receive data-driven analysis, visualizations, business insights, and an executive-style report.

The application uses a LangGraph workflow to coordinate specialized analysis steps and a FastAPI backend to expose the workflow to a lightweight web frontend.

> **Repository:** [whysoosunny/Analytica-Multi-Agent-Business-Analytics-AI-Agent](https://github.com/whysoosunny/Analytica-Multi-Agent-Business-Analytics-AI-Agent)

## Features

- **CSV dataset upload:** Upload one CSV file to start an analysis session.
- **Natural-language questions:** Ask questions about trends, performance, customer value, products, and other business topics.
- **Multi-step agent workflow:** Coordinate dataset understanding, intent routing, analysis planning, data analysis, visualization, insight generation, and report generation.
- **Follow-up questions:** Continue asking questions within the same conversation thread using LangGraph checkpointing.
- **Data analysis:** Use Python data-analysis libraries such as pandas, NumPy, and SciPy.
- **Visualizations:** Generate charts from the analysis and return chart titles and explanations to the frontend.
- **Executive reporting:** Present findings in a consolidated report.
- **API access:** Use the FastAPI endpoints independently of the included frontend.
- **Optional observability:** Integrate LangSmith tracing when configured.

## Tech Stack

| Layer | Technologies |
|---|---|
| AI / LLM | Google Gemini, LangChain |
| Agent orchestration | LangGraph |
| Backend API | FastAPI, Uvicorn, Pydantic |
| Data analysis | Pandas, NumPy, SciPy |
| Visualization | Matplotlib |
| Frontend | HTML, CSS, JavaScript |
| Observability | LangSmith (optional) |

## How It Works

1. Upload a CSV file. The API creates a conversation thread and stores the uploaded file.
2. Ask a business question through the frontend or API.
3. The LangGraph workflow determines whether the dataset needs to be profiled and whether the message is a new analysis request or a follow-up.
4. For a new analysis, the workflow plans and executes the analysis, generates visualizations and insights, and prepares a final report.
5. The API returns the analysis output and chart URLs to the frontend.
6. Follow-up questions use the saved state for that thread while the server process remains active.

### Agent Workflow

```text
START
  |
  v
Planner
  |
  +--> Dataset Understanding (when profiling is needed)
  |
  v
Intent Router
  |
  +--> Follow-up Response ----------------------> END
  |
  +--> Analysis Planning
          |
          v
      Data Analysis
          |
          v
      Visualization
          |
          v
      Insight Generation
          |
          v
      Report Generation
          |
          v
         END
```

## Project Structure

```text
Analytica-Multi-Agent-Business-Analytics-AI-Agent/
├── api/
│   ├── __init__.py
│   └── main.py                 # FastAPI routes and application setup
├── backend/
│   ├── __init__.py
│   ├── config.py               # Environment variables and Gemini/LangSmith setup
│   └── graph.py                # LangGraph state, tools, nodes, and workflow
├── frontend/
│   ├── app.js                  # Frontend logic and API requests
│   ├── index.html              # Web interface
│   └── style.css               # Frontend styling
├── .env.example                # Environment variable template
├── .gitignore
├── LICENSE
├── Procfile
├── requirements.txt
├── runtime.txt
└── README.md
```

Runtime directories for uploaded datasets and generated charts are created by the backend when the application starts.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/whysoosunny/Analytica-Multi-Agent-Business-Analytics-AI-Agent.git
cd Analytica-Multi-Agent-Business-Analytics-AI-Agent
```

> If the source files are inside an additional `business-analytics-ai-agent-2-main/` directory in your local clone, enter that directory before running the commands below. The repository is easiest to work with when `api/`, `backend/`, and `frontend/` are directly in the repository root.

### 2. Create and activate a virtual environment

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure environment variables

Copy `.env.example` to `.env`.

**Windows PowerShell**

```powershell
Copy-Item .env.example .env
```

**macOS / Linux**

```bash
cp .env.example .env
```

Add your Google Gemini API key to `.env`:

```env
GOOGLE_API_KEY=your_google_gemini_api_key
```

LangSmith tracing is optional. If you want tracing, add your LangSmith key and configure the relevant LangChain tracing variables in `.env` according to your LangSmith account.

- Get a Gemini API key: https://aistudio.google.com/apikey
- LangSmith: https://smith.langchain.com/

**Security:** Never commit your real `.env` file, API keys, credentials, or private datasets. The repository should contain `.env.example` only.

### 5. Run the application

From the directory containing the `api/` and `backend/` folders, start the FastAPI server:

```bash
uvicorn api.main:app --reload --port 8000
```

Open the application:

- Web interface: http://localhost:8000
- Interactive API documentation: http://localhost:8000/docs
- Health check: http://localhost:8000/api/health

The FastAPI application serves the frontend static files as well as the API.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/upload` | Upload a CSV file and create a conversation thread |
| `POST` | `/api/query` | Submit a question for an uploaded dataset |
| `GET` | `/api/health` | Check whether the API is running |

### Upload a dataset

Send a multipart form request to `/api/upload` with a CSV file in the `file` field.

Example using cURL:

```bash
curl -X POST "http://localhost:8000/api/upload" \
  -F "file=@sample.csv"
```

The response includes a `thread_id`. Use this ID for subsequent questions.

### Ask a question

Send a JSON request to `/api/query`:

```json
{
  "thread_id": "YOUR_THREAD_ID",
  "question": "Why are sales decreasing?"
}
```

The response includes the thread ID and available analysis sections, such as the analysis plan, analysis results, insights, final report, and chart information.

## Configuration

The backend reads configuration from environment variables. At minimum, `GOOGLE_API_KEY` must be configured before starting the application.

| Variable | Purpose |
|---|---|
| `GOOGLE_API_KEY` | Required Google Gemini API key |
| `LLM_MODEL_NAME` | Gemini model name; defaults to the value configured in `backend/config.py` |
| `LANGCHAIN_API_KEY` | Optional LangSmith API key |
| `LANGCHAIN_TRACING_V2` | Enables or disables LangSmith tracing |
| `LANGCHAIN_ENDPOINT` | LangSmith endpoint; defaults to the standard hosted endpoint |
| `LANGCHAIN_PROJECT` | LangSmith project name; defaults to `analytica` |

## Important Notes and Limitations

- The application currently accepts CSV files.
- Conversation state is held in the LangGraph in-memory checkpointer. Restarting the server clears active conversation memory.
- Uploaded CSV files and generated chart files are stored on the server's local filesystem.
- The Python analysis execution environment should not be treated as a secure sandbox for untrusted code or untrusted datasets.
- For production deployment, add appropriate authentication, upload-size limits, file validation, execution isolation, persistent storage/checkpointing, and operational monitoring.
- A deployment URL should only be added here once the current deployment has been verified and is maintained.

## Acknowledgements

The source project documentation credits **Nishank Kumar** as the original author. Please retain the original license and attribution notices when using, modifying, or redistributing the project.

---

*Built with LangGraph, LangChain, Google Gemini, FastAPI, and Python.*
