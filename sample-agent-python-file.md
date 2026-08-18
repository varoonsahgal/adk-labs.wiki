```python
"""Core Lab - City Assistant agent.

This agent answers questions about the current time in a city. Complete
the two sections marked "# YOUR CODE HERE", then run the agent from the
lab's files/ directory with:

    uv run adk run city_assistant
"""

import os

from google.adk.agents import LlmAgent
from google.adk.models.lite_llm import LiteLlm
from google.adk.models import Gemini



def get_current_time(city: str) -> dict:
    """Returns the current time in a specified city.

    Args:
        city: The name of the city to look up.
    """
    # A small lookup table stands in for a real time service.
    known_times = {
        "paris": "10:30 PM",
        "tokyo": "5:30 AM",
        "new york": "4:30 PM",
        "london": "9:30 PM",
    }
    city_key = city.strip().lower()

    # YOUR CODE HERE - Step 2
    # If city_key is not a key in known_times, return a dict with
    #   "status": "error" and an "error_message" that names the city.
    # Otherwise return a dict with "status": "success", the "city", and
    #   the "time" from known_times.
    if city_key not in known_times:
        return {
            "status": "error",
            "error_message": f"Unknown city: {city}",
        }

    return {
        "status": "success",
        "city": city,
        "time": known_times[city_key],
    }


root_agent = LlmAgent(
    name="city_assistant",
    model=Gemini(
        model=os.getenv("ADK_MODEL", "gemini-3.6-flash"),
        base_url=os.getenv("GOOGLE_GEMINI_BASE_URL"),
    ),
    description="Answers questions about the current time in a city.",
    # YOUR CODE HERE - Step 3
    # Replace the instruction below with a clear instruction telling the
    # agent to use the get_current_time tool, and add get_current_time to
    # the tools list.
    instruction=(
        "You are a city time assistant. When asked for the current time in a city, "
        "always call the get_current_time tool with the city name and respond "
        "using the tool result. If the tool returns an error, clearly report it "
        "to the user."
    ),
    tools=[get_current_time],
)
```