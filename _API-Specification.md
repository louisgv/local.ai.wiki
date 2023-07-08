When loading a model in local.ai, a server is initialized (by default on port 8000) which can act as a text completion endpoint, mirroring closely that which is provided by OpenAI's own completion API. This allows you to send and receive responses from an LLM in external applications or tools.

The current available API are:

`POST` `/completions`: Similar to the instruct completion API, supports only streaming SSE request. See https://github.com/louisgv/local.ai/issues/75
