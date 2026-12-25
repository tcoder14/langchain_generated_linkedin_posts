# AI-Powered LinkedIn Post Generator

An AI agent that writes a professional LinkedIn post from a **topic** and a **language**.
A router classifies the topic and hands it to one of two writer agents.
Built with LangChain, LangGraph and Google Gemini.

## Workflow

```mermaid
flowchart LR
    A[Topic + Language] --> R{Router Agent}
    R -- tech --> T[Tech Writer Agent]
    R -- general --> G[General Writer Agent]
    T --> P[LinkedIn Post]
    G --> P
```

1. **Input:** `topic` and `language` enter a shared state (`PostState`).
2. **Router:** the LLM returns structured output, `category` (`tech` or `general`) and a `reason`.
3. **Conditional handover:** `add_conditional_edges` sends the state to exactly one writer.
4. **Writer:** writes the post in the chosen language. If it does not have 2–4 paragraphs, it is asked to rewrite once.
5. **Output:** the category, reason, writer name and post are shown.

## Routing logic

| Category | Rule | Example | Writer |
|---|---|---|---|
| `tech` | The main subject is a technology, or technology applied to a field | AI in Healthcare | Tech Writer Agent |
| `general` | Everything else, even if technology may be mentioned | Remote Work Productivity | General Writer Agent |

The router's answer is restricted to these two values by a Pydantic `Literal`, so the graph cannot take an unknown branch.

## Setup

```bash
pip install -r requirements.txt
cp .env.example .env      # add a key from https://aistudio.google.com
```

## Run

```bash
python agent.py
python agent.py --topic "AI in Healthcare" --language English
python agent.py --topic "কর্মজীবন ও ব্যক্তিজীবনের ভারসাম্য" --language Bengali
```

Or open `demo.ipynb`, which runs both required examples.

## Files

- `agent.py`: router, writer agents and graph
- `demo.ipynb`: the two demonstrations
- `requirements.txt`, `.env.example`

## Limitations

- Borderline topics depend on the model's judgement.
- Only the paragraph count is checked in code. Tone, language and the closing question are set by the prompt, so review each post before publishing.
