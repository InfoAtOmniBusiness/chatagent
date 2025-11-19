# Real-Time Voice Agent Stack

This project provides a self-hosted, production-ready real-time voice agent stack designed for deployment on a CPU-only VPS. It uses Ollama for the LLM, whisper.cpp for speech-to-text, and Kokoro TTS for text-to-speech, all orchestrated by a Python-based server and accessed through a browser-based frontend.

## Architecture

The stack is fully containerized and consists of the following services:

```
+-----------------------------------+
|           User's Browser          |
| (Frontend UI - HTML/JS/CSS)       |
+-----------------------------------+
       |         ^
       | (Audio) | (Audio/Text)
       v         |
+-----------------------------------+
|    Reverse Proxy (Nginx/Caddy)    |
|   (Handles HTTPS & WebSockets)    |
+-----------------------------------+
       |         ^
       | (WSS)   | (WSS)
       v         |
+-----------------------------------+
|  Orchestrator (Python/FastAPI)    |
| - WebSocket Handling              |
| - State Management                |
+-----------------------------------+
   |       |       |       |       ^
   | (STT) | (LLM) | (TTS) |       |
   v       v       v       |       |
+--------+ +-------+ +-------+     |
| STT    | | LLM   | | TTS   |     |
| Whisper| | Ollama| | Kokoro|     |
+--------+ +-------+ +-------+     |
   ^       ^       ^               |
   |_______|_______|_______________|

```

- **Frontend**: A simple, single-page web application for capturing microphone audio and playing back the agent's response.
- **Reverse Proxy**: Nginx or Caddy to handle HTTPS, and proxy WebSocket and HTTP traffic to the appropriate backend services.
- **Orchestrator**: The core of the application. It manages WebSocket connections, routes audio to the STT service, sends transcribed text to the LLM, and streams the LLM's response to the TTS service and back to the client.
- **LLM (Ollama)**: Runs a local large language model. The default is `llama3.1:8b`.
- **STT (whisper.cpp)**: Provides fast, streaming-capable speech-to-text.
- **TTS (Kokoro)**: Synthesizes text into speech.

## Getting Started

### Prerequisites

- **Docker**: [Install Docker](https://docs.docker.com/engine/install/)
- **Docker Compose**: [Install Docker Compose](https://docs.docker.com/compose/install/)
- **Git**: `sudo apt-get install git`

### Installation

1.  **Clone the repository:**

    ```bash
    git clone <repository-url>
    cd voice-agent-stack
    ```

2.  **Create an environment file:**

    Copy the example environment file and customize it as needed.

    ```bash
    cp .env.example .env
    ```

    You will need to edit `.env` to set your `PUBLIC_URL` if you are deploying to a public server with a domain name.

3.  **Launch the stack:**

    ```bash
    docker compose up -d
    ```

    The first time you run this, it will build the Docker images and download the necessary models, which may take some time.

4.  **Access the application:**

    Once all services are running, you can access the frontend in your browser:

    -   **Locally**: [http://localhost:8080](http://localhost:8080)
    -   **On a server**: `http://<your-server-ip>:8080` or `https://<your-public-url>` if you have configured the reverse proxy with HTTPS.

## Configuration

All configuration is managed through the `.env` file. Here are the key variables you can change:

### Changing the LLM Model

To use a different model from the Ollama library (e.g., `mistral`):

1.  Update the `LLM_MODEL_NAME` in your `.env` file:

    ```
    LLM_MODEL_NAME=mistral
    ```

2.  Restart the orchestrator and ollama services:

    ```bash
    docker compose up -d --no-deps ollama orchestrator
    ```

    Ollama will automatically pull the new model on startup.

### Changing the Whisper Model Size

For higher or lower transcription quality (and latency), you can change the Whisper model size. Available models include `tiny.en`, `base.en`, `small.en`, `medium.en`.

1.  Update `WHISPER_MODEL_SIZE` in your `.env` file:

    ```
    WHISPER_MODEL_SIZE=base.en
    ```

2.  Restart the STT service:

    ```bash
    docker compose up -d --no-deps stt
    ```

### Changing the TTS Voice

To change the voice used for text-to-speech:

1.  Update `TTS_VOICE_ID` in your `.env` file with a valid voice ID from your TTS provider.

    ```
    TTS_VOICE_ID=en-other-voice-1
    ```

2.  Restart the TTS and orchestrator services:

    ```bash
    docker compose up -d --no-deps tts orchestrator
    ```

### Transcript Logging

By default, conversations are not logged to disk. To enable logging:

1.  Set `LOG_TRANSCRIPTS` to `true` in your `.env` file:

    ```
    LOG_TRANSCRIPTS=true
    ```

2.  Restart the orchestrator:

    ```bash
    docker compose restart orchestrator
    ```

Logs will be stored in the `data/logs` directory on your host machine, with one `.jsonl` file per session.

## Resource Usage & Tuning

This stack is designed for a CPU-only environment, but performance will vary based on your hardware.

-   **CPU**: The LLM and STT services are the most CPU-intensive. For an 8-core CPU, the default models (`llama3.1:8b` and `small.en`) should provide a good balance of performance and quality. You can adjust the number of threads for whisper.cpp via the `WHISPER_THREADS` environment variable.

-   **RAM**: The primary consumer of RAM is the Ollama LLM. A quantized `8b` model will typically use 6-8 GB of RAM. Ensure your server has enough memory to run all services comfortably. 32 GB of RAM is recommended.

-   **Latency**: The end-to-end latency (from the end of your speech to the start of the agent's reply) is targeted to be around 1 second. This can be affected by:
    -   **Model Size**: Larger LLM and Whisper models will increase latency.
    -   **CPU Performance**: A faster CPU will reduce inference time for all models.
    -   **Network Conditions**: Poor network connectivity between the client and server will add latency.


