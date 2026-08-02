# Inkling-Small using pixi and llama.cpp

This repository provides a working setup for Inkling-Small using llama.cpp.
If you want to use it, do the following (once cloned):

```bash
pixi shell

# Feel free to chose another quantization
hf download hf://unsloth/Inkling-Small-GGUF/UD-Q2_K_XL/
export MODEL_DIR="<folder-the-above-command-downloaded-to>"

llama-server \
    -m $MODEL_DIR/UD-Q2_K_XL/Inkling-Small-UD-Q2_K_XL-00001-of-00003.gguf \
    --reasoning-preserve \
    --alias inkling-small \
    --port 9995
    --jinja
```

If you are using `pi` as a coding agent, you will need to the following configuation:

```json
{
  "providers": {
    "llamacpp-inkling": {
      "baseUrl": "http://localhost:9995/v1",
      "api": "openai-completions",
      "apiKey": "local",
      "compat": {
        "supportsDeveloperRole": false,
        "supportsReasoningEffort": false,
        "thinkingFormat": "chat-template",
        "chatTemplateKwargs": {
          "reasoning_effort": { "$var": "thinking.effort" }
        }
      },
      "models": [
        {
          "id": "inkling-small",
          "reasoning": true,
          "contextWindow": 1048576,
          "maxTokens": 32768,
          "thinkingLevelMap": {
            "off": "none",
            "minimal": null,
            "low": "low",
            "medium": "medium",
            "high": "high",
            "xhigh": "xhigh",
            "max": "max"
          }
        }
      ]
    }
  }
}
```
