---
layout: integration
name: Obscurify.ai
description: Use 200+ open and frontier models through Obscurify.ai's private, OpenAI-compatible API
authors:
    - name: Tony Davis
      socials:
        github: tonydavis629
pypi: https://pypi.org/project/haystack-ai/
repo: https://github.com/deepset-ai/haystack
type: Model Provider
report_issue: https://github.com/deepset-ai/haystack/issues
logo: /logos/obscurify.png
version: Haystack 2.0
toc: true
---

### **Table of Contents**

- [Overview](#overview)
- [Usage](#usage)

## Overview

[Obscurify.ai](https://obscurify.ai/?utm_source=haystack) is a privacy-focused
AI provider with an OpenAI-compatible API. Accounts are an account code made on
your own device, with no email. Prompts and replies are not saved on
Obscurify.ai's servers in a form it can read. Identifying metadata such as your
IP address is removed before a request reaches the model's host, but the host
receives the prompt text and keeps it according to its own published policy.
Models tagged Zero retention in `/v1/models` are zero-data-retention; other
models may not be. IP address and user agent are kept to prevent abuse and
deleted after 30 days. Details are in the
[privacy policy](https://obscurify.ai/privacy). It can be paid with a card,
Monero, Bitcoin, Lightning or stablecoins.

The API serves 400+ models, including open models such as
`deepseek/deepseek-v4-flash`, `z-ai/glm-5.3`, `moonshotai/kimi-k3.1-pro` and
`qwen/qwen3-coder`, and frontier models such as `openai/gpt-5.5` and
`anthropic/claude-sonnet-5.5` on the Basic plan and above. Streaming and tool
calling are supported. The model list with context lengths and prices is public
at `https://obscurify.ai/v1/models` (no key needed) and on the
[model cards page](https://obscurify.ai/models).

## Usage

The [Obscurify.ai API](https://obscurify.ai/api-docs) is OpenAI compatible, so
it works in Haystack through `OpenAIChatGenerator` by pointing it at the
Obscurify.ai endpoint.

There is no free tier: the API needs a positive account balance, and a new
account with no deposit gets HTTP 402. Once the account has credit,
`deepseek/deepseek-v4-flash` (used in the examples below) is listed at $0 in
`/v1/models`. Make an account and API key with
`npx -y @obscurify/cli signup --accept-terms`, add credit on the
[account page](https://obscurify.ai/account), and set the key as an environment
variable:

```bash
pip install haystack-ai
export OBSCURIFY_API_KEY="sk-obs1_..."
```

### Using `OpenAIChatGenerator`

```python
from haystack.components.generators.chat import OpenAIChatGenerator
from haystack.dataclasses import ChatMessage
from haystack.utils import Secret

generator = OpenAIChatGenerator(
    api_key=Secret.from_env_var("OBSCURIFY_API_KEY"),
    api_base_url="https://obscurify.ai/v1",
    model="deepseek/deepseek-v4-flash",
)

response = generator.run(messages=[ChatMessage.from_user("In one sentence, what is Haystack?")])
print(response["replies"][0].text)
```

### Streaming

```python
from haystack.components.generators.chat import OpenAIChatGenerator
from haystack.components.generators.utils import print_streaming_chunk
from haystack.dataclasses import ChatMessage
from haystack.utils import Secret

generator = OpenAIChatGenerator(
    api_key=Secret.from_env_var("OBSCURIFY_API_KEY"),
    api_base_url="https://obscurify.ai/v1",
    model="deepseek/deepseek-v4-flash",
    streaming_callback=print_streaming_chunk,
)

generator.run(messages=[ChatMessage.from_user("Count from 1 to 5, comma separated.")])
```

### Use with a Haystack Agent

```python
from haystack.components.agents import Agent
from haystack.components.generators.chat import OpenAIChatGenerator
from haystack.dataclasses import ChatMessage
from haystack.tools import tool
from haystack.utils import Secret


@tool
def weather(city: str) -> str:
    """Return the weather for a city."""
    return f"The weather in {city} is sunny and 22 degrees"


agent = Agent(
    chat_generator=OpenAIChatGenerator(
        api_key=Secret.from_env_var("OBSCURIFY_API_KEY"),
        api_base_url="https://obscurify.ai/v1",
        model="deepseek/deepseek-v4-flash",
    ),
    tools=[weather],
)
result = agent.run(messages=[ChatMessage.from_user("What's the weather in Lisbon?")])
print(result["last_message"].text)
```
