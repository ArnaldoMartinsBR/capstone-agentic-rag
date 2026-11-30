# Capstone: Agentic RAG for IT Infrastructure Operations

Kyndryl Generative AI Training, Day 11 (Module 11, Lab 1). All data is fictional.

An **IT Infrastructure Operations Assistant** that answers on-call questions by choosing and combining tools:

- **Four read-only Excel tools** over `it_infrastructure_data.xlsx` (servers, incidents, services): the source of **current facts**.
- **One RAG tool** (`search_knowledge_base`) over a FAISS index of the 12 procedures in `KB_DOCS.json`: the source of **recommendations**.
- An **agent loop** that decides which tools to call, cites the evidence, separates *Observed facts* from *Recommendations*, and says what is *Not available* instead of guessing.
- **OpenTelemetry tracing** (shown in the notebook, and in Jaeger when Docker is available).
- An **evaluation** with an LLM judge (relevance, groundedness, completeness) and a code rule for tool usage.

## Files

| File | Purpose |
|---|---|
| `capstone_agentic_rag_EN.ipynb` | **The deliverable.** Complete project: code and explanations, 12 sections |
| `capstone_agentic_rag_EN_executed.ipynb` | The same notebook after a full real run, with all outputs (read it without running anything) |
| `it_infrastructure_data.xlsx` | Course workbook: `Infrastructure` (14), `Incidents` (14), `Service_Inventory` (9) |
| `KB_DOCS.json` | Course knowledge base: 12 troubleshooting procedures |
| `requirements.txt` | Pinned packages (same as the course lab) |
| `.env.example` | Settings template. Copy to `.env` and add your key |
| `docker-compose.yml` | Starts Jaeger (optional) |
| `.gitignore` | Keeps `.env`, `venv/` and runtime files out of Git |

## How the capstone requirements are met

| Requirement (`Capstone_project.docx`) | Where |
|---|---|
| Load and explore the workbook's infrastructure, incident and service sheets | Section 3 |
| Build a searchable KB from the JSON and wrap it as an Agentic RAG tool | Sections 4 and 6 |
| Read-only tools for operational data | Section 5 |
| Agent that selects and combines tools, grounds answers in evidence, handles missing information | Section 7 |
| At least three test questions, one combining server metrics, incident history, service criticality and KB guidance; show tool calls and answers | Section 8 (six scenarios; scenario 4 is the combined one, scenario 6 tests missing information) |
| Tracing with OpenTelemetry | Sections 9 and 10 (includes an error span demo) |
| Evaluation (extra, from the course README) | Section 11 |

## Run it (Windows, VS Code, PowerShell)

1. Open this folder in VS Code (**File > Open Folder**) and open a terminal (**Terminal > New Terminal**, PowerShell).
2. Create and activate a virtual environment (Python 3.10):
   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```
   If PowerShell blocks the activation script ("running scripts is disabled on this system"), allow it for this terminal session only, then activate again:
   ```powershell
   Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
   .\venv\Scripts\Activate.ps1
   ```
   The prompt now starts with `(venv)`. *(In the course lab environment you can skip this step and use its existing Python 3.10.)*
3. Install the packages (with `(venv)` active):
   ```powershell
   python -m pip install -r requirements.txt
   ```
4. Create `.env`:
   ```powershell
   Copy-Item .env.example .env
   ```
   Open `.env` and replace `your_openai_api_key_here` with your key. Never commit `.env`.
5. *(Optional)* Start Jaeger to see the traces in a UI at <http://localhost:16686>:
   - with Docker: `docker compose up -d`
   - without Docker: download the Jaeger v2 binary for Windows from <https://www.jaegertracing.io/download/> and run `.\jaeger.exe` in a separate terminal.

   If Jaeger is not running, the notebook still shows the trace itself (Section 10).
6. Open `capstone_agentic_rag_EN.ipynb`, choose the kernel **`venv\Scripts\python.exe`** (*Select Kernel > Python Environments*), and run all cells **from top to bottom**.

## What you should see

| Section | Expected result |
|---|---|
| 2 | Package versions, `OpenAI key found (value hidden)`, model names |
| 3 | `All required columns were found...`, 14 / 14 / 9 rows, list of hot servers |
| 4 | `Vectors stored in the FAISS index: 12`; memory question ranks *High Memory Utilization Troubleshooting* first |
| 5 | SRV-102 returns one Production server; SRV-999 returns `No server found` |
| 6 | Three numbered KB matches with distances |
| 7 | One call to `search_server_details` for SRV-104 (status Running) |
| 8 | Tool-path table; scenario 4 uses all four kinds of source; scenario 6 has a *Not available* section |
| 9 | `Tracing configured. Service name: it-infrastructure-agent` |
| 10 | Span tree in the notebook (and in Jaeger if running); error demo span marked ERROR |
| 11 | Score table (1 to 5) and the judge's reasons; fill in `Human_verified` for two answers |

## Design decisions (useful when presenting)

- **Hand-written agent loop** (`llm.bind_tools` + `ToolMessage`) instead of a ready-made agent, so every decision is visible and traceable. `MAX_MODEL_STEPS = 6` stops runaway loops.
- **One procedure = one chunk.** Each KB procedure is short and self-contained; splitting would separate diagnostics from escalation rules.
- **Read-only tools with fixed filters.** The model only chooses arguments; it never writes code or SQL and cannot change data.
- **Evidence tags** such as `[Infrastructure:SRV-102]` and `[KB-02]` are produced by the tools, so citations always point to a real record.
- **Two exporters.** Spans always go to memory (so the trace can be shown in the notebook on PCs without Docker) and to Jaeger over OTLP only when port 4318 is listening.
- **Citation check in code.** After each answer, every cited ID (`SRV-`, `INC-`, `SVC-`, `KB-`) is compared with the tool outputs; anything no tool returned is flagged. In a real run the model cited KB procedures it never retrieved and the LLM judge still gave 5/5; this check catches it.
- **The judge sees the evidence**, not only the answer, so it can actually check groundedness.

## Cost and limits

A full run makes about 25 to 40 OpenAI calls with `gpt-4o-mini` (embeddings, agent steps, judge). The cost is a few cents, not zero. Answers vary slightly between runs; the tool path and the facts should stay stable. Automated scores are not human-verified correctness.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `CERTIFICATE_VERIFY_FAILED` | An antivirus or proxy inspects HTTPS. `pip install truststore` (it is in requirements.txt); the notebook uses it automatically |
| `OPENAI_API_KEY is missing or still the placeholder` | Create `.env` (step 4), restart the kernel, run again |
| `NOT INSTALLED` in Section 2 | `python -m pip install -r requirements.txt`, then restart the kernel |
| `AuthenticationError` / `insufficient_quota` | Check the key and the billing of the OpenAI account |
| Jaeger export says *off* | Jaeger was not running when Section 9 ran. Start it, restart the kernel, run again. The notebook trace view works either way |
| `step limit was reached` | Ask a narrower question or raise `MAX_MODEL_STEPS` in Section 7 |
