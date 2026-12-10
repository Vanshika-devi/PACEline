# PACEline

### Every voice deserves time to be heard.

\<p align="center">   \<strong>An adaptive, accessibility-first telephone voice AI system designed for people who stutter.\</strong>   \<br/>   Adaptive Turn-Taking · Disfluency Intelligence · Context-Aware Understanding · Caller-Controlled Recovery \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white](https://img.shields.io/badge/Python-3.11-blue?logo=python\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/PyTorch-ML%20Engine-ee4c2c?logo=pytorch&logoColor=white](https://img.shields.io/badge/PyTorch-ML%20Engine-ee4c2c?logo=pytorch\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Twilio-Voice%20Infrastructure-F22F46?logo=twilio&logoColor=white](https://img.shields.io/badge/Twilio-Voice%20Infrastructure-F22F46?logo=twilio\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Status-In%20Development-orange](https://img.shields.io/badge/Status-In%20Development-orange)" /> \</p>

---

## Overview

Traditional automated telephone systems often assume that callers speak fluently, respond within fixed time windows, and communicate without interruptions or repetitions.

For people who stutter, these assumptions can create frustrating interactions:

- Automated systems may interpret a speech block or pause as the end of a turn.
- Repetitions and prolongations may affect speech recognition.
- Callers may be interrupted before completing what they want to say.
- A misunderstanding can result in the caller being asked to repeat an entire sentence.
- Conventional recovery mechanisms may not offer alternative ways to communicate.

**PACEline explores a different approach: adapting the interaction to the caller instead of forcing the caller to adapt to the system.**

It combines speech-disfluency detection, adaptive turn-taking, context-aware understanding, and caller-controlled recovery to help people complete everyday telephone interactions more comfortably.

The initial use case is telephone appointment booking.

## The Problem

Voice AI systems are generally optimized around conventional conversational speech patterns.

However, stuttering can involve:

- Sound and syllable repetitions.
- Word repetitions.
- Prolongations.
- Speech blocks.
- Variable pauses and speaking patterns.

A conventional voice agent may struggle to distinguish between a temporary pause and the end of a caller's turn.

Even when speech recognition produces a partially correct transcript, an agent may lose previously understood information and ask the caller to repeat everything.

The problem is not simply speech recognition accuracy. It is also how the entire conversation responds when communication becomes uncertain.

## The Solution

PACEline introduces four connected capabilities.

### 1. Disfluency Intelligence

A PyTorch-based audio classification component designed to identify speech-disfluency signals.

Planned capabilities:

- Detect relevant disfluency patterns.
- Identify audio segments that may require additional processing time.
- Provide signals to the conversation controller.
- Support evaluation across different speech patterns and recording conditions.

The model is intended to assist conversational decisions, not diagnose stuttering or classify a caller's medical condition.

### 2. Adaptive Turn-Taking

PACEline aims to avoid prematurely ending a caller's turn.

Instead of relying exclusively on fixed silence thresholds, it combines:

- Audio activity and pause information.
- Speech-disfluency signals.
- Recognition progress.
- Conversation context.

The controller uses these signals to decide whether to continue waiting or respond.

### 3. Context-Aware Understanding

PACEline maintains structured conversation state.

For an appointment-booking interaction, information is tracked independently:

| Field  | Example                |
| ------ | ---------------------- |
| Intent | Book appointment       |
| Date   | Thursday               |
| Time   | Not yet understood     |
| Status | Awaiting clarification |

This prevents the system from discarding information that it has already understood.

The LLM helps interpret speech and produce structured suggestions. Deterministic backend validation controls what information is accepted and confirmed.

### 4. PACEline REPAIR — Caller-Controlled Recovery

A central feature of PACEline is its approach to conversational breakdowns.

Instead of repeatedly asking:

"Sorry, I didn't understand. Please repeat."

PACEline aims to communicate what it understood and what remains uncertain.

**Example:**

Caller:

"I need an appointment on Thursday at... at..."

PACEline:

"I understood that you want an appointment on Thursday. I couldn't confidently identify the time. Would you prefer to say the time again, enter it using your keypad, or hear the available times?"

Recovery options include:

- Repeat only the uncertain information.
- Give the caller more time.
- Enter information through the telephone keypad.
- Choose from available alternatives.

The caller retains control over how the conversation continues.

Previously understood information is preserved throughout recovery.

---

## Architecture

```text
                    CALLER
                       |
                       v
                TWILIO VOICE
                       |
                       v
              TWILIO MEDIA STREAMS
                       |
                       v
              AUDIO PROCESSING
                       |
             +---------+---------+
             |                   |
             v                   v
       SPEECH-TO-TEXT       PYTORCH MODEL
       faster-whisper       Disfluency Signals
             |                   |
             +---------+---------+
                       |
                       v
             CONVERSATION CONTROLLER
                       |
             +---------+---------+
             |                   |
             v                   v
       CONTEXT MANAGER      TURN-TAKING
             |              CONTROLLER
             |
             v
             LLM
        Groq API (initial)
             |
             v
       PACEline REPAIR
             |
             v
       BOOKING VALIDATION
             |
             v
          KOKORO TTS
             |
             v
       AUDIO ENCODING
             |
             v
       TWILIO MEDIA STREAMS
             |
             v
            CALLER
```

### Design principles

- Keep conversational state separate from the LLM.
- Treat uncertain information as uncertain.
- Never silently invent appointment details.
- Avoid asking callers to repeat information already understood.
- Keep the audio-processing and conversation-control layers modular.
- Allow local model inference wherever practical.

## Technology Stack

| Component            | Technology                    | Responsibility                  |
| -------------------- | ----------------------------- | ------------------------------- |
| Programming language | Python 3.11                   | Core implementation             |
| Telephony            | Twilio Voice                  | Telephone interaction           |
| Audio transport      | Twilio Media Streams          | Bidirectional audio             |
| Backend              | FastAPI                       | API and WebSocket services      |
| STT                  | faster-whisper                | Speech recognition              |
| TTS                  | Kokoro-82M                    | Speech synthesis                |
| LLM                  | Groq API / GPT-OSS-20B        | Conversation reasoning          |
| ML framework         | PyTorch                       | Disfluency detection            |
| Audio processing     | SoundFile and audio utilities | Audio conversion and processing |
| Testing              | Pytest                        | Automated testing               |

### Model Deployment Strategy

PACEline initially follows a hybrid inference architecture.

| Model                | Initial deployment | Purpose                                         |
| -------------------- | ------------------ | ----------------------------------------------- |
| faster-whisper Small | Local              | Speech-to-text                                  |
| Kokoro-82M           | Local              | Text-to-speech                                  |
| GPT-OSS-20B          | Groq API           | Language understanding and structured responses |
| Custom PyTorch model | Local              | Disfluency detection                            |

The longer-term objective is to support fully self-hosted AI inference, including local LLM execution.

Twilio remains the external telephony infrastructure.

**Privacy distinction:** In the initial hybrid configuration, selected transcript information is sent to the hosted LLM. The project should not be described as fully on-device or fully local.

---

## PACEline Conversation Example

**Scenario:** Booking an appointment.

**Caller:**
"I... I need an appointment on Thurs... Thursday."

**PACEline:**
"Of course. Take your time. What time would you prefer?"

**Caller:**
"At... at ten in the morning."

**PACEline:**
"I have Thursday at ten in the morning. Would you like me to check availability?"

If the caller's response is unclear:

**PACEline:**
"I understood Thursday. I couldn't confidently identify the time. You can say it again, use your keypad, or hear the available times."

The interaction should preserve the date while recovering only the uncertain time.

---

## Project Structure

```text
PACEline/
│
├── backend/
│   ├── main.py
│   ├── config.py
│   │
│   ├── audio/
│   │   ├── decoder.py
│   │   ├── encoder.py
│   │   ├── resampler.py
│   │   └── stream_manager.py
│   │
│   ├── speech/
│   │   ├── stt.py
│   │   ├── tts.py
│   │   └── vad.py
│   │
│   ├── intelligence/
│   │   ├── disfluency_model.py
│   │   ├── turn_detector.py
│   │   └── recovery_engine.py
│   │
│   ├── llm/
│   │   ├── client.py
│   │   └── prompts.py
│   │
│   ├── conversation/
│   │   ├── state.py
│   │   ├── slots.py
│   │   └── booking.py
│   │
│   └── telephony/
│       ├── twilio.py
│       └── websocket.py
│
├── research/
│   ├── literature_review.md
│   └── evaluation_plan.md
│
├── tests/
│
├── .env.example
├── .gitignore
├── requirements.txt
├── LICENSE
└── README.md
```

*This is the planned modular architecture. Files and components will be added as implementation progresses.*

---

## Getting Started

### Prerequisites

- Python 3.11
- Git
- A Windows, Linux, or macOS development environment
- Internet connection for initial model downloads
- A Twilio account for telephone integration
- A Groq API key for the initial hosted LLM configuration

### 1. Clone the repository

```bash
git clone https://github.com/Vanshika-devi/PACEline.git

cd PACEline
```

### 2. Create a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv

.venv\Scripts\activate
```

Linux/macOS:

```bash
python3 -m venv .venv

source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install --upgrade pip

pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file using `.env.example`.

```env
GROQ_API_KEY=your_groq_api_key

TWILIO_ACCOUNT_SID=your_twilio_account_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
TWILIO_PHONE_NUMBER=your_twilio_phone_number

LLM_MODEL=openai/gpt-oss-20b
```

Never commit your `.env` file or API credentials.

### 5. Run the backend

Once the backend entry point is implemented:

```bash
uvicorn backend.main:app --reload
```

### 6. Run tests

```bash
pytest
```

The installation and execution instructions will be updated as each component becomes operational.

---

## Research Foundation

PACEline is informed by existing research in speech accessibility, conversational breakdown recovery, and turn-taking.

Selected references:

1. **From User Perceptions to Technical Improvement: Enabling People Who Stutter to Better Use Speech Recognition** — Apple researchers, CHI 2023.
   Research on speech recognition improvements for people who stutter, including endpointer and decoder adjustments.

2. **Exploring Smart Speaker User Experience for People Who Stammer** — ACM ASSETS 2022.
   Explores the experiences and strategies of people who stammer when interacting with smart speakers.

3. **System and User Strategies to Repair Conversational Breakdowns of Spoken Dialogue Systems: A Scoping Review** — ACM, 2024.
   Reviews conversational repair approaches and highlights gaps in research.

4. **Turn-Taking Prediction for Natural Conversational Speech** — Interspeech 2022.
   Research on predicting whether a speaker is pausing or has completed their turn.

PACEline does not claim that adaptive turn-taking, speech recognition for stuttered speech, or conversational repair are individually new inventions.

Its focus is bringing these capabilities together in an accessible, caller-controlled telephone workflow.

---

## Evaluation Strategy

PACEline will be evaluated against conventional voice-agent behavior.

### Experimental configurations

| Configuration | Description                                                         |
| ------------- | ------------------------------------------------------------------- |
| Baseline A    | Conventional voice agent with generic repeat requests               |
| Baseline B    | Adaptive turn-taking with ordinary clarification                    |
| PACEline      | Adaptive turn-taking with context-aware, caller-controlled recovery |

### Evaluation metrics

- Premature interruption rate.
- Full-sentence repetition requests.
- Successful recovery rate.
- Appointment task completion rate.
- Average recovery time.
- Speech recognition error rate.
- End-to-end response latency.
- Caller preference for recovery methods.

Usability evaluation with people who stutter is important. Synthetic speech examples and automated metrics alone cannot establish accessibility benefits.

---

## Privacy and Responsible AI

PACEline is designed around data minimization and caller control.

Planned safeguards:

- No permanent call recording by default.
- Minimal temporary conversation state.
- No speaker identification.
- No permanent inferred disability labels.
- No diagnosis or medical claims.
- Explicit consent for research audio collection.
- No silent confirmation of uncertain appointment information.
- Redaction and minimization before sending text to external LLM services.

The initial hybrid architecture uses Groq for LLM inference. Callers' information should therefore be minimized before external processing.

---

## Limitations

PACEline is an experimental accessibility-focused voice agent.

Important limitations include:

- Stuttering varies considerably between individuals and situations.
- Speech recognition performance may vary across accents, environments, and disfluency patterns.
- Disfluency detection cannot reliably determine a person's intended meaning by itself.
- Fixed pause thresholds are insufficient for robust turn-taking.
- LLM outputs require structured validation.
- Local inference performance depends on available CPU, RAM, and deployment hardware.
- Real-world accessibility requires evaluation with the intended user community.

PACEline is not a speech therapy application or a replacement for human assistance.

---

## Development Roadmap

| Milestone | Work                             | Status  |
| --------- | -------------------------------- | ------- |
| 01        | Local STT integration            | Planned |
| 02        | Local TTS integration            | Planned |
| 03        | LLM integration                  | Planned |
| 04        | Conversation state management    | Planned |
| 05        | PyTorch disfluency detection     | Planned |
| 06        | Adaptive turn-taking             | Planned |
| 07        | PACEline REPAIR                  | Planned |
| 08        | Twilio Media Streams integration | Planned |
| 09        | End-to-end telephone workflow    | Planned |
| 10        | Evaluation and deployment        | Planned |

---

## Hackathon

**Twilio Voice AI Hackathon — 2026–2027**

Track: The Voice AI Agent

PACEline uses Twilio as its telephone communication layer and connects it to a custom AI backend.

The objective is to demonstrate how an adaptive voice system can make telephone interactions more accessible to people who stutter.

Project demonstration and testing details will be added after the telephone workflow is operational.

---

## License

This project is intended to be released under the MIT License.

See the `LICENSE` file for details.

Third-party models, datasets, libraries, and services remain subject to their own individual licenses and terms.

---

## Author

**Vanshika Devi**

- GitHub: [@Vanshika-devi](https://github.com/Vanshika-devi)
- LinkedIn: [Vanshika Devi](https://www.linkedin.com/in/vanshika-devi-672859338/)

---

\<p align="center">
&#x20; \<strong>PACEline\</strong>
&#x20; \<br/>
&#x20; Every voice deserves time to be heard.
\</p>
