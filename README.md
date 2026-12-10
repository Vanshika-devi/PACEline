# PACEline
### Every voice deserves time to be heard.

<p align="center">
  <strong>An adaptive, accessibility-first Voice AI system for people who stutter or experience speech disfluencies.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/Twilio-Voice%20AI-F22F46?logo=twilio&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/WebSockets-Real--Time-333333?logo=socketdotio&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-green.svg" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-In%20Development-orange" />
  <img src="https://img.shields.io/badge/Domain-Accessible%20AI-blueviolet" />
  <img src="https://img.shields.io/badge/Hackathon-Twilio%20Voice%20AI-red" />
</p>

---

## Overview

Conventional voice assistants are designed around fluent, predictable speech. They often interrupt callers during pauses, misinterpret repetitions, struggle with prolonged sounds, and fail to recover when speech recognition becomes uncertain.

For people who stutter or experience speech disfluencies, these limitations can make ordinary telephone interactions unnecessarily difficult.

**PACEline** approaches voice interaction differently.

It is a real-time telephone voice agent that adapts its conversational timing, processes speech-disfluency cues, and recovers intelligently from recognition failures.

Instead of expecting callers to adapt to the machine, PACEline adapts the interaction to the caller.

## The Core Idea

<blockquote>
  A voice system should not mistake a different speaking pattern for the end of a conversation.
</blockquote>

PACEline combines three interconnected capabilities:

| Capability | What it does |
|---|---|
| Adaptive Turn-Taking | Adjusts listening behaviour to reduce premature interruptions. |
| Disfluency-Aware Understanding | Uses speech-event signals and conversational context to handle repetitions, prolongations, and blocks. |
| Intelligent Conversation Recovery | Clarifies only uncertain information while preserving previously understood context. |

## Key Features

### 1. Adaptive Turn-Taking
- Detects relevant speech-disfluency cues using a PyTorch model.
- Combines model signals with audio activity and silence-duration information.
- Dynamically adjusts end-of-turn decisions.
- Reduces reliance on fixed silence thresholds.
- Gives callers additional time to complete their utterances.

### 2. Disfluency-Aware Speech Understanding
- Detects selected speech-disfluency events.
- Integrates speech recognition with conversational context.
- Handles repeated words and prolonged sounds more carefully.
- Maintains uncertainty when the intended meaning is unclear.
- Avoids automatically treating every repetition as a recognition error.

### 3. Intelligent Conversation Recovery
- Preserves previously understood information.
- Identifies individual uncertain fields.
- Asks targeted clarification questions.
- Avoids unnecessary full-sentence repetition.
- Recovers from incomplete or misrecognised responses.

### 4. Caller-Controlled Interaction
- Request additional time.
- Ask the agent to repeat a question.
- Request slower prompts.
- Use keypad input as an alternative to speech.
- Request assistance when needed.

### 5. Real-Time Telephone Interaction
- Twilio-powered telephone connectivity.
- Bidirectional audio streaming.
- Real-time audio processing.
- Streaming voice responses.
- Backend conversation-state management.

### 6. Accessibility and Privacy
- No permanent call recording by default.
- No permanent voice profiles or speaker identification.
- No stored inferred disability labels.
- Minimal storage of information required for the requested task.
- Explicit consent for research recordings.
- Alternative keypad interaction.

---

## How It Works

```mermaid
flowchart TD
    A["Caller"] --> B["Twilio Phone Number"]
    B --> C["Bidirectional Audio Stream"]
    C --> D["Audio Preprocessing"]
    D --> E["PyTorch Disfluency Detector"]
    D --> F["Speech Recognition"]
    E --> G["Conversation Controller"]
    F --> G
    G --> H["Context Management"]
    H --> I{"Information reliable?"}
    I -->|"Yes"| J["Execute Requested Action"]
    I -->|"No"| K["Targeted Clarification"]
    K --> G
    J --> L["Appointment Booking"]
    L --> M["Response Generation"]
    M --> N["Text-to-Speech"]
    N --> B
```

### Processing Pipeline

1. A caller initiates a telephone call.
2. Twilio streams incoming audio to the backend.
3. Audio preprocessing prepares the stream for inference.
4. The PyTorch model detects selected disfluency events.
5. Speech recognition generates a text hypothesis.
6. The conversation controller combines audio activity, model signals, recognition output, and conversation context.
7. The controller determines whether to continue listening, respond, or request clarification.
8. The agent executes the requested action and responds through the telephone connection.

**Important:** The disfluency detector does not determine what a caller means. It provides signals to the conversation controller. Speech recognition and contextual understanding remain separate responsibilities.

---

## Technology Stack

| Layer | Technology |
|---|---|
| Language | Python |
| Deep Learning | PyTorch |
| Telephony | Twilio |
| Audio Streaming | Twilio Media Streams |
| Backend Framework | FastAPI |
| Real-Time Communication | WebSockets |
| Speech Recognition | ASR integration |
| Language Understanding | Context-aware LLM |
| Speech Generation | TTS integration |
| Testing | Pytest |
| Containerization | Docker |
| Version Control | Git & GitHub |

### Technology Badges

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,pytorch,fastapi,docker,git,github" />
</p>

---

## Machine Learning

PACEline uses a dedicated PyTorch-based model to identify speech patterns that may affect conversational turn-taking.

### Detection Targets

- Repetitions
- Prolongations
- Blocks
- Other supported speech-disfluency events

### Model Pipeline

```text
Incoming Audio
      |
      v
Audio Preprocessing
      |
      v
Feature Extraction
      |
      v
PyTorch Inference
      |
      v
Disfluency Probabilities
      |
      v
Conversation Controller
      |
      v
Adaptive Turn-Taking
```

### Dataset

The project will investigate **SEP-28k**, a research dataset containing annotated speech segments associated with stuttering events.

Dataset access, annotation availability, licence compatibility, and redistribution rights must be verified before training and publishing model weights.

### Evaluation Metrics

| Metric | Purpose |
|---|---|
| Precision | How often predicted events are correct. |
| Recall | How many relevant events are detected. |
| F1-score | Balance between precision and recall. |
| Word Error Rate | Speech recognition accuracy. |
| Premature Interruption Rate | Frequency of incorrectly ending caller turns. |
| Recovery Success Rate | Effectiveness of targeted clarification. |
| Task Completion Rate | Percentage of successfully completed interactions. |
| End-to-End Latency | Responsiveness of the complete system. |

---

## Example Interaction

**Scenario:** Booking an appointment over the phone.

```text
PACEline: Hello! How can I help you today?

Caller: I... I need an appointment.

PACEline: Of course. Which day would you prefer?

Caller: Thurs... Thursday.

PACEline: Just to confirm, did you mean Thursday?

Caller: Yes.

PACEline: Great. Your appointment request has been recorded.
```

The goal is to preserve the conversation, not force the caller to restart it.

---

## Project Structure

The planned repository structure:

```text
PACEline/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── api/
│   │   │   ├── routes/
│   │   │   └── webhooks/
│   │   ├── core/
│   │   │   ├── config.py
│   │   │   └── logging.py
│   │   ├── services/
│   │   │   ├── twilio_service.py
│   │   │   ├── audio_service.py
│   │   │   ├── asr_service.py
│   │   │   ├── tts_service.py
│   │   │   └── conversation_service.py
│   │   ├── conversation/
│   │   │   ├── controller.py
│   │   │   ├── turn_manager.py
│   │   │   ├── recovery.py
│   │   │   └── context.py
│   │   └── schemas/
│   │
│   └── tests/
│
├── ml/
│   ├── data/
│   │   ├── README.md
│   │   └── .gitkeep
│   ├── notebooks/
│   ├── preprocessing/
│   ├── models/
│   ├── training/
│   ├── evaluation/
│   └── inference/
│
├── frontend/
│   └── README.md
│
├── configs/
├── scripts/
├── docs/
│   ├── architecture.md
│   ├── privacy.md
│   └── evaluation.md
│
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── pyproject.toml
└── README.md
```

---

## Getting Started

### Prerequisites

- Python 3.11+
- Git
- Twilio account and configured telephone number
- Required ASR and TTS provider credentials
- Docker (optional)

### 1. Clone the Repository

```bash
git clone https://github.com/Vanshika-devi/PACEline.git

cd PACEline
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

Linux/macOS:

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file using `.env.example`.

```env
# Application
APP_ENV=development
APP_HOST=0.0.0.0
APP_PORT=8000

# Twilio
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_PHONE_NUMBER=

# Speech Recognition
ASR_API_KEY=

# Speech Generation
TTS_API_KEY=

# Language Model
LLM_API_KEY=

# Application Settings
LOG_LEVEL=INFO
```

Never commit `.env` or private credentials.

### 5. Start the Backend

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### 6. Configure Twilio

Configure the Twilio phone-number webhook to reach the deployed backend's voice endpoint.

For local development, expose the backend through a secure tunnel and configure the corresponding public webhook URL.

*Exact webhook paths and startup commands will be finalised with the implementation.*

---

## API Overview

Planned backend interfaces:

| Endpoint | Method | Responsibility |
|---|---|---|
| `/health` | GET | Backend health check. |
| `/webhooks/twilio/voice` | POST | Handle incoming telephone calls. |
| `/webhooks/twilio/stream` | WebSocket | Handle real-time audio streaming. |
| `/api/conversation/{id}` | GET | Retrieve permitted conversation state. |
| `/api/appointments` | POST | Create an appointment request. |
| `/api/model/predict` | POST | Run speech-event inference. |

These are planned interfaces; the actual routes will be documented as they are implemented.

---

## Testing

PACEline will use automated tests at multiple levels.

### Unit Testing

- Audio preprocessing.
- Disfluency-event inference.
- Turn-completion decisions.
- Conversation-state management.
- Clarification logic.
- Appointment validation.

### Integration Testing

- Twilio webhook handling.
- Bidirectional audio streaming.
- ASR and TTS integration.
- Conversation-controller integration.
- End-to-end appointment workflow.

### Evaluation Scenarios

- Continuous fluent speech.
- Repeated words.
- Prolonged sounds.
- Extended pauses.
- Speech blocks.
- Recognition uncertainty.
- Interrupted or incomplete responses.
- Telephony-quality audio.

### Run Tests

```bash
pytest
```

---

## Development Roadmap

- [ ] **Phase 1 — Foundation**
  - [ ] Repository and backend setup.
  - [ ] Twilio phone integration.
  - [ ] Bidirectional audio streaming.
  - [ ] Basic appointment-booking conversation.

- [ ] **Phase 2 — Machine Learning**
  - [ ] Dataset and licence validation.
  - [ ] Audio preprocessing pipeline.
  - [ ] PyTorch disfluency detector.
  - [ ] Model evaluation and inference integration.

- [ ] **Phase 3 — Adaptive Conversation**
  - [ ] Adaptive turn-taking controller.
  - [ ] Disfluency-aware conversation handling.
  - [ ] Context preservation.
  - [ ] Targeted clarification and recovery.

- [ ] **Phase 4 — Accessibility**
  - [ ] Caller-controlled pacing.
  - [ ] Keypad interaction.
  - [ ] Repeat and assistance options.
  - [ ] Privacy safeguards.

- [ ] **Phase 5 — Validation and Release**
  - [ ] Baseline comparison.
  - [ ] Telephony-quality testing.
  - [ ] Latency and task-completion evaluation.
  - [ ] Public demo.
  - [ ] Documentation and release.

---

## Privacy and Responsible AI

Voice interactions can contain sensitive personal information. PACEline is designed around data minimisation and user control.

- No permanent call recording by default.
- No voice-based identity profiling.
- No stored inferred disability labels.
- Audio processed in memory wherever practical.
- Explicit consent for research recordings.
- Only necessary appointment information retained.
- Clear alternatives to speech interaction.
- No medical diagnosis or speech-disorder classification.

---

## Research and References

The project is informed by research into speech disfluencies, accessibility, and voice interaction.

- [SEP-28k: A Dataset for Stuttering Event Detection](https://github.com/apple/ml-stuttering-events)
- [Twilio Media Streams Documentation](https://www.twilio.com/docs/voice/media-streams)
- [Twilio Voice Documentation](https://www.twilio.com/docs/voice)

Dataset and third-party service licences will be reviewed before redistribution or deployment.

---

## Contributing

Contributions, suggestions, and research feedback are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Add or update tests.
5. Submit a pull request with a clear description.

Please avoid submitting private caller recordings or personally identifiable voice data.

---

## License

This project is intended to use the MIT License for its source code. Third-party datasets, models, and services remain subject to their own licences and terms.

---

## Author

**Vanshika Devi**

- GitHub: [@Vanshika-devi](https://github.com/Vanshika-devi)
- LinkedIn: [Vanshika Devi](https://www.linkedin.com/in/vanshika-devi-672859338/)

---

<p align="center">
  <strong>PACEline</strong>
  <br/>
  Every voice deserves time to be heard.
</p>

<p align="center">
  <sub>Built for the Twilio Voice AI Hackathon.</sub>
</p>
