# DATA 790 — Advanced AI Frameworks in Production (Fall 2026)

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

Your personal API key arrives via **Canvas Inbox** from Dr. Glass. Put it in `.env` as `UNC_AI_API_KEY=...` and nowhere else — `.env` is gitignored, notebooks are not, and notebooks get submitted. Lost or leaked a key? Message Dr. Glass; a fresh one is issued, no penalty.

**Requirements:** Python 3.10+, Jupyter (or VS Code), Git, Docker Desktop (Modules 10–11). Lab 6 (fine-tuning) is built for Google Colab with a GPU runtime.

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
| Aug 17 | Kickoff | `labs/Lab_01_Cloud_Environment_Setup.ipynb` | Lab 1 · Mon Aug 24, 7:45pm |
| Aug 24 | 2 · Prompt Engineering | `labs/Lab_02_Prompt_Engineering.ipynb` | Lab 2 · Mon Aug 31, 7:45pm |
| Aug 31 | 3 · Token Economics | `labs/Lab_03_Cost_Tracking.ipynb` | Lab 3 · Mon Sep 14, 7:45pm *(no session Sep 7)* |
| Sep 14 | 4 · RAG | `demos/01_RAG_Pipeline_Demo.ipynb` | Lab 4 · **Tue Sep 22, 11:59pm** *(no session Sep 21)* |
| Sep 21 | 5 · Vector Databases | *(build from scratch)* | Lab 5 · Mon Sep 28, 7:45pm · **Milestone 1 · 11:59pm** |
| Sep 28 | 6 · Fine-tuning | `labs/Lab_06_Fine_Tuning.ipynb` *(Colab GPU)* | Lab 6 · Mon Oct 5, 7:45pm |
| Oct 5 | 7 · Agents | `demos/02_LangGraph_Agents_Demo.ipynb` | Lab 7 · Mon Oct 12, 7:45pm |
| Oct 12 | 8 · Multi-Agent | `labs/Lab_08_Multi_Agent_Systems.ipynb` | Lab 8 · Mon Oct 19, 7:45pm |
| Oct 19 | 9 · Security | `demos/04_Security_Prompt_Injection_Demo.ipynb` | Lab 9 · Mon Oct 26, 7:45pm · **Milestone 2 · 11:59pm** |
| Oct 26 | 10 · MLOps | `demos/03_MLflow_WandB_Demo.ipynb` | Lab 10 · Mon Nov 2, 7:45pm |
| Nov 2 | 11 · Cloud Infra | `demos/05_Cloud_Platforms_Demo.ipynb` | Lab 11 · Mon Nov 9, 7:45pm · **Cloud Project · 11:59pm** |
| Nov 9 | 12 · Evaluation | `labs/Lab_12_Evaluation_Framework.ipynb` | Lab 12 · Mon Nov 16, 7:45pm |
| Nov 16 | 13 · Responsible AI | `labs/Lab_13_Responsible_AI.ipynb` | Lab 13 · Mon Nov 23, 7:45pm |
| Nov 23 | 14 · Optimization | *(build from scratch)* | Lab 14 · Mon Nov 30, 7:45pm · **Final Project · Wed Dec 2, 11:59pm** |

Labs are due before the Monday live session that debriefs them. Submit completed notebooks in Canvas.

## Repo layout

```
labs/     starter notebooks you complete and submit
demos/    reference notebooks walked through in videos/live sessions; labs build on them
requirements.txt          core environment for everything
requirements-extras.txt   Lab 6 (GPU) and Lab 8 (agent frameworks) notes
.env.example              copy to .env; holds your key
```

## Something broken?

You're the first cohort to take this course, and the tools it covers change under it. If a cell errors, a library moved, or a model behaves differently than the notebook expects: post in the **Questions & Course Feedback** thread in Canvas (helps everyone), or open an issue here. Fixes ship during the semester, not after.

## Academic integrity

These are course materials for enrolled DATA 790 students. Complete labs yourself; follow the course's generative-AI guidelines in the syllabus. Don't post solutions publicly.

---
© 2026 The University of North Carolina at Chapel Hill · School of Data Science and Society. Course materials for enrolled students; all rights reserved.
