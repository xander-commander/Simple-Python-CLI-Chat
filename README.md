# Simple Python CLI Chat

A small Python project that builds a terminal-based assistant in three stages: a single API request, interactive input with token-usage reporting, and a conversation loop with a model-selected exit function.

## Stages

| File | What it adds |
| --- | --- |
| [stage1.py](stage1.py) | Sends the fixed question “What are you?” to the OpenAI Chat Completions API and prints the reply. |
| [stage2.py](stage2.py) | Accepts a message from the terminal and prints the response plus a token-based cost estimate. |
| [stage3.py](stage3.py) | Maintains conversation history, loops over user messages, and offers an `end_conversation` function for the model to select when the user wants to stop. |

## Run locally

Use Python 3 and a virtual environment:

```sh
git clone https://github.com/xander-commander/Simple-Python-CLI-Chat.git
cd Simple-Python-CLI-Chat
python3 -m venv .venv
source .venv/bin/activate
python -m pip install openai python-dotenv
```

Create a local `.env` file:

```dotenv
OPENAI_API_KEY=your-openai-api-key
```

Choose a stage:

```sh
python stage1.py
python stage2.py
python stage3.py
```

For the interactive conversation, run `stage3.py`, type a message, and continue at each prompt. Ask to end the conversation to exercise the exit-function path; `Ctrl+C` also interrupts the process.

## Concepts covered

- Reading configuration from environment variables with `python-dotenv`.
- Calling an external API and extracting response content.
- Building a message history with system, user, and assistant roles.
- Inspecting token usage and calculating an estimate from configured constants.
- Defining a tool schema and responding to a returned function call.

## Implementation notes

All three scripts select `gpt-4o-mini` in the source. Stages 2 and 3 use hardcoded price constants for their displayed estimates; those constants are illustrative and should be checked against your provider's current pricing before using them for accounting. Stage 3 reports each request's estimate rather than a running session total.

This is a staged learning project. Dependencies are unpinned and no automated test suite is committed. Running the examples requires model access and makes external API calls using your configured key.
