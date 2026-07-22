# AI Customer Support Chatbot
**Built with Cerebras Cloud (Llama 3.3-70B) + Gradio**

A fast, production-style customer support chatbot powered by Cerebras' high-speed inference and served through a clean Gradio interface — built and deployed entirely in Google Colab with a public URL via ngrok.

![Status](https://img.shields.io/badge/status-complete-brightgreen)
![Model](https://img.shields.io/badge/model-Llama%203.3--70B-blue)
![UI](https://img.shields.io/badge/interface-Gradio-orange)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## Overview
This project implements an AI-powered customer support chatbot that leverages **Cerebras Cloud's** ultra-fast inference engine running **Llama 3.3-70B** to deliver near-instant, high-quality responses. The chatbot is wrapped in a lightweight **Gradio** interface for ease of use and is made publicly accessible through **ngrok**, making it simple to demo or share without dedicated hosting infrastructure.

The project was developed as part of the **Generative AI & Prompt Engineering internship at NeuroFive Solutions**.

## Features
- ⚡ **Fast inference** using Cerebras' Llama 3.3-70B model.
- 💬 **Chat history management** for coherent, multi-turn conversations.
- 🎨 **Clean, responsive Gradio UI** for a smooth user experience.
- 🌐 **Instant public deployment** via ngrok — no server setup required.
- 🧩 **Simple, modular code structure** that's easy to extend or customize.

## Tech Stack
| Layer | Technology |
|---|---|
| Backend / Inference | Cerebras Cloud SDK (`llama-3.3-70b`) |
| User Interface | Gradio |
| Public Tunneling | ngrok |
| Development Environment | Google Colab |

## How It Works
1. User input is captured through the Gradio chat interface.
2. The conversation history is maintained and passed along with each new message to preserve context.
3. Requests are sent to the Cerebras Cloud API, which runs inference on the Llama 3.3-70B model at high speed.
4. The model's response is streamed back and rendered in the chat window.
5. ngrok exposes the local Gradio app through a public URL, so the chatbot can be shared and tested from any device.

## Quick Start
### 1. Install Dependencies

```bash
pip install gradio cerebras-cloud-sdk pyngrok
```

### 2. Set Your API Keys

```python
import os

os.environ["CEREBRAS_API_KEY"] = "your-cerebras-api-key"
os.environ["NGROK_AUTH_TOKEN"] = "your-ngrok-auth-token"
```

### 3. Run the App

```python
python app.py
```
Once running, the app will print a public ngrok URL that can be opened in any browser to access the chatbot.

## Project Structure
```
ai-customer-support-chatbot/
├── app.py                # Main application: chatbot logic + Gradio UI
├── requirements.txt      # Project dependencies
└── README.md
```

## Configuration
The chatbot can be customized by adjusting a few key parameters in `app.py`:

- **System prompt** — defines the assistant's tone, scope, and support-domain behavior.
- **Model parameters** — temperature, max tokens, and top-p for response style and length.
- **Chat history length** — how many prior turns are retained for context.

## Roadmap

- [ ] Add support for retrieval-augmented responses (RAG) using a company knowledge base
- [ ] Persist chat sessions across reloads
- [ ] Add analytics/logging for common customer queries
- [ ] Deploy to a persistent hosting platform (e.g., Hugging Face Spaces) instead of ngrok

## Author
**Sumaira Safeer**
Computer Engineer

**Internship:** NeuroFive Solutions — Generative AI & Prompt Engineering
**LinkedIn:** [linkedin.com/in/sumaira-safeer-948804418](https://www.linkedin.com/in/sumaira-safeer-948804418/)
**GitHub:** [github.com/SumairaSafeer](https://github.com/SumairaSafeer)

## License
This project is released under the [MIT License](https://opensource.org/licenses/MIT) — free to use, modify, and share with attribution.
