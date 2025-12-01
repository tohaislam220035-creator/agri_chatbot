# Agri Assistant Voice AI Chatbot

Welcome to the Agri Assistant voice AI chatbot project! This chatbot leverages advanced AI technologies to assist users with agricultural queries in both English and Bengali. Below are the components and setup instructions.

## Features
- **OpenAI Chat Backend**: Requires `OPENAI_API_KEY`.
- **Local Llama-CPP-Python LLM**: Optional LLM for handling queries locally.
- **Embeddings and FAISS Grounding**: Efficient search for related responses.
- **Language Support**: Both English and Bangla.
- **TTS Selection**: Use `pyttsx3` for English and `gTTS` for Bangla.
- **Push-to-Talk CLI and Optional GUI**: User-friendly interface.
- **Vector Index Build Support**: For enhancing chatbot responsiveness.

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/tohaislam220035-creator/agri_chatbot.git
   cd agri_chatbot
   ```
2. Install dependencies from `requirements.txt`.
3. Create a `.env` file based on `.env.example` with your API keys.
4. Run the chatbot and enjoy!