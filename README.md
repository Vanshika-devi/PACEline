<p align="center">

# PACEline
### Voice AI That Listens at Your Pace.

</p>

<p align="center">
  <strong>An adaptive, accessibility-first voice AI system for more inclusive telephone conversations.</strong>
  <br />
  Real-Time Voice AI · Speech Disfluency Detection · Adaptive Turn-Taking · Conversational Recovery
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/Twilio-Voice%20Infrastructure-F22F46?logo=twilio&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-In%20Development-orange" />
</p>

---

## 1. Overview

Traditional voice AI systems are designed around fluent, continuous, and predictable speech.

But not everyone communicates in the same way.

People who stutter or experience speech disfluencies may use repetitions, prolonged sounds, blocks, and extended pauses while speaking. Conventional automated voice systems can mistake these patterns for the end of an utterance, misinterpret spoken words, interrupt callers, or repeatedly request that they start again.

**PACEline addresses this accessibility gap by adapting the voice agent to the speaker instead of expecting the speaker to adapt to the machine.**

PACEline is a real-time, telephone-based AI system that combines speech-disfluency-aware audio processing, adaptive conversational timing, and context-preserving recovery to make automated voice interactions more inclusive.

Its central objective is simple:

> Build a voice agent that recognises when someone may need more time, listens without unnecessary interruption, and recovers intelligently when speech recognition fails.

## 2. The Problem

Conventional voice assistants often assume that:

- Speech will be delivered fluently and continuously.
- Pauses indicate that the speaker has finished.
- Repeated sounds or words are recognition errors.
- Every caller can respond within a fixed time window.
- A misunderstood sentence should simply be repeated.

These assumptions create multiple accessibility barriers.

### Problem 1 — Premature speech interruption

Automated systems may interpret pauses, blocks, or prolonged sounds as the end of a caller's turn.

Consequently, callers can be interrupted before completing their thoughts.

### Problem 2 — Speech recognition failures

Repetitions, prolongations, blocks, and other disfluencies can reduce recognition reliability and cause important parts of a spoken request to be lost or misinterpreted.

### Problem 3 — Inadequate conversational recovery

When a voice assistant misunderstands someone, it may request the entire sentence again, discard previous context, or restart the interaction.

This increases the effort required to complete even a simple task.

### The underlying problem

These are not isolated failures. They are connected consequences of voice systems that are insufficiently adaptable to different speech patterns.

**PACEline aims to address the entire interaction cycle: listening, understanding, and responding.**

## 3. Our Solution

PACEline introduces three integrated intelligence layers.

| Layer | Responsibility | Approach |
|---|---|---|
| Listen | Analyse incoming speech patterns | PyTorch-based audio classification |
| Understand | Process speech and preserve conversational context | Speech recognition and contextual processing |
| Adapt | Decide when and how to respond | Adaptive turn-taking and recovery policies |

### A. Disfluency-aware speech processing

A PyTorch model analyses incoming audio for selected speech-disfluency patterns, including:

- Sound and syllable repetitions.
- Word repetitions.
- Prolonged sounds.
- Blocks and extended speech pauses.

The model produces predictions and confidence estimates that can inform the conversation policy.

It is not intended to diagnose stuttering or determine a caller's medical condition.

### B. Adaptive turn-taking

Instead of relying exclusively on fixed silence thresholds, PACEline combines audio observations, speech-recognition information, and conversation state to decide whether the caller may still be speaking.

Possible responses include:

- Allowing additional speaking time.
- Avoiding premature interruption.
- Providing brief reassurance when appropriate.
- Waiting for clearer evidence that the caller has finished.

### C. Context-aware conversational recovery

When recognition is uncertain, PACEline aims to preserve what has already been understood.

Instead of repeatedly asking callers to repeat an entire request, it can:

- Identify the uncertain portion.
- Ask a focused clarification question.
- Confirm important details before taking action.
- Preserve previously understood information.

The system must never guess critical information such as names, dates, or appointment details.

## 4. Example Interaction

**Scenario:** A caller wants to book an appointment.

| Conventional voice assistant | PACEline |
|---|---|
| Caller: "I... I need to book a..." | Caller: "I... I need to book a..." |
| Agent: "Sorry, I didn't understand." | Agent: "Take your time. I'm listening." |
| Caller must repeat the request. | Caller completes the request. |
| Conversation may lose context. | Previously understood context is preserved. |
| Caller experiences unnecessary friction. | Agent adapts its conversational timing. |

The objective is not to make someone speak differently.

It is to make the automated system respond more appropriately.

## 5. System Architecture

```mermaid
flowchart TD
    A[Caller] --> B[Twilio Phone Number]
    B --> C[Twilio Media Streams]
    C --> D[FastAPI Audio Gateway]

    D --> E[Audio Preprocessing]
    E --> F[PyTorch Disfluency Detection]

    D --> G[Speech Recognition]
    F --> H[Adaptive Conversation Engine]
    G --> H

    H --> I[Conversation State Manager]
    I --> J{Response Decision}

    J -->|Continue Listening| D
    J -->|Clarification Needed| K[Context-Aware Recovery]
    J -->|Caller Finished| L[AI Agent]

    K --> D
    L --> M[Appointment Booking Workflow]
    M --> N[Response Generation]
    N --> O[Twilio Audio Output]
    O --> A
```

### Architectural components

**1. Telephony Layer**

- Twilio phone number.
- Bidirectional Media Streams.
- Real-time audio transport.
- Call lifecycle management.

**2. Audio Processing Layer**

- Audio decoding and preprocessing.
- Sample-rate conversion.
- Audio segmentation.
- Feature extraction.
- PyTorch inference.

**3. Speech Intelligence Layer**

- Speech recognition.
- Disfluency detection.
- Partial transcript handling.
- Confidence-aware processing.

**4. Adaptive Conversation Engine**

- Dynamic waiting policies.
- Interruption prevention.
- Conversation state management.
- Context-preserving clarification.
- Graceful fallback behaviour.

**5. Application Layer**

- Appointment-booking workflow.
- Input validation.
- Confirmation handling.
- Transaction persistence.

## 6. Machine Learning Component

### PyTorch-based speech-disfluency detection

The ML component is designed to identify acoustic patterns associated with selected speech disfluencies.

**Initial classification targets:**

| Class | Description |
|---|---|
| Sound repetition | Repetition of an individual sound |
| Word repetition | Repetition of a word or syllable |
| Prolongation | Extended production of a sound |
| Block | A disruption or interruption in speech production |
| Other / uncertain | Speech that does not confidently fit the selected categories |

The initial model will be deliberately scoped to distinguishable event categories rather than claim complete speech-disorder recognition.

### Proposed model pipeline

```text
Incoming Audio
      |
      v
Audio Normalization
      |
      v
Segmentation
      |
      v
Acoustic Feature Extraction
      |
      v
PyTorch Model
      |
      v
Disfluency Predictions
      |
      v
Confidence Estimation
      |
      v
Adaptive Conversation Policy
```

### Initial model architecture

The architecture will be selected through experimentation.

Potential components include:

- Log-Mel spectrograms for acoustic representation.
- CNN-based feature extraction.
- Temporal modelling for sequential speech patterns.
- A classification head for selected disfluency categories.

A compact CNN or CNN-based temporal model will be considered first to keep inference practical.

### Dataset

**SEP-28k — Stuttering Events in Podcasts**

SEP-28k is a research dataset containing approximately 28,000 audio segments annotated for stuttering-related events.

It provides a starting point for investigating:

- Repetitions.
- Prolongations.
- Blocks.
- Other speech events.

Dataset availability, annotation scope, licensing, and underlying audio access must be verified before use. The dataset's CC BY-NC 4.0 terms require particular attention before distributing trained weights or using it in commercial contexts.

Dataset reference:

https://github.com/apple/ml-stuttering-events

### Model evaluation

The model will be evaluated using:

- Precision.
- Recall.
- Macro F1-score.
- Per-class performance.
- Confusion matrix.
- Inference latency.

Speaker-separated evaluation will be prioritised to reduce speaker leakage between training and test data.

Additional testing will investigate the effect of telephone-quality audio, including 8 kHz sampling and μ-law encoding.

**Important:** Disfluency detection alone cannot determine whether a person has finished speaking. It is one signal within a broader turn-taking system.

## 7. Adaptive Conversation Engine

The adaptive engine connects the ML model with the actual voice interaction.

Its purpose is to make the agent's behaviour responsive to the caller's speech rather than relying on a single fixed endpointing threshold.

### Example decision logic

```python
def decide_next_action(
    speech_confidence,
    disfluency_confidence,
    silence_duration,
    conversation_state
):
    if conversation_state == "awaiting_confirmation":
        return "WAIT_OR_CONFIRM"

    if speech_confidence < 0.4:
        return "REQUEST_CLARIFICATION"

    if disfluency_confidence > 0.7:
        return "ALLOW_ADDITIONAL_TIME"

    if silence_duration < 1.5:
        return "CONTINUE_LISTENING"

    return "PROCESS_UTTERANCE"
```

This is illustrative policy logic, not the final production algorithm.

The actual implementation will use temporal evidence, model calibration, recognition state, configurable waiting limits, and explicit caller controls.

### Design principles

- Never treat a single model prediction as definitive.
- Do not confuse every pause with a speech block.
- Avoid excessive reassurance or unnatural agent responses.
- Allow callers to request more time.
- Keep a maximum safety timeout to prevent indefinite waiting.
- Preserve conversation context across clarification attempts.

## 8. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main backend and ML language |
| PyTorch | Speech-disfluency detection |
| FastAPI | Asynchronous application backend |
| Twilio Media Streams | Real-time telephone audio |
| WebSockets | Bidirectional audio communication |
| Speech recognition | Transcription and partial transcripts |
| LLM | Conversational reasoning and workflow interaction |
| PostgreSQL | Appointment and application data |
| React | Optional monitoring and evaluation dashboard |
| Docker | Reproducible deployment and services |
| Pytest | Backend and model integration testing |

The exact speech-recognition and text-to-speech providers will be selected based on latency, compatibility, privacy, and cost.

## 9. Privacy and Responsible AI

PACEline processes voice data, which can contain sensitive personal information.

Privacy is therefore a core architectural requirement.

### Privacy principles

**No permanent voice recording by default**

Raw call audio should be processed in memory and discarded after the relevant processing stage.

**No speaker identification**

PACEline does not need to identify callers by their voice.

**No medical diagnosis**

The model detects selected acoustic patterns. It must not label a caller as having a speech disorder.

**Minimal data collection**

Only information required to complete the caller's requested workflow should be retained.

**No public voice profiles**

Voice samples and individual speech characteristics must never be exposed through a public interface.

**Explicit consent**

Any additional recording or research-data collection requires informed consent and an appropriate retention policy.

**Human control**

Callers should have access to repetition, keypad input, and other ways of completing the interaction.

### Responsible model behaviour

The system must be designed to avoid treating its predictions as facts about an individual.

Low-confidence predictions should result in conservative behaviour rather than aggressive intervention.

## 10. Evaluation Strategy

PACEline will be evaluated against a conventional voice-agent baseline using the same test scenarios.

| Metric | What it measures |
|---|---|
| Premature interruption rate | How frequently the agent interrupts before the caller has finished |
| Disfluency detection F1 | Quality of the PyTorch model |
| Recognition error rate | Accuracy of recognised speech |
| Recovery success rate | How often the agent recovers without restarting |
| Task completion rate | Whether the caller completes the intended workflow |
| Response latency | Time taken to respond after the caller finishes |
| Caller effort | Repetitions and clarification requests required |

### Key experiment

Compare two agents:

1. A baseline voice agent using conventional turn-taking.
2. PACEline using disfluency-aware audio processing and adaptive conversation policies.

The same controlled scenarios should be used for both.

The objective is to establish whether adaptive processing reduces premature interruptions without creating excessive response delays or unnecessary false detections.

No performance improvement will be claimed without measured experimental results.

## 11. Demonstration Workflow

The initial demonstration will use an appointment-booking workflow.

1. The caller dials the PACEline Twilio number.
2. The agent introduces itself and explains that the caller can take their time.
3. The caller makes a request using a speech pattern containing repetitions or pauses.
4. The PyTorch model processes the audio.
5. The conversation engine adjusts its turn-taking behaviour.
6. The caller completes the request.
7. If any information remains uncertain, the agent asks a focused clarification question.
8. The booking is completed and confirmed.

The demonstration will include a comparison with a baseline agent to make the accessibility improvement observable.

## 12. Project Roadmap

### Phase 1 — Research and validation

- [ ] Study speech-disfluency research.
- [ ] Verify SEP-28k licensing and audio availability.
- [ ] Define the model's initial classification scope.
- [ ] Establish a conventional voice-agent baseline.
- [ ] Define privacy and consent requirements.

### Phase 2 — Machine learning

- [ ] Prepare the permitted training data.
- [ ] Build audio preprocessing pipeline.
- [ ] Implement a PyTorch baseline classifier.
- [ ] Train and evaluate the model.
- [ ] Perform speaker-separated validation.
- [ ] Test inference on telephone-quality audio.

### Phase 3 — Twilio integration

- [ ] Configure the Twilio voice number.
- [ ] Implement bidirectional Media Streams.
- [ ] Build FastAPI WebSocket audio handling.
- [ ] Implement audio preprocessing and streaming.
- [ ] Integrate speech recognition and speech generation.
- [ ] Handle interruptions and call lifecycle events.

### Phase 4 — Adaptive intelligence

- [ ] Implement adaptive waiting policies.
- [ ] Integrate model predictions into turn-taking.
- [ ] Implement context-preserving clarification.
- [ ] Add safe fallbacks and caller controls.
- [ ] Test different speech scenarios.

### Phase 5 — Complete application

- [ ] Implement appointment booking.
- [ ] Add persistence and input validation.
- [ ] Implement privacy-conscious logging.
- [ ] Add monitoring and latency measurements.
- [ ] Perform end-to-end testing.

### Phase 6 — Hackathon submission

- [ ] Deploy a publicly accessible demonstration.
- [ ] Prepare a live-call test number.
- [ ] Publish source code under an open-source licence.
- [ ] Write technical documentation.
- [ ] Record a demonstration video under three minutes.
- [ ] Publish measured evaluation results.

## 13. Repository Structure

```text
paceline/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── telephony/
│   │   ├── audio/
│   │   ├── speech/
│   │   ├── conversation/
│   │   ├── workflows/
│   │   ├── privacy/
│   │   └── main.py
│   │
│   └── tests/
│
├── ml/
│   ├── datasets/
│   ├── preprocessing/
│   ├── features/
│   ├── models/
│   ├── training/
│   ├── evaluation/
│   └── inference/
│
├── frontend/
│   ├── src/
│   └── public/
│
├── experiments/
│   ├── baseline/
│   ├── adaptive/
│   └── results/
│
├── docs/
│   ├── architecture.md
│   ├── model-card.md
│   ├── privacy.md
│   └── evaluation.md
│
├── scripts/
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## 14. Getting Started

PACEline is under development. The following setup describes the intended development environment; individual integrations will become available as their implementation is completed.

### Prerequisites

- Python 3.11 or later.
- Git.
- A Twilio account and configured voice number.
- A publicly reachable HTTPS endpoint for Twilio webhooks.
- API credentials for the selected speech services.

### Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/paceline.git

cd paceline
```

### Create a virtual environment

```bash
python -m venv .venv
```

Windows:

```powershell
.venv\Scripts\activate
```

Linux/macOS:

```bash
source .venv/bin/activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Configure environment variables

Create a `.env` file based on `.env.example`.

```env
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_PHONE_NUMBER=

DATABASE_URL=

SPEECH_API_KEY=
LLM_API_KEY=

ENVIRONMENT=development
```

Never commit credentials or private call data.

### Start the backend

```bash
uvicorn app.main:app --reload
```

The exact application entry point may change as the repository structure evolves.

## 15. Research and References

- **SEP-28k: A Dataset for Stuttering Event Detection**  
  https://github.com/apple/ml-stuttering-events

- **CHI research on voice assistants and people who stutter**  
  https://doi.org/10.1145/3544548.3580782

- **Twilio Media Streams documentation**  
  https://www.twilio.com/docs/voice/media-streams

- **Twilio Conversation Relay documentation**  
  https://www.twilio.com/docs/voice/conversationrelay

Research and dataset licensing should be reviewed before redistributing data, model weights, or derived assets.

## 16. Why PACEline?

Accessibility should not depend on how quickly someone can speak.

A voice interface should be able to accommodate different communication patterns without making users feel that their speech is a problem to be corrected.

PACEline explores a different approach to voice AI: systems that listen more carefully, respond more thoughtfully, and adapt their behaviour to the person using them.

**The goal is not to change the speaker. It is to improve the listener.**

---

<p align="center">
  <strong>PACEline — Voice AI That Listens at Your Pace.</strong>
  <br />
  Building more inclusive conversations, one interaction at a time.
</p>

<p align="center">
  Built with accessibility, responsible AI, and real-time voice engineering in mind.
</p>
