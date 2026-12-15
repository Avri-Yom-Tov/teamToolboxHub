# cldx: extra OpenRouter models in /model

Add new command like `cldx` to run Claude Code through OpenRouter. 
`cldx` now loads its own settings file that adds rows to the `/model` menu.

## 1. Shortcut: `cldx.cmd`

```bat
@echo off
setlocal
if "%OPENROUTER_API_KEY%"=="" (echo OPENROUTER_API_KEY not set & exit /b 1)
set "ANTHROPIC_BASE_URL=https://openrouter.ai/api"
set "ANTHROPIC_AUTH_TOKEN=%OPENROUTER_API_KEY%"
set "ANTHROPIC_API_KEY="
claude --settings "%USERPROFILE%\.claude\cldx-settings.json" %*
```

`--settings` applies only to `cldx`. Plain `claude` and `cld` are unchanged.

## 2. Model list: `%USERPROFILE%\.claude\cldx-settings.json`

```json
{
  "modelPicker": {
    "options": [
      { "model": "openai/gpt-5.6-sol", "label": "GPT-5.6 Sol", "behavesAs": "claude-sonnet-5-5" },
      { "model": "google/gemini-3.8-flash", "label": "Gemini 3.8 Flash", "behavesAs": "claude-sonnet-5-5" },
      { "model": "deepseek/deepseek-v4-pro", "label": "DeepSeek V4 Pro", "behavesAs": "claude-sonnet-5-5" }
    ]
  }
}
```

- `model`: the model ID from https://openrouter.ai/models (pick one that supports tools)
- `label`: the name shown in `/model`
- `behavesAs`: needed for non-Claude models. It tells Claude Code to treat the model like Sonnet; without it, the model may be hidden from the menu.

## Use

- `cldx`, then `/model`, then pick a model
- Or start with one directly: `cldx --model x-ai/grok-4.7`
