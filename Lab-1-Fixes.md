# Lab 1 Fixes for Vocareum API Keys

Because you are using a Vocareum-issued Gemini API key, complete these updates before running Lab 1. Vocareum keys begin with `voc-` and must use the Vocareum endpoint rather than Google’s default endpoint.

## 1. Skip Section 1.6

You do not need to create a Google AI Studio API key. Use the `voc-` key already provided to you through Vocareum.

Keep your key private and do not commit it to Git.

## 2. Create the `.env` file manually

The lab may ask you to run:

```bash
cp .env.example .env
```

However, `.env.example` is not included. Instead, create a new file named `.env` in the project’s root directory.

Add the following settings:

```env
GOOGLE_API_KEY=your-vocareum-key
GOOGLE_GEMINI_BASE_URL=https://gemini.vocareum.com
ADK_MODEL=gemini-3.6-flash
```

Replace `your-vocareum-key` with your actual `voc-` key.

> The `GOOGLE_GEMINI_BASE_URL` setting is essential. Without it, ADK sends requests to Google’s endpoint, which does not recognize Vocareum keys.

## 3. Update the agent model configuration

Open:

```text
city_assistant/agent.py
```

Add this import:

```python
from google.adk.models import Gemini
```

Find the existing model configuration:

```python
model=os.getenv("ADK_MODEL", "gemini-flash-latest"),
```

Replace it with:

```python
model=Gemini(
    model=os.getenv("ADK_MODEL", "gemini-3.6-flash"),
    base_url=os.getenv("GOOGLE_GEMINI_BASE_URL"),
),
```

This allows the agent to send its requests to Vocareum’s Gemini endpoint.

## 4. Use the updated model throughout the lab

Do not use the models originally shown in the lab:

* `gemini-flash-latest` is blocked by Vocareum policy.
* `gemini-2.5-pro` is retired on this endpoint.

Use the working model instead:

```text
gemini-3.6-flash
```

## If You See “API Key Not Valid”

This error does not necessarily mean your key is incorrect. Check that your `.env` file contains:

```env
GOOGLE_GEMINI_BASE_URL=https://gemini.vocareum.com
```

If the error mentions `generativelanguage.googleapis.com`, the application is still contacting Google rather than Vocareum. Recheck the `.env` file and the `Gemini` configuration in `agent.py`.
