# 🔬 ResearchMind — Multi-Agent AI Research System

ResearchMind is an AI-powered research assistant that investigates a topic through a multi-agent workflow: web search, source reading, report writing, and critique.

🌐 **Live Demo:** [Open ResearchMind](https://multi-agent-research-system-cbqh6ufaf6sd5hts52rfyw.streamlit.app/)

## ✨ Features

- **Search Agent** — gathers recent and relevant web information.
- **Reader Agent** — identifies a relevant source and extracts deeper content.
- **Writer Chain** — synthesizes research into a structured report.
- **Critic Chain** — reviews the report and provides feedback.
- **Streamlit UI** — run research by entering a topic.
- View raw search and reader outputs.
- Download the final report as Markdown.
- Stage-level error handling and retry support.

## 🧠 Architecture

```mermaid
flowchart TD
    A[Research Topic] --> B[Search Agent]
    B --> C[Web Search Results]
    C --> D[Reader Agent]
    D --> E[Source Selection and Extraction]
    E --> F[Writer Chain]
    F --> G[Research Report]
    G --> H[Critic Chain]
    H --> I[Critic Feedback]
    G --> J[Download Markdown]
```

### Workflow

1. User enters a research topic.
2. Search Agent gathers relevant web information.
3. Reader Agent selects a relevant source and extracts content.
4. Writer Chain combines the research into a report.
5. Critic Chain evaluates the report and generates feedback.
6. The UI displays the outputs and allows downloading the report.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Application logic |
| Streamlit | Web UI |
| LangChain | Agent and chain orchestration |
| Groq | LLM inference |
| Tavily | Web search |
| python-dotenv | Environment variables |

## 📁 Project Structure

```text
Multi-Agent-Research-System/
├── app.py              # Streamlit UI and pipeline execution
├── agents.py           # Search and Reader agent definitions
├── tools.py            # Agent tools
├── pipeline.py          # Pipeline orchestration
├── api_helpers.py       # API/helper functions
├── requirements.txt     # Dependencies
├── .env.example        # Environment variable template
├── .gitignore
└── README.md
```

## ⚙️ Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/kamal1128/Multi-Agent-Research-System.git
cd Multi-Agent-Research-System
```

### 2. Create and activate a virtual environment

**Windows:**
```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS/Linux:**
```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

Or using `uv`:

```bash
uv pip install -r requirements.txt
```

### 4. Set up API keys

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
```

Get keys from:

- [Groq Console](https://console.groq.com/)
- [Tavily](https://app.tavily.com/)

**Never commit `.env` or API keys to GitHub.**

### 5. Start the app

```bash
python -m streamlit run app.py
```

Then open `http://localhost:8501`.

## 🚀 Deployment

The application is deployed on Streamlit Community Cloud:

**[Launch ResearchMind](https://multi-agent-research-system-cbqh6ufaf6sd5hts52rfyw.streamlit.app/)**

To deploy your own:

1. Push the repository to GitHub.
2. Connect it to Streamlit Community Cloud.
3. Set `app.py` as the main file.
4. Add your API keys in the app's Secrets settings.
5. Deploy.

Secrets can be configured in TOML format:

```toml
GROQ_API_KEY = "your_groq_api_key"
TAVILY_API_KEY = "your_tavily_api_key"
```

## 💡 Example Topics

- Latest developments in Generative AI
- AI agents and multi-agent systems
- CRISPR gene editing
- Fusion energy progress
- Quantum computing breakthroughs
- AI applications in healthcare

## 🔮 Future Improvements

- Search and analyze multiple sources
- Add citations and source links to reports
- Research history and report storage
- Configurable research depth
- Structured report templates
- Critic-driven report revision
- Better token and context management
- More detailed live agent progress

## 🎯 Objective

ResearchMind explores how specialized AI components can collaborate to automate research. Instead of using one prompt for everything, the workflow separates the task into **search, read, write, and critique** stages, making the system modular and easier to extend and debug.

## 👨‍💻 Author

**Kandukuri Sai Kamal**

- 📧 Email: [kamalkandukuri0@gmail.com](mailto:kamalkandukuri0@gmail.com)
- 💼 LinkedIn: [Sai Kamal Kandukuri](https://www.linkedin.com/in/sai-kamal-kandukuri-404288305)
- 🐙 GitHub: [kamal1128](https://github.com/kamal1128)
- 🌐 Portfolio: [Visit Portfolio](https://neon-kamal-site.lovable.app/)

Built to explore Generative AI, LangChain, AI Agents, multi-agent workflows, web research, and LLM-powered applications.

---

⭐ If you find the project useful, consider starring the repository.
