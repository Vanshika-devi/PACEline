# PACEline

### Voice AI That Listens at Your Pace.

\<p align="center">   \<strong>An adaptive, accessibility-first voice interaction system for people who stutter or experience speech disfluencies.\</strong> \</p>

\<p align="center">   \<em>Listen. Understand. Adapt.\</em> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Status-In%20Development-orange](https://img.shields.io/badge/Status-In%20Development-orange)" />   \<img src="[https://img.shields.io/badge/JavaScript-Frontend-yellow?logo=javascript](https://img.shields.io/badge/JavaScript-Frontend-yellow?logo=javascript)" />   \<img src="[https://img.shields.io/badge/Python-Backend-3776AB?logo=python&logoColor=white](https://img.shields.io/badge/Python-Backend-3776AB?logo=python\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/PyTorch-ML%20Engine-EE4C2C?logo=pytorch&logoColor=white](https://img.shields.io/badge/PyTorch-ML%20Engine-EE4C2C?logo=pytorch\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Twilio-Voice%20Infrastructure-F22F46?logo=twilio&logoColor=white](https://img.shields.io/badge/Twilio-Voice%20Infrastructure-F22F46?logo=twilio\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/License-MIT-blue.svg](https://img.shields.io/badge/License-MIT-blue.svg)" /> \</p>

---

## Overview

Conventional voice AI systems are generally designed around fluent, continuous and predictable speech.

For people who stutter or experience speech disfluencies, this creates additional barriers when interacting with automated telephone services.

A pause may be interpreted as the end of a sentence. Repetitions or prolonged sounds may affect speech recognition. When recognition fails, the system may interrupt the caller, request the entire sentence again, or lose the context of the conversation.

**PACEline addresses this accessibility gap by adapting the voice agent to the speaker rather than forcing the speaker to adapt to the agent.**

PACEline is an AI-powered telephone interaction system that combines real-time audio processing, PyTorch-based speech-disfluency analysis and adaptive conversational control to make automated voice interactions more inclusive.

Instead of treating every pause as the end of an utterance, PACEline aims to recognise speech patterns, adapt its response timing and recover intelligently when speech recognition is uncertain.

The initial implementation will demonstrate these capabilities through an accessible appointment-booking telephone agent.

## The Problem

Automated voice systems can create three closely connected accessibility problems:

### 1. Premature Speech Interruption

People who stutter may experience repetitions, prolonged sounds, blocks and pauses while speaking.

Conventional voice systems can interpret these patterns as silence or the end of a sentence, resulting in premature responses and interrupted conversations.

### 2. Speech Recognition Failures

Speech disfluencies can make automatic speech recognition less reliable.

Repetitions, incomplete words and prolonged sounds may lead to incorrect transcriptions, missing information or misunderstood requests.

### 3. Poor Conversation Recovery

When a voice agent fails to understand a caller, it often asks them to repeat an entire sentence.

This creates unnecessary effort, disrupts conversational flow and may cause users to abandon the interaction.

### The Central Problem

> Existing voice AI systems expect people to adapt to machines instead of making machines adaptable to the way people communicate.

## Our Approach

PACEline introduces an adaptive conversational architecture with three interconnected intelligence layers.

### 1. Listen — Speech Disfluency Analysis

A PyTorch-based audio classification model analyses incoming speech for selected disfluency patterns.

The initial classification targets include:

- Sound and syllable repetitions.
- Word repetitions.
- Prolongations.
- Blocks and extended pauses.

The model's output provides additional information to the conversational controller about the caller's speech.

It is designed to support interaction decisions, not diagnose speech disorders or determine what a caller intended to say.

### 2. Understand — Context-Aware Speech Processing

The speech-processing layer works with the recognised transcript and conversation context.

Its responsibilities include:

- Preserving partial conversational information.
- Identifying uncertain or incomplete speech recognition results.
- Avoiding unnecessary requests to repeat entire sentences.
- Asking focused clarification questions.
- Maintaining the current conversation state.

### 3. Adapt — Intelligent Turn-Taking

The adaptive conversation controller uses speech analysis and recognition confidence to determine how the agent should respond.

Its responsibilities include:

- Adjusting the waiting period before responding.
- Avoiding premature interruptions.
- Handling incomplete utterances.
- Preserving conversation context.
- Recovering gracefully from recognition failures.

The objective is to create a telephone interaction that gives callers more control over conversational pacing.

---

## System Architecture

PACEline is designed around a real-time audio-processing pipeline.

```mermaid
flowchart TD
    A["Caller"] --> B["Twilio Phone Number"]
    B --> C["Twilio Media Streams"]
    C --> D["Real-Time Audio Backend"]

    D --> E["Audio Preprocessing"]
    E --> F["PyTorch Disfluency Classifier"]

    F --> G["Speech Event Analysis"]
    G --> H["Speech Recognition"]
    
    H --> I["Conversation Context Manager"]
    G --> J["Adaptive Turn-Taking Controller"]
    I --> J

    J --> K["AI Conversation Agent"]
    K --> L["Response Generation"]
    L --> M["Streaming Text-to-Speech"]
    M --> C
    C --> B
    B --> A
```

### Processing Pipeline

1. A caller initiates a telephone call to the PACEline Twilio number.
2. Twilio streams incoming audio to the backend.
3. Audio is preprocessed into the format required by the speech-analysis model.
4. The PyTorch model analyses selected speech-disfluency patterns.
5. Speech recognition generates partial or final transcription results.
6. The conversation controller combines speech-analysis signals and recognition information.
7. The agent determines whether to wait, clarify or respond.
8. The generated response is converted to speech and delivered through Twilio.

The architecture is intended to support low-latency, bidirectional audio streaming and interruption-aware response handling.

---

## Technology Stack

| Component          | Technology           | Responsibility                             |
| ------------------ | -------------------- | ------------------------------------------ |
| Telephony          | Twilio               | Incoming calls and telephone connectivity  |
| Audio transport    | Twilio Media Streams | Bidirectional real-time audio              |
| Backend            | Python, FastAPI      | API and real-time processing               |
| Machine Learning   | PyTorch              | Speech-disfluency classification           |
| Audio processing   | NumPy, Librosa       | Audio preprocessing and feature extraction |
| Speech recognition | Streaming STT        | Speech-to-text conversion                  |
| Conversational AI  | LLM                  | Context-aware conversation                 |
| Speech generation  | Streaming TTS        | Spoken responses                           |
| Frontend           | React, Vite          | Monitoring and interaction dashboard       |
| Database           | PostgreSQL           | Appointment and conversation metadata      |
| Testing            | PyTest               | Backend and model evaluation               |

*The exact speech recognition, LLM and TTS providers will be selected after latency, pricing, audio compatibility and privacy testing.*

---

## Machine Learning

### PyTorch Speech Disfluency Classifier

The machine-learning component is intended to identify selected speech-disfluency patterns from short audio segments.

Unlike a conventional voice activity detector, the classifier will focus on speech patterns relevant to adaptive conversational timing.

### Initial Classification Targets

| Class             | Description                                    |
| ----------------- | ---------------------------------------------- |
| Sound repetition  | Repetition of an individual sound              |
| Word repetition   | Repetition of a complete word                  |
| Prolongation      | Extended production of a sound                 |
| Block             | Interruption or difficulty initiating speech   |
| Other / uncertain | Patterns the model cannot confidently classify |

The classification scheme will be refined according to dataset labels and annotation reliability.

### Dataset

**SEP-28k — Stuttering Events in Podcasts**

SEP-28k is a research dataset containing approximately 28,000 short audio clips annotated for stuttering-related events.

It provides a potential starting point for developing and evaluating the initial classifier.

Dataset documentation and licensing will be reviewed before incorporating any data or derived model weights into a public release.

Dataset reference: [https://github.com/microsoft/SEP28k](https://github.com/microsoft/SEP28k)

### Proposed Model Development

1. Dataset inspection and annotation analysis.
2. Audio preprocessing and segmentation.
3. Baseline feature extraction.
4. PyTorch model development.
5. Speaker-independent training and evaluation.
6. Confidence calibration.
7. Evaluation under simulated telephone audio conditions.
8. Integration with the real-time conversational controller.

### Evaluation Metrics

- Precision, recall and F1-score for each class.
- Confusion matrix.
- False-positive and false-negative rates.
- Speaker-independent generalisation.
- Robustness to telephone-quality audio.
- Inference latency.

The model will not be considered successful based solely on its classification accuracy. Its usefulness must also be demonstrated through improvements in real conversational behaviour.

---

## Adaptive Conversation Engine

The adaptive conversation engine connects speech analysis with the voice agent's response policy.

Its purpose is to determine when the system should wait, respond or request clarification.

### Example Interaction

**Conventional voice agent**

```text
Caller:
"I... I... I need to book a..."

Agent:
"Sorry, I didn't understand.
Please repeat your request."
```

**PACEline**

```text
Caller:
"I... I... I need to book a..."

PACEline:
"Take your time. I'm listening."

Caller:
"...doctor's appointment for tomorrow."

PACEline:
"Certainly. What time would you prefer?"
```

The example illustrates the intended interaction, not a claim of completed functionality.

### Adaptive Decision Policy

| Input condition                     | Intended system behaviour                  |
| ----------------------------------- | ------------------------------------------ |
| Possible ongoing speech             | Continue listening                         |
| Repetition or prolongation detected | Avoid premature turn completion            |
| Uncertain transcription             | Request focused clarification              |
| Partially recognised sentence       | Preserve useful context                    |
| Caller finishes speaking            | Generate an appropriate response           |
| Recognition failure                 | Recover without restarting the interaction |

The system must also account for false detections, background noise and ordinary conversational pauses. Speech-disfluency classification alone must never be treated as definitive evidence that a caller is still speaking.

---

## Privacy and Responsible AI

Voice data can contain sensitive personal information. Privacy is therefore a core architectural requirement.

PACEline follows a privacy-first design:

- No permanent call recording by default.
- Process audio in memory wherever practical.
- Avoid storing raw voice recordings unless the caller explicitly consents to a defined research or testing purpose.
- Do not create public voice profiles.
- Do not identify callers by their voice.
- Do not infer or store a medical diagnosis.
- Store only information required for the requested transaction.
- Provide an option to repeat, clarify or use keypad-based interaction.
- Apply access controls and retention limits to stored conversation data.

### Responsible AI Principles

PACEline is an accessibility tool, not a diagnostic or speech-therapy system.

It does not attempt to correct, suppress or imitate the caller's natural speech.

The system must not assume that every person who pauses is stuttering, or that every person who stutters needs the same conversational settings.

The caller should remain in control of the interaction.

---

## Initial Use Case: Accessible Appointment Booking

The first working implementation will use appointment booking as a controlled, measurable demonstration of accessible telephone interaction.

### Workflow

1. The caller dials the PACEline number.
2. The agent introduces itself and explains the interaction.
3. The caller requests an appointment.
4. PACEline adapts its turn-taking behaviour while processing the speech.
5. The agent asks for any missing information.
6. The caller confirms the appointment details.
7. The system creates an appointment record.
8. The agent confirms the booking.

The appointment workflow provides a practical way to evaluate whether adaptive speech handling improves task completion.

---

## Evaluation and Benchmarking

PACEline will be evaluated against a conventional voice-agent baseline.

Both systems should use the same test scenarios, audio conditions and underlying task.

| Metric                      | What it measures                                              |
| --------------------------- | ------------------------------------------------------------- |
| Premature interruption rate | How often the agent interrupts before the caller has finished |
| Recognition error rate      | Accuracy of recognised speech                                 |
| Recovery success rate       | Ability to recover from uncertain recognition                 |
| Task completion rate        | Percentage of successfully completed interactions             |
| Repetition burden           | How often callers must repeat information                     |
| Response latency            | Time taken to produce an appropriate response                 |
| Caller experience           | Perceived ease and comfort of the interaction                 |

The objective is not simply to produce a model with good offline accuracy. It is to demonstrate measurable improvements in the end-to-end telephone experience.

Results will be published only after the corresponding experiments have been conducted.

---

## Repository Structure

The planned repository organisation is:

```text
PACEline/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── api/
│   │   ├── telephony/
│   │   ├── audio/
│   │   ├── conversation/
│   │   ├── adaptive_engine/
│   │   └── database/
│   │
│   ├── tests/
│   ├── requirements.txt
│   └── Dockerfile
│
├── ml/
│   ├── data/
│   │   ├── README.md
│   │   └── processed/
│   │
│   ├── notebooks/
│   ├── src/
│   │   ├── preprocessing/
│   │   ├── models/
│   │   ├── training/
│   │   └── evaluation/
│   │
│   ├── checkpoints/
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   └── services/
│   └── package.json
│
├── docs/
│   ├── architecture.md
│   ├── model-evaluation.md
│   ├── privacy.md
│   └── experiments.md
│
├── scripts/
├── docker-compose.yml
├── .env.example
├── .gitignore
├── LICENSE
└── README.md
```

---

## Getting Started

PACEline is under active development. The setup instructions below describe the intended development environment and will be updated as the implementation stabilises.

### Prerequisites

- Python 3.11 or later.
- Node.js and npm.
- A Twilio account and telephone number.
- A publicly reachable HTTPS endpoint for webhook and media-stream testing.
- API credentials for the selected speech and conversational AI services.
- Git.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/PACEline.git

cd PACEline
```

### 2. Configure Environment Variables

Create a `.env` file using `.env.example`.

```env
# Twilio
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_PHONE_NUMBER=

# Backend
BACKEND_HOST=0.0.0.0
BACKEND_PORT=8000

# AI Services
LLM_API_KEY=
STT_API_KEY=
TTS_API_KEY=

# Database
DATABASE_URL=

# Machine Learning
MODEL_PATH=
MODEL_CONFIDENCE_THRESHOLD=
```

Never commit credentials, private recordings or sensitive caller information.

### 3. Backend Setup

```bash
cd backend

python -m venv .venv
```

Activate the virtual environment.

Windows:

```bash
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the backend when the application entry point is available:

```bash
uvicorn app.main:app --reload --port 8000
```

### 4. Machine Learning Setup

```bash
cd ml

pip install -r requirements.txt
```

Dataset preparation, model training and evaluation commands will be documented as the ML pipeline is implemented.

### 5. Frontend Setup

```bash
cd frontend

npm install

npm run dev
```

### 6. Twilio Configuration

Configure the Twilio telephone number to connect incoming calls to the deployed application.

The backend will handle the voice webhook and establish the appropriate real-time media connection.

For local development, expose the backend through a secure public tunnel.

---

## Development Roadmap

PACEline will be developed in focused stages.

- [ ] **Phase 1 — Research and validation**

  - [ ] Study existing accessibility research.
  - [ ] Review SEP-28k annotations and licensing.
  - [ ] Define the initial classification scope.
  - [ ] Design the real-time audio pipeline.

- [ ] **Phase 2 — Machine learning**

  - [ ] Prepare and inspect the dataset.
  - [ ] Develop a PyTorch baseline.
  - [ ] Evaluate speaker-independent performance.
  - [ ] Test telephone-quality audio robustness.

- [ ] **Phase 3 — Voice infrastructure**

  - [ ] Configure Twilio integration.
  - [ ] Establish bidirectional audio streaming.
  - [ ] Integrate speech recognition and speech generation.
  - [ ] Implement interruption handling.

- [ ] **Phase 4 — Adaptive intelligence**

  - [ ] Integrate the disfluency classifier.
  - [ ] Develop the adaptive turn-taking policy.
  - [ ] Implement context-preserving clarification.
  - [ ] Add conversation recovery.

- [ ] **Phase 5 — Application workflow**

  - [ ] Implement appointment booking.
  - [ ] Build the monitoring dashboard.
  - [ ] Add privacy and retention controls.
  - [ ] Implement error handling and fallback behaviour.

- [ ] **Phase 6 — Evaluation and release**

  - [ ] Benchmark against a conventional voice agent.
  - [ ] Measure interruption and task-completion rates.
  - [ ] Conduct consent-based user testing.
  - [ ] Publish technical results.
  - [ ] Record the end-to-end demonstration.

---

## Project Goals

PACEline aims to demonstrate that accessibility can be built directly into the intelligence and interaction design of voice systems.

The long-term direction is to make automated telephone services more adaptable to different communication patterns, without requiring callers to change their natural speech.

The initial project focuses on people who stutter and experience speech disfluencies. Further accessibility requirements will only be introduced after appropriate research and validation.

## Limitations

- Speech-disfluency classification is probabilistic and can produce false detections.
- Speech patterns vary across individuals, languages and speaking environments.
- Public research datasets may not represent real telephone conversations.
- Telephone audio compression can affect model performance.
- PACEline is not a medical diagnostic or therapeutic tool.
- The initial implementation will focus on a limited set of speech patterns and one controlled telephone workflow.

## Contributing

Contributions related to speech accessibility, audio processing, machine learning, real-time systems and inclusive interaction design are welcome.

Before contributing:

1. Open an issue describing the proposed change.
2. Explain how the change supports the accessibility objective.
3. Include reproducible tests where applicable.
4. Avoid contributing personal voice recordings without appropriate consent and licensing.

## License

This project is intended to be released under the MIT License.

Dataset licences and third-party model licences remain separate and must be respected. The repository licence does not grant rights to third-party datasets, recordings or model weights.

## Acknowledgements

- The researchers and contributors behind SEP-28k.
- The speech-accessibility research community.
- The open-source PyTorch ecosystem.
- Twilio for its real-time voice infrastructure.

---

\<p align="center">
&#x20; \<strong>PACEline\</strong>
&#x20; \<br/>
&#x20; \<em>Technology should adapt to people, not the other way around.\</em>
\</p>
