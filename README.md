# ⚡ Smart LLM Router

A lightweight, intelligent chatbot that routes user queries to different LLMs based on request intent, handles model failures through automatic fallbacks, and tracks latency, token usage, and API costs.

Built with **Python, LiteLLM, Groq, and OpenRouter**.

## 🚀 Overview

Instead of sending every request to the same LLM, Smart LLM Router identifies the type of query and selects an appropriate model.

- **Coding & Debugging** → Qwen 3.8 27B
- **Complex Reasoning** → GPT-OSS 120B
- **General Conversations** → Liquid 3.1 1.7B

If the selected model fails, the system automatically attempts alternative models.

## 🏗️ Architecture

```text
        User Query
             |
             v
      Intent Classifier
             |
       +-----+------+
       |     |      |
      Code Complex General
       |     |      |
       v     v      v
      Qwen  GPT-OSS Liquid
       |     |      |
       +-----+------+
             |
       Fallback Chain
             |
             v
       Response
             |
      Monitoring Logs
       /    |     \
   Latency Tokens Cost
```

## 🧠 Models & Providers

| Provider | Model | Purpose |
|---|---|---|
| Groq | Qwen 3.8 27B | Coding |
| Groq | GPT-OSS 120B | Complex reasoning |
| OpenRouter | Liquid 3.1 1.7B (Free) | General chat |

## ✨ Features

- **Intent-based routing:** Classifies requests into coding, complex reasoning, and general conversation.
- **Model fallback:** Automatically switches to alternative models when the primary model fails.
- **Multi-provider support:** Uses Groq and OpenRouter through one unified LiteLLM interface.
- **Latency tracking:** Measures response time for every request.
- **Token monitoring:** Tracks input, output, and total token usage.
- **Cost tracking:** Calculates API cost where model pricing information is available.
- **Request logging:** Displays routing decisions and model information.

## 🛠️ Tech Stack

- Python
- LiteLLM
- Groq API
- OpenRouter API

## ⚙️ Setup

**1. Clone the repository**

```bash
git clone <your-repository-url>
cd <your-repository-name>
```

**2. Install dependencies**

```bash
pip install litellm python-dotenv
```

**3. Configure environment variables**

Create a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
OPENROUTER_API_KEY=your_openrouter_api_key
```

**4. Run the application**

```bash
python main.py
```

## 📚 What I Learned

This project helped me explore practical LLM infrastructure concepts:

- LLM gateways and unified provider interfaces.
- Model routing and intent classification.
- Multiple LLM providers and model deployments.
- Automatic fallback strategies.
- Load balancing strategies: Simple Shuffle, Least Busy, and Latency Based Routing.
- LangChain model fallbacks using `with_fallbacks()`.
- Token usage and API cost tracking.
- Request latency and basic observability.

## 🔮 Future Improvements

- Replace keyword-based classification with an LLM-based intent classifier.
- Add semantic routing.
- Implement retry policies and timeout handling.
- Add structured logging and monitoring dashboards.
- Evaluate routing accuracy and model performance.
- Introduce caching to reduce latency and API costs.

---

**Built as a hands-on project to understand LLM gateways, intelligent routing, and multi-provider orchestration.**