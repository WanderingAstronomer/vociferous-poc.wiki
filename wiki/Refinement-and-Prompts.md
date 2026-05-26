# Refinement and Prompts

Refinement turns raw transcript text into a cleaner variant. It can remove filler words, restore punctuation, improve formatting, convert material into Markdown, or follow a saved custom prompt.

![Refinement view](images/refinement_view.png)

## Providers

- Local CTranslate2 refinement is the default local path.
- LM Studio can provide local-server refinement through an OpenAI-compatible API.
- Groq can provide hosted refinement through OpenAI-compatible chat completions.

## Prompt Styles

Version 7 introduces a stronger prompt workflow. Useful prompt families include:

- Clean Verbatim Fast Pass
- Verbatim Deep Pass
- Markdown Rewrite Fast
- Markdown Rewrite Deep

These are intentionally editable. A prompt system that cannot be reshaped by the user is just another hardcoded opinion wearing a dropdown.

## Session Prompting

Prompts can be selected for a session and changed when the recording purpose changes. This lets one recording workflow shift from rough capture to clean notes, issue report, article draft, or Markdown rewrite without rebuilding the app around each use case.

## Smart Refinement

Smart Refinement can skip transcripts that appear clean enough already. Leave it off when every transcript must pass through the selected prompt. Turn it on when saving inference time matters more than total consistency.