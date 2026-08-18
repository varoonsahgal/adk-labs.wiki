<html><head></head><body><h1>Lab 1: Building Your First ADK Agent with Vocareum Gemini Models</h1><h2>Lab objectives</h2><p>In this lab, you will:</p><ul><li><p>Create and run a basic ADK agent</p></li><li><p>Implement and register a Python function tool</p></li><li><p>Inspect tool calls, events, and traces in the ADK Dev UI</p></li><li><p>Configure ADK to use a Vocareum-issued Gemini API key</p></li><li><p>Switch between supported Gemini models using an environment variable</p></li><li><p>Run the agent asynchronously with an <code inline="">InMemoryRunner</code></p></li><li><p>Examine the events generated during an agent invocation</p></li></ul><blockquote><p><strong>Important:</strong> This lab uses a Gemini API key issued by Vocareum. A Vocareum key starts with <code inline="">voc-</code> and must send requests to the Vocareum Gemini endpoint. Do not create a Google AI Studio key for this lab.</p></blockquote><h2>1.1 Introduction</h2><p>The Agent Development Kit, or ADK, turns a language model into an agent by combining:</p><ul><li><p>A model</p></li><li><p>Instructions</p></li><li><p>Tools</p></li><li><p>A runtime that coordinates the interaction</p></li></ul><p>In this lab, you will build a small <strong>city assistant</strong> that answers questions about the current time in a city.</p><p>A language model does not have access to a live clock. Instead, the agent will call a Python function that returns the time and then use the model to present the result naturally.</p><p>You will run the agent from the terminal, explore it through the ADK Dev UI, switch its configured Gemini model, and invoke it from your own Python code.</p><h2>1.2 Framework and Tools</h2><h3>Google ADK</h3><p>This lab uses:</p><ul><li><p><code inline="">LlmAgent</code> to define the agent</p></li><li><p><code inline="">Gemini</code> to configure the model and Vocareum endpoint</p></li><li><p>A Python function as an agent tool</p></li><li><p><code inline="">adk run</code> to start a terminal session</p></li><li><p><code inline="">adk web</code> to open the ADK Dev UI</p></li><li><p><code inline="">InMemoryRunner</code> to run the agent from Python</p></li><li><p>Session events to inspect model calls, tool calls, and final responses</p></li></ul><h3>Astral UV</h3><p>Each lab is a <code inline="">uv</code> project.</p><p>You will use:</p><pre><code class="language-bash">uv sync</code></pre><p>to install the dependencies defined in <code inline="">pyproject.toml</code>, and:</p><pre><code class="language-bash">uv run</code></pre><p>to run commands inside the project’s managed environment.</p><h2>1.3 Scenario</h2><p>You are building a travel-support assistant for a company with offices around the world.</p><p>The first requested capability is simple: someone should be able to ask for the current time in an office city and receive a clear response.</p><p>A plain model call cannot answer this reliably because the model does not have access to a clock. An agent can call a tool that retrieves the time and then use the model to explain the result naturally.</p><h2>1.4 Project Structure</h2><pre><code class="language-text">building-a-first-adk-agent/
├── city_assistant/
│   ├── __init__.py
│   └── agent.py
├── challenge1_demo.py
├── run_async_demo.py
├── solutions/
│   ├── city_assistant/
│   ├── challenge1_agent.py
│   └── run_async_demo.py
└── pyproject.toml</code></pre><p>The files have the following purposes:</p>
File | Purpose
-- | --
city_assistant/agent.py | Defines the tool and the root agent
run_async_demo.py | Runs the agent asynchronously from Python
challenge1_demo.py | Runs the challenge using session state
solutions/ | Contains completed reference solutions
pyproject.toml | Defines the project and its dependencies

<h2>1.11 Explore Further</h2><p>After completing the core lab, try one or more of the following:</p><ul><li><p>Add a second tool for weather or currency information</p></li><li><p>Observe how the agent chooses between multiple tools</p></li><li><p>Try the <code inline="">LiteLlm</code> connector with a supported non-Gemini model</p></li><li><p>Examine a multi-step invocation in the ADK trace view</p></li><li><p>Reuse a session across multiple messages</p></li><li><p>Add validation to the tool’s input or output</p></li></ul><h2>1.12 Key Takeaways</h2><ul><li><p>An agent combines a model, instructions, tools, and a runtime.</p></li><li><p>A function becomes useful to an agent when it has a clear name, docstring, type hints, and structured output.</p></li><li><p>A Vocareum key begins with <code inline="">voc-</code> and is different from a Google AI Studio key.</p></li><li><p>The key and endpoint must match:</p></li></ul><pre><code class="language-text">voc- key → https://gemini.vocareum.com</code></pre><ul><li><p>A valid key can appear invalid when a request is sent to the wrong endpoint.</p></li><li><p>Passing only a model-name string is not enough when a custom endpoint is required.</p></li><li><p>A <code inline="">Gemini</code> object can carry both the model and base URL:</p></li></ul><pre><code class="language-python">Gemini(
    model=os.getenv("ADK_MODEL"),
    base_url=os.getenv("GOOGLE_GEMINI_BASE_URL"),
)</code></pre><ul><li><p>Model selection belongs in configuration, allowing the model to change without rewriting agent logic.</p></li><li><p><code inline="">adk run</code> and <code inline="">adk web</code> manage much of the runtime automatically.</p></li><li><p>A standalone Python script must load <code inline="">.env</code> before importing code that reads those environment variables.</p></li><li><p><code inline="">InMemoryRunner</code> executes the agent, while the session stores the conversation context.</p></li><li><p>One agent invocation can produce several events: model requests, tool calls, tool results, and a final response.</p></li><li><p><code inline="">event.is_final_response()</code> identifies the response intended for the user.</p></li></ul><p>A useful way to remember the lab is:</p><blockquote><p><strong>Configure the endpoint, equip the agent, run the events.</strong></p></blockquote></body></html>I found and corrected one additional issue during the second review: in `run_async_demo.py`, `load_dotenv()` must run before `root_agent` is imported. Otherwise, the agent can be created before the Vocareum key and base URL are available.

The use of `Gemini(model=..., base_url=...)`, `InMemoryRunner`, explicit session creation, and asynchronous event iteration aligns with current ADK patterns. [[Google ADK source](https://github.com/google/adk-python)](https://github.com/google/adk-python), [[Google ADK project structure](https://google.github.io/agents-cli/guide/project-structure/)](https://google.github.io/agents-cli/guide/project-structure/).

# Lab 1: Building Your First ADK Agent with Vocareum Gemini Models

## Lab objectives

In this lab, you will:

* Create and run a basic ADK agent
* Implement and register a Python function tool
* Inspect tool calls, events, and traces in the ADK Dev UI
* Configure ADK to use a Vocareum-issued Gemini API key
* Switch between supported Gemini models using an environment variable
* Run the agent asynchronously with an `InMemoryRunner`
* Examine the events generated during an agent invocation

> **Important:** This lab uses a Gemini API key issued by Vocareum. A Vocareum key starts with `voc-` and must send requests to the Vocareum Gemini endpoint. Do not create a Google AI Studio key for this lab.

## 1.1 Introduction

The Agent Development Kit, or ADK, turns a language model into an agent by combining:

* A model
* Instructions
* Tools
* A runtime that coordinates the interaction

In this lab, you will build a small **city assistant** that answers questions about the current time in a city.

A language model does not have access to a live clock. Instead, the agent will call a Python function that returns the time and then use the model to present the result naturally.

You will run the agent from the terminal, explore it through the ADK Dev UI, switch its configured Gemini model, and invoke it from your own Python code.

## 1.2 Framework and Tools

### Google ADK

This lab uses:

* `LlmAgent` to define the agent
* `Gemini` to configure the model and Vocareum endpoint
* A Python function as an agent tool
* `adk run` to start a terminal session
* `adk web` to open the ADK Dev UI
* `InMemoryRunner` to run the agent from Python
* Session events to inspect model calls, tool calls, and final responses

### Astral UV

Each lab is a `uv` project.

You will use:

```bash
uv sync
```

to install the dependencies defined in `pyproject.toml`, and:

```bash
uv run
```

to run commands inside the project’s managed environment.

## 1.3 Scenario

You are building a travel-support assistant for a company with offices around the world.

The first requested capability is simple: someone should be able to ask for the current time in an office city and receive a clear response.

A plain model call cannot answer this reliably because the model does not have access to a clock. An agent can call a tool that retrieves the time and then use the model to explain the result naturally.

## 1.4 Project Structure

```text
building-a-first-adk-agent/
├── city_assistant/
│   ├── __init__.py
│   └── agent.py
├── challenge1_demo.py
├── run_async_demo.py
├── solutions/
│   ├── city_assistant/
│   ├── challenge1_agent.py
│   └── run_async_demo.py
└── pyproject.toml
```

The files have the following purposes:

| File                      | Purpose                                   |
| ------------------------- | ----------------------------------------- |
| `city_assistant/agent.py` | Defines the tool and the root agent       |
| `run_async_demo.py`       | Runs the agent asynchronously from Python |
| `challenge1_demo.py`      | Runs the challenge using session state    |
| `solutions/`              | Contains completed reference solutions    |
| `pyproject.toml`          | Defines the project and its dependencies  |

You will edit:

* `city_assistant/agent.py`
* `run_async_demo.py`

You should not modify:

* `city_assistant/__init__.py`
* `pyproject.toml`

> The lab files do not include `.env.example`. You will create `.env` manually.

## 1.5 Problem Statement

**Time allocation:** 70–85 minutes

**Objective:** Build and run an ADK agent that answers time-related questions by calling a Python tool, inspect its behavior in the Dev UI, switch its configured Gemini model, and invoke it asynchronously with an `InMemoryRunner`.

By the end of the lab, your agent should:

* Call `get_current_time` for time-related questions
* Return time information in natural language
* Handle unsupported cities gracefully
* Authenticate with a Vocareum-issued Gemini key
* Send requests to the Vocareum Gemini endpoint
* Allow model selection through `ADK_MODEL`
* Run from your own asynchronous Python script

## 1.6 Use Your Vocareum API Key

Your Gemini API key has already been issued through Vocareum.

It begins with:

```text
voc-
```

You do not need to visit Google AI Studio or create an `AIza` key.

Keep your key private:

* Do not paste it into chat
* Do not share it
* Do not commit it to Git
* Do not include it in screenshots

## 1.7 Getting Started

### Step 1: Open the lab directory

Open a terminal and change to the lab directory:

```bash
cd LabFiles/building-a-first-adk-agent
```

### Step 2: Install the dependencies

Run:

```bash
uv sync
```

This creates or updates the project’s managed environment and installs the dependencies defined in `pyproject.toml`.

The project installs `litellm` alongside ADK. You do not need LiteLLM for the core lab. It supports an optional connector that can be explored later.

The project excludes `litellm` versions `1.82.7` and `1.82.8` because those releases were involved in a PyPI supply-chain compromise. Do not remove or relax that exclusion.

### Step 3: Create `.env`

The lab files do not include `.env.example`, so this command will not work:

```bash
cp .env.example .env
```

Instead, create a file named `.env` in the root of the lab directory.

Your project should look like this:

```text
building-a-first-adk-agent/
├── .env
├── city_assistant/
├── pyproject.toml
└── run_async_demo.py
```

Add the following settings to `.env`:

```env
GOOGLE_GENAI_USE_VERTEXAI=FALSE
GOOGLE_API_KEY=your_vocareum_key_here
GOOGLE_GEMINI_BASE_URL=https://gemini.vocareum.com
ADK_MODEL=gemini-3.6-flash
```

Replace:

```text
your_vocareum_key_here
```

with your actual `voc-` key.

Do not add spaces or quotation marks around the values.

The following setting is essential:

```env
GOOGLE_GEMINI_BASE_URL=https://gemini.vocareum.com
```

Without it, ADK may send the request to Google’s default Gemini endpoint. Google’s endpoint does not recognize a Vocareum-issued key, so it may incorrectly report:

```text
API key not valid
```

In that situation, the key may be valid—the request is simply being sent to the wrong endpoint.

### Step 4: Open the starter agent

Open:

```text
city_assistant/agent.py
```

This file contains:

* Imports
* A partly completed `get_current_time` function
* A `root_agent` definition
* Sections marked with `# YOUR CODE HERE`

You will complete the tool and configure the agent to use the Vocareum endpoint.

## 1.8 Core Lab: Build the City Assistant

### 1.8.1 Write the Agent

#### Step 1: Import the Gemini class

At the top of `city_assistant/agent.py`, confirm that `os` is imported:

```python
import os
```

Add the following import:

```python
from google.adk.models import Gemini
```

The `Gemini` class allows the agent configuration to include both:

* A model name
* A custom base URL

#### Step 2: Complete the `get_current_time` tool

Find the `get_current_time` function.

The function already receives a `city` string, defines a `known_times` dictionary, and creates a lowercase `city_key`.

ADK uses the function’s:

* Name
* Docstring
* Type hints

to explain the tool to the model.

Replace the `# YOUR CODE HERE - Step 2` placeholder so the function returns an error when the city is unavailable:

```python
if city_key not in known_times:
    return {
        "status": "error",
        "error_message": f"Time information is not available for {city}.",
    }
```

Otherwise, return the city’s time:

```python
return {
    "status": "success",
    "city": city,
    "time": known_times[city_key],
}
```

The completed section should look like this:

```python
if city_key not in known_times:
    return {
        "status": "error",
        "error_message": f"Time information is not available for {city}.",
    }

return {
    "status": "success",
    "city": city,
    "time": known_times[city_key],
}
```

ADK tools should return structured information. A dictionary containing a status and a human-readable message gives the model enough information to determine how it should respond.

#### Step 3: Configure the root agent

Find the `root_agent` definition.

The original model configuration may look similar to:

```python
model=os.getenv("ADK_MODEL", "gemini-flash-latest"),
```

This is not sufficient for a Vocareum-issued key because it specifies only the model name. It does not provide the Vocareum endpoint.

Replace the model configuration with a `Gemini` object.

Complete the `root_agent` definition using this structure:

```python
root_agent = LlmAgent(
    name="city_assistant",
    model=Gemini(
        model=os.getenv("ADK_MODEL", "gemini-3.6-flash"),
        base_url=os.getenv("GOOGLE_GEMINI_BASE_URL"),
    ),
    description="Answers questions about the current time in a city.",
    instruction=(
        "Use the get_current_time tool whenever the user asks for the time "
        "in a city. If the city is unavailable, apologize and explain that "
        "you do not have time information for that city."
    ),
    tools=[get_current_time],
)
```

The important part is:

```python
model=Gemini(
    model=os.getenv("ADK_MODEL", "gemini-3.6-flash"),
    base_url=os.getenv("GOOGLE_GEMINI_BASE_URL"),
),
```

This configuration reads:

* The model name from `ADK_MODEL`
* The Vocareum endpoint from `GOOGLE_GEMINI_BASE_URL`

## 1.8.2 Run and Explore the Agent

### Step 1: Run the agent in the terminal

From the lab directory, run:

```bash
uv run adk run city_assistant
```

Ask:

```text
What time is it in Tokyo?
```

Then ask:

```text
What about Berlin?
```

Type:

```text
exit
```

when you are ready to stop.

The exact wording will vary, but a successful conversation should look similar to:

```text
[user]: What time is it in Tokyo?
[city_assistant]: The current time in Tokyo is 5:30 AM.

[user]: What about Berlin?
[city_assistant]: I'm sorry, I don't have time information for Berlin.
```

**Validation checkpoint:** Confirm that:

* Paris, Tokyo, New York, and London return time information
* An unsupported city such as Berlin produces a polite response
* No API authentication errors appear
* No Python exceptions appear

### Step 2: Open the ADK Dev UI

Run:

```bash
uv run adk web
```

You should see output similar to:

```text
INFO:     Started server process [12345]
INFO:     Uvicorn running on http://127.0.0.1:8000
```

Open the displayed URL.

Then:

1. Select **city_assistant** from the upper-left menu.
2. Ask a time-related question.
3. Open the events panel.
4. Open the trace view.

**Validation checkpoint:** The events should show:

1. The user’s message
2. A call to `get_current_time`
3. The arguments passed to the tool
4. The dictionary returned by the tool
5. The agent’s final response

The trace view should show how long each part of the invocation took.

Press **Ctrl+C** in the terminal to stop the Dev UI.

### Step 3: Switch models

Open `.env` and change:

```env
ADK_MODEL=gemini-3.6-flash
```

to:

```env
ADK_MODEL=gemini-2.5-flash
```

Do not change or remove:

```env
GOOGLE_GEMINI_BASE_URL=https://gemini.vocareum.com
```

Run the agent again:

```bash
uv run adk run city_assistant
```

Ask another time-related question.

**Validation checkpoint:** The agent should continue working without requiring a Python code change.

The model name is configuration:

```env
ADK_MODEL=gemini-2.5-flash
```

The endpoint is separate configuration:

```env
GOOGLE_GEMINI_BASE_URL=https://gemini.vocareum.com
```

Do not use the following models in this lab:

```text
gemini-flash-latest
gemini-2.5-pro
```

`gemini-flash-latest` is blocked by the Vocareum policy used for this environment, and `gemini-2.5-pro` is retired on the endpoint used by the lab.

After testing, restore the default model if required:

```env
ADK_MODEL=gemini-3.6-flash
```

## 1.8.3 Run the Agent Asynchronously

The `adk` command-line interface manages the runtime for you. In this section, you will invoke the agent directly from Python using an `InMemoryRunner`.

This lets you observe the events generated during one agent invocation.

### Step 1: Open the script

Open:

```text
run_async_demo.py
```

### Step 2: Fix the environment-loading order

The `.env` file must be loaded before `root_agent` is imported.

If the file currently contains:

```python
from city_assistant.agent import root_agent

load_dotenv()
```

the order is incorrect.

Importing `root_agent` immediately constructs the Gemini model. If `.env` has not been loaded, the agent may be created without the Vocareum base URL.

Update the top of the file so it follows this order:

```python
import asyncio

from dotenv import load_dotenv
from google.adk.runners import InMemoryRunner
from google.genai import types

load_dotenv()

from city_assistant.agent import root_agent
```

The sequence is:

```text
Load .env → import the agent → run the agent
```

### Step 3: Review the runtime setup

The script should define values similar to:

```python
APP_NAME = "city_assistant_demo"
USER_ID = "student"
SESSION_ID = "async-session"
```

Inside `main()`, the script creates an in-memory runner:

```python
runner = InMemoryRunner(
    agent=root_agent,
    app_name=APP_NAME,
)
```

It also creates a session and a user message.

The session must exist before it is passed to `runner.run_async`. This explicit session-and-runner pattern is used throughout ADK’s Python examples. [[Google ADK source example](https://github.com/google/adk-python/blob/main/tests/unittests/testing_utils.py)](https://github.com/google/adk-python/blob/main/tests/unittests/testing_utils.py).

### Step 4: Process the events

Replace the `# YOUR CODE HERE - Step 4` placeholder with:

```python
async for event in runner.run_async(
    user_id=USER_ID,
    session_id=SESSION_ID,
    new_message=message,
):
    print(
        f"author={event.author} "
        f"final={event.is_final_response()}"
    )

    if event.is_final_response():
        print(event.content.parts[0].text)
```

This loop:

* Receives events one at a time
* Prints the author of each event
* Identifies the final response
* Prints the final response text

### Step 5: Confirm the script starts `main()`

At the bottom of the file, confirm that the following code is present:

```python
if __name__ == "__main__":
    asyncio.run(main())
```

Without this block, Python defines the `main()` function but never runs it.

### Step 6: Run the script

Run:

```bash
uv run run_async_demo.py
```

The exact number of events may vary. The output should look similar to:

```text
author=city_assistant final=False
author=city_assistant final=False
author=city_assistant final=True
The current time in Tokyo is 5:30 AM.
```

The non-final events usually represent:

* The model requesting a tool call
* The tool returning its result

The final event contains the response shown to the user.

**Validation checkpoint:** Confirm that:

* The script produces output
* More than one event may appear
* The last event reports `final=True`
* The final response text is printed
* No API authentication or endpoint error appears

**Reference solution:**

```text
solutions/run_async_demo.py
```

> When using the reference solution, confirm that it also calls `load_dotenv()` before importing `root_agent`.

### Extension

Send several messages while reusing the same session ID.

Observe how the session allows the agent to retain conversation context across multiple turns.

## 1.9 Challenge: Personalize the Agent with Session State

An agent instruction can contain placeholders that ADK fills using session state.

In this challenge, the assistant will greet the user by name.

### Goal

Update the agent’s instruction so it can greet a user whose name is stored in session state.

### Your task

Open:

```text
city_assistant/agent.py
```

Update the instruction so it includes:

```text
{user:name?}
```

The trailing `?` makes the value optional. The agent can still run when a user name is not available.

Keep the Vocareum model configuration unchanged:

```python
model=Gemini(
    model=os.getenv("ADK_MODEL", "gemini-3.6-flash"),
    base_url=os.getenv("GOOGLE_GEMINI_BASE_URL"),
),
```

Run the provided challenge:

```bash
uv run challenge1_demo.py
```

The response should look similar to:

```text
Hello Ada Lovelace! The current time in Paris is 10:30 PM.
```

**Validation checkpoint:** Confirm that the agent:

* Greets Ada Lovelace
* Answers the time question
* Continues using the Vocareum endpoint

**Reference solution:**

```text
solutions/challenge1_agent.py
```

If you use the reference solution, confirm that it still:

* Imports `Gemini`
* Reads `ADK_MODEL`
* Reads `GOOGLE_GEMINI_BASE_URL`
* Uses `gemini-3.6-flash` as the default model

## 1.10 Troubleshooting

| Symptom                                                | Likely cause and fix                                                                                                                                             |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `API key not valid` or `PERMISSION_DENIED`             | Confirm that `.env` contains the correct `voc-` key with no spaces or quotes. Then confirm that `GOOGLE_GEMINI_BASE_URL=https://gemini.vocareum.com` is present. |
| The error mentions `generativelanguage.googleapis.com` | The request is still going to Google’s default endpoint. Confirm that `agent.py` uses `Gemini(..., base_url=os.getenv("GOOGLE_GEMINI_BASE_URL"))`.               |
| `cp .env.example .env` fails                           | This is expected because `.env.example` is not included. Create `.env` manually.                                                                                 |
| `404` or model-not-found error                         | The configured model is unavailable. Use `gemini-3.6-flash` or `gemini-2.5-flash`.                                                                               |
| The script appears to hang with no output              | In `run_async_demo.py`, call `load_dotenv()` before importing `root_agent`. Also confirm the final `asyncio.run(main())` block is present.                       |
| `adk run city_assistant` cannot find the agent         | Change back to `LabFiles/building-a-first-adk-agent` before running the command.                                                                                 |
| **city_assistant** does not appear in the Dev UI       | Start `adk web` from the lab directory and confirm `city_assistant/__init__.py` still exists.                                                                    |
| The agent says `Tool not implemented yet.`             | Complete both return branches in `get_current_time`.                                                                                                             |
| The agent does not call the tool                       | Confirm the instruction tells it to use `get_current_time` and that `tools=[get_current_time]` is present.                                                       |
| `adk web` reports `address already in use`             | Stop the previous server with **Ctrl+C**, or run `uv run adk web --port 8001`.                                                                                   |
| `ModuleNotFoundError` appears                          | Run `uv sync` and use `uv run` instead of calling Python directly.                                                                                               |
| The final response is not printed                      | Confirm the loop checks `event.is_final_response()` and prints `event.content.parts[0].text`.                                                                    |
| The script defines `main()` but does nothing           | Add `if __name__ == "__main__": asyncio.run(main())` at the bottom.                                                                                              |

## 1.11 Explore Further

After completing the core lab, try one or more of the following:

* Add a second tool for weather or currency information
* Observe how the agent chooses between multiple tools
* Try the `LiteLlm` connector with a supported non-Gemini model
* Examine a multi-step invocation in the ADK trace view
* Reuse a session across multiple messages
* Add validation to the tool’s input or output

## 1.12 Key Takeaways

* An agent combines a model, instructions, tools, and a runtime.
* A function becomes useful to an agent when it has a clear name, docstring, type hints, and structured output.
* A Vocareum key begins with `voc-` and is different from a Google AI Studio key.
* The key and endpoint must match:

```text
voc- key → https://gemini.vocareum.com
```

* A valid key can appear invalid when a request is sent to the wrong endpoint.
* Passing only a model-name string is not enough when a custom endpoint is required.
* A `Gemini` object can carry both the model and base URL:

```python
Gemini(
    model=os.getenv("ADK_MODEL"),
    base_url=os.getenv("GOOGLE_GEMINI_BASE_URL"),
)
```

* Model selection belongs in configuration, allowing the model to change without rewriting agent logic.
* `adk run` and `adk web` manage much of the runtime automatically.
* A standalone Python script must load `.env` before importing code that reads those environment variables.
* `InMemoryRunner` executes the agent, while the session stores the conversation context.
* One agent invocation can produce several events: model requests, tool calls, tool results, and a final response.
* `event.is_final_response()` identifies the response intended for the user.

A useful way to remember the lab is:

> **Configure the endpoint, equip the agent, run the events.**