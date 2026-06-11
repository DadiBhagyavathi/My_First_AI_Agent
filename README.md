# 🤖 My First AI Agent

A ReAct-based AI research agent built with LangChain and Groq (LLaMA 3.3). The agent autonomously searches the web, looks up Wikipedia, and saves research results to a file — all from a single natural language query.

![AI Agent Demo](aiagent.png)

---

## 📁 Project Structure

```
AI Agents/
├── main.py              # Agent setup and entry point
├── tools.py             # Tool definitions (search, wiki, save)
├── requirements.txt     # Python dependencies
├── .env.example         # API key template (copy to .env)
├── .gitignore           # Excludes .env and cache files
└── README.md            # Project documentation
```

---

## 🧠 How It Works

The agent uses the **ReAct (Reason + Act)** pattern:

1. Takes your research query as input
2. Thinks step by step about what to do
3. Picks the right tool to use
4. Observes the result and continues reasoning
5. Returns a final answer and saves it to a file

---

## 🛠️ Tools Available

| Tool | Description |
|------|-------------|
| `search` | Searches the web using DuckDuckGo |
| `wikipedia` | Looks up topics on Wikipedia |
| `save_text_to_file` | Saves the research output to `research_output.txt` |

---

## ⚙️ Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/DadiBhagyavathi/My_First_AI_Agent.git
cd My_First_AI_Agent
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Configure API key
Get a free Groq API key from https://console.groq.com/keys

```bash
cp .env.example .env
```

Edit `.env` and add your key:
```
GROQ_API_KEY=your_groq_api_key_here
```

### 4. Run the agent
```bash
python main.py
```

---

## 💬 Sample Output

```
Enter your research query: What is artificial intelligence?

> Entering new AgentExecutor chain...

Thought: I should look up artificial intelligence on Wikipedia first.
Action: wikipedia
Action Input: artificial intelligence
Observation: Artificial intelligence (AI) is the capability of computation...

Thought: Let me search for more current information.
Action: search
Action Input: artificial intelligence definition and current state
Observation: AI was founded as an academic discipline in 1956...

Thought: I have enough information. Let me save and answer.
Action: save_text_to_file
Action Input: Artificial intelligence (AI) is the capability of computation...
Observation: Data successfully saved to research_output.txt

Final Answer: Artificial intelligence (AI) is the capability of computation.
It was founded as an academic discipline in 1956 and has gone through multiple
cycles of optimism. AI is changing the world massively — in how we work,
live, collaborate, decide, and act as a society.
```

---

## 🔧 Tech Stack

- [LangChain](https://www.langchain.com/) — Agent framework
- [Groq](https://groq.com/) — LLM inference (LLaMA 3.3 70B)
- [DuckDuckGo Search](https://pypi.org/project/duckduckgo-search/) — Web search
- [Wikipedia API](https://pypi.org/project/wikipedia/) — Knowledge lookup
- [python-dotenv](https://pypi.org/project/python-dotenv/) — Environment variables

---

## 📄 License

MIT License — feel free to use and modify.
