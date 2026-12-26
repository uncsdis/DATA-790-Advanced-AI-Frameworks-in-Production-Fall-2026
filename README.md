# DATA 790 — Advanced AI Frameworks in Production (Spring 2027)

Lab and demo notebooks for DATA 790 in the UNC Master of Applied Data Science program.
Course designer & instructor: **Dr. Grant Glass** · Live sessions Mondays 7:45–9:15pm ET on Zoom.

Canvas is home base for readings, videos, assignments, and grades. **This repo is the canonical copy of every notebook** — if a lab changes mid-semester (this field moves weekly), the fix lands here first, and the Canvas copies are updated to match. `git pull` before you start each lab.

## Setup (once, ~5 minutes)

```bash
git clone https://github.com/uncsdis/DATA-790-Advanced-AI-Frameworks-in-Production-Fall-2026.git
cd DATA-790-Advanced-AI-Frameworks-in-Production-Fall-2026
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                                     # then paste your key into .env
```

The repository name still says Fall 2026. It is the current one.

Your personal API key arrives via **Canvas Inbox** from Dr. Glass. Put it in `.env` as `UNC_AI_API_KEY=...` and nowhere else — `.env` is gitignored, notebooks are not, and notebooks get submitted. Lost or leaked a key? Message Dr. Glass; a fresh one is issued, no penalty.

**Requirements:** Python 3.10+, Jupyter (or VS Code), Git, the Azure CLI (from Module 3), Docker Desktop (Modules 10–11). Lab 6 (fine-tuning) is built for Google Colab with a GPU runtime.

## The one API you'll use all semester

Every notebook talks to the **UNC AI Gateway** — Azure OpenAI behind UNC's API Management, speaking the standard OpenAI v1 API. One key, one endpoint, every course model:

| Role | Model | Notes |
|---|---|---|
| Workhorse | `gpt-4.1-mini` | Default for labs; supports `temperature`, `max_tokens` |
| Advanced | `gpt-5.6-sol` | Frontier tier for harder tasks; **reasoning-family: use `max_completion_tokens`, leave temperature at default** |
| Embeddings | `text-embedding-3-small` | 1536-dim |

```python
from openai import OpenAI
client = OpenAI(base_url="https://azureaiapi.cloud.unc.edu/openai/v1", api_key=UNC_AI_API_KEY)
```

That's it. LangChain, LangGraph, CrewAI, and AutoGen all pick up the gateway automatically because the config cell exports `OPENAI_API_KEY` and `OPENAI_BASE_URL`. Everything you learn here transfers to any OpenAI-compatible provider. Gateway policy: if you use the Responses API, set `store=False` and never `background=True`.

## Notebook map

| Week of | Module | Notebook(s) | Due (ET) |
|---|---|---|---|
| Jan 11 | 1 · Foundations (kickoff) | `labs/Lab_01_Cloud_Environment_Setup.ipynb` | Lab 1 · **Tue Jan 19, 11:59pm** *(no session Jan 18)* |
| Jan 18 | 2 · Prompt Engineering | `labs/Lab_02_Prompt_Engineering.ipynb` | Lab 2 · Mon Jan 25, 7:45pm |
| Jan 25 | 3 · Token Economics | `labs/Lab_03_Cost_Tracking.ipynb` *(practice, not submitted)* | **Cloud Deployment Project, Part A · Mon Feb 1, 11:59pm** |
| Feb 1 | 4 · RAG | `demos/01_RAG_Pipeline_Demo.ipynb` | Lab 4 · Mon Feb 8, 7:45pm |
| Feb 8 | 5 · Vector Databases | *(your project repository)* | **Milestone 1 · Mon Feb 15, 11:59pm** |
| Feb 15 | 6 · Fine-tuning | `labs/Lab_06_Fine_Tuning.ipynb` *(Colab GPU)* | Lab 6 · Mon Feb 22, 7:45pm |
| Feb 22 | 7 · Agents | `demos/02_LangGraph_Agents_Demo.ipynb` | Lab 7 · Mon Mar 1, 7:45pm |
| Mar 1 | 8 · Multi-Agent | `labs/Lab_08_Multi_Agent_Systems.ipynb` | Lab 8 · Mon Mar 15, 7:45pm *(spring break Mar 6–14)* |
| Mar 15 | 9 · Security | `demos/04_Security_Prompt_Injection_Demo.ipynb` *(reference)* | **Milestone 2 · Mon Mar 22, 11:59pm** |
| Mar 22 | 10 · MLOps | `demos/03_MLflow_WandB_Demo.ipynb` | Lab 10 · Mon Mar 29, 7:45pm |
| Mar 29 | 11 · Cloud Infra | `demos/05_Cloud_Platforms_Demo.ipynb` *(reference)* | **Cloud Deployment Project, Part B · Mon Apr 5, 11:59pm** |
| Apr 5 | 12 · Evaluation | `labs/Lab_12_Evaluation_Framework.ipynb` | Lab 12 · Mon Apr 12, 7:45pm |
| Apr 12 | 13 · Responsible AI | `labs/Lab_13_Responsible_AI.ipynb` | Lab 13 · Mon Apr 19, 7:45pm |
| Apr 19 | 14 · Optimization | *(your project repository)* | **Final Project · Mon May 3, 11:59pm** *(show and tell at the May 3 session)* |

One thing is due each week: a lab or a stage of your course project. Labs are due before the Monday live session that debriefs them, or Tuesday night when Monday has no session. Project stages are due at 11:59pm. You build the project in your own repository; the Course Project Guide in Canvas shows how the stages fit together. Submit everything in Canvas. If a date here and a date in Canvas ever differ, Canvas is right.

## Repo layout

```
labs/     starter notebooks you complete and submit
demos/    reference notebooks walked through in videos/live sessions; labs build on them
requirements.txt          core environment for everything
requirements-extras.txt   Lab 6 (GPU) and Lab 8 (agent frameworks) notes
.env.example              copy to .env; holds your key
```

## Something broken?

The tools this course covers change under it. If a cell errors, a library moved, or a model behaves differently than the notebook expects: post in the **Questions & Course Feedback** thread in Canvas (helps everyone), or open an issue here. Fixes ship during the semester, not after.

## Academic integrity

These are course materials for enrolled DATA 790 students. Complete labs yourself; follow the course's generative-AI guidelines in the syllabus. Don't post solutions publicly.

---
© 2026 The University of North Carolina at Chapel Hill · School of Data Science and Society. Course materials for enrolled students; all rights reserved.
