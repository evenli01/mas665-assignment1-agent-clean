# MAS665 — Data Science Learning Buddy 🤖

A simple CrewAI agent that acts as my **digital twin lite** for the MAS665 course.  
It helps me study, explain concepts, quiz myself, and draft short updates while reflecting my **interests in data privacy, device reliability, and explainable ML**.

---

## ✨ Features
- **Persona:** Calm, pragmatic, privacy-minded study buddy who values clarity and reproducibility.
- **Modes supported:**
  - `introduce yourself` → 5–7 friendly sentences
  - `explain my background in 3 sentences`
  - `review <topic>` → Key Ideas, Minimal Math, Pitfalls, Quick Checks
  - `summarize <topic>` → Bullets, Caveats, Next Steps
  - `draft <short message>` → 120–180 words, professional tone
  - `quiz me on <topic>` → 5 concept checks
  - `make flashcards for <topic>` → 8 Q/A pairs
- **Tools:**
  - `FileWriterTool` → saves all outputs into `outputs/`
  - `SerperDevTool` + `ScrapeWebsiteTool` (optional, if `SERPER_API_KEY` is provided)

---

## 📦 Installation & Setup

### 1) Create environment
```bash
conda create -n mas665 python=3.12 -y
conda activate mas665
```

### 2) Install dependencies
```bash
pip install -r requirements.txt
```

### 3) Configure environment variables
Copy the example file and add your keys:
```bash
cp .env.example .env
```

Edit `.env`:
```env
OPENAI_API_KEY=sk-...      # required
SERPER_API_KEY=serper-...  # optional, enables web search
OPENAI_MODEL=gpt-4o-mini   # optional, defaults to gpt-4o-mini
```

---

## ▶️ Usage
Run the agent:
```bash
python main.py
```

Example prompts:
- `introduce yourself to the class`
- `explain my background in 3 sentences`
- `review LSTM vs GRU`
- `summarize sequence modeling pitfalls`
- `quiz me on attention mechanisms`
- `make flashcards for confusion matrix metrics`
- `draft a short message about my MAS665 progress`

All outputs are saved in `outputs/run_<timestamp>.md`.

---

## 📝 Deliverables
- This GitHub repo (or zip file submission).
- All generated outputs (`outputs/` folder).

---

## ✅ What Worked
- Environment setup with **conda** and `requirements.txt`.
- Agent correctly loaded persona and responded to prompts.
- Outputs saved into Markdown files for later review.
- Persona tone was consistent with my own learning style.

## ⚠️ What Didn’t Work
- First run failed due to missing/invalid `OPENAI_API_KEY`.
- Later runs hit **rate limit / insufficient quota** errors when my account had no billing enabled.
- Web tools (`SerperDevTool`) don’t work without a valid Serper API key.

## 💡 What I Learned
- Having a `.env` file to manage keys is critical for LLM projects.
- Adding retry logic and token limits helps avoid failures and cost overruns.
- A clear persona and structured task descriptions dramatically improve response quality.
- API quota management (billing + usage limits) is an important practical skill for working with LLMs.

---

## 📂 Project Structure
```
my_agent/
│── main.py              # entrypoint for the CrewAI agent
│── requirements.txt     # dependencies
│── .env.example         # template for environment variables
│── outputs/             # generated outputs are saved here
└── README.md            # documentation (this file)
```

---

*Created for MAS665 Assignment 1.*
