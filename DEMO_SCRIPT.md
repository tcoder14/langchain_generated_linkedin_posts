# Demo video script (about 2.5 minutes)

| Time | Show on screen | Say |
|---|---|---|
| 0:00–0:20 | README title and diagram | "This agent takes a topic and a language, and writes a LinkedIn post." |
| 0:20–0:50 | `agent.py`: router and conditional edges | "The router classifies the topic as tech or general, and a conditional edge hands it to the matching writer." |
| 0:50–1:30 | `python agent.py`: AI in Healthcare, English | Point out `Router: TECH` and `Handover: Tech Writer Agent`. |
| 1:30–2:10 | `python agent.py`: Remote Work Productivity, Bengali | Point out `Router: GENERAL` and `Handover: General Writer Agent`. |
| 2:10–2:30 | The finished post | "It is 2–4 paragraphs and ends with a question or call-to-action." |

Keep `.env` closed while recording so your API key is not shown.
