# Udyam Saathi

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white) ![Groq](https://img.shields.io/badge/Groq-LLM-F55036) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![i18n](https://img.shields.io/badge/EN_|_HI_|_MR_|_UR-multilingual-blue)

AI business advisor for rural and semi-urban micro-entrepreneurs in India. It assesses a business idea, works out financing and loan repayment, and explains everything in English, Hindi, Marathi or Urdu through a server-side Groq LLM.


Functional prototype with a server-side Groq AI advisor integration.

## Run

Requirements: Node.js 18+ (Node 20+ recommended).

1. Copy `.env.example` to `.env`.
2. Put your Groq API key in `GROQ_API_KEY`.
3. Start the app:

```bash
GROQ_API_KEY="your-new-key" npm start
```

Or export it first and run `npm start`. Then open `http://localhost:8787`.

The browser should not contain the secret. The frontend calls `/api/advisor`, and `server.mjs` calls Groq server-side. Groq documents the OpenAI-compatible Chat Completions endpoint at `https://api.groq.com/openai/v1/chat/completions`; this project defaults to `openai/gpt-oss-20b`.

## Security

Never commit `.env`, a real key, or place the secret in `index.html`.

## Live AI behavior

The AI Advisor sends the current assessment context (location, business, capital, budget, scheme, risk, market indicators, and preferences) plus recent chat history to the server. The server instructs the model to treat the deterministic site calculations as authoritative and to avoid inventing official statistics or loan approvals.

If the server or key is unavailable, the UI falls back to a local indicative response instead of failing silently.
