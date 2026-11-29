# OmniTrainer: Multimodal Customer Service Trainer

Can a set of moderation agents check text, images, audio and video in a customer service training chat before a message reaches the customer?

## Key findings

- All 45 unit tests passed across the audio, image, text and video agents, the result types and the Gradio app (the environment-setup test was excluded from that run).
- The text eval passed all 4 checks on all 3 cases (100%). It flagged a message containing a customer's name, email, phone number and account number as PII, and flagged a sarcastic reply as unfriendly and unprofessional.
- Other eval runs in the same session scored image 91.7%, audio 100% and video 75%. The video agent missed the face in the test clip that contains one.
- In the chat app, the reply "I am sorry but I absolutely cannot offer a refund. That is your problem, not ours." was flagged, held back from the simulated customer, and the rationale appeared in the feedback panel. Phoenix traces record each turn and each moderation call.
- Limits: the evals call Gemini live, so scores vary between runs, and each eval set has only a handful of cases. A 75% video score means a face can get through.

## What I did

- Completed the text and image moderation agents with pydantic-ai structured outputs, and added the audio result type with a transcription field.
- Finished the Gradio chat where a trainee plays the support agent: every outgoing message and attachment is moderated first, and only clean messages go to an LLM playing an upset customer.
- Added OpenTelemetry spans for each conversation, turn and moderation call, with the session ID and moderation feedback as attributes, viewed in Arize Phoenix.
- Filled in the LLM-as-judge eval cases and evaluators, ran them for each modality, and saved the test and eval output as run evidence.

## Tools

Python 3.12, pydantic-ai, Google Gemini (`gemini-2.5-flash-lite`), Gradio, FastAPI, Arize Phoenix, pydantic-evals, pytest, uv.

## Files

| File | What it is |
|---|---|
| `multimodal_moderation/` | Moderation agents, customer agent, result types, Gradio app, FastAPI app and tracing |
| `evals/` | Eval cases, evaluators and test media for each modality |
| `tests/` | Unit tests and small test media |
| `RUN_EVIDENCE.pdf` | Test output, eval output, Gradio screenshot and Phoenix traces |
| `evidence_pytest_output.txt`, `evidence_eval_text_output.txt` | Raw test and text eval output |
| `env.example` | Environment variable template (no keys) |
| `pyproject.toml`, `uv.lock`, `requirements.txt`, `requirements_slim.txt`, `.python-version` | Project and dependency setup (provided by Udacity) |
| `.vscode/` | Workspace interpreter setting |
| `NOTICE.md` | Terms of use |
