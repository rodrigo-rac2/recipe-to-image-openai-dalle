# Recipe to Image with OpenAI

A small LLM pipeline from the **LLMOps Specialization (Duke University)**. It turns a dish name into a shopping list with a chat model, then turns an item on that list into a picture with an image model.

```
"Chipotle chicken and rice bowl"
        │  prompt template
        ▼
 GPT-6 Luna (chat completions)  →  shopping list, pairings, cooking steps
        │  regex: lines starting with "- "
        ▼
 Python list of shopping items
        │  first item as the image prompt
        ▼
 GPT Image 2.6 Flare (images.generate)  →  base64 PNG, saved and displayed
```

## What it shows

- **Prompt templating:** `create_shopping_list()` wraps any recipe name in a reusable instruction prompt.
- **Chat completions:** calls `gpt-6-luna` through the official `openai` Python SDK, with `reasoning_effort` exposed for experimenting.
- **Parsing model output:** pulls bulleted items (`-`, `*` or `•`) out of free text with a regular expression, turning an unstructured answer into data the next step can use.
- **Chaining models:** feeds the output of one model (text) into another (image generation), then decodes the base64 result into `shopping_item.png` and shows it inline.

## Run it

1. Install the dependency (the first notebook cell does this too):
   ```bash
   pip install openai jupyter
   ```
2. Set your API key in the environment so it never ends up in the notebook:
   ```bash
   export OPENAI_API_KEY="sk-..."
   ```
3. Open `recipe_to_image_dalle.ipynb` and run the cells in order. Change the recipe in the "Function Test" cell to try other dishes.

Each run makes paid API calls (one chat completion and one image), so keep an eye on usage.

## Notes

- **Updated models.** The course version used `gpt-3.5-turbo` and `dall-e-3`. OpenAI shut down DALL-E 3 on May 12, 2026 and GPT-3.5 Turbo on Oct 23, 2026 ([deprecations page](https://developers.openai.com/api/docs/deprecations)), so the notebook now uses `gpt-6-luna` and `gpt-image-2.6-flare`. Unlike DALL-E, GPT Image models return base64 image data instead of a URL, which is why the last cell decodes and saves the image.
- The regex expects the model to format the list with bullets. If it finds none, the parsing cell stops with a clear error instead of sending an empty prompt to the image model. Structured outputs would be the production-grade fix.
- Never commit an API key. The key cells are left as commented-out placeholders on purpose, and generated images are git-ignored.

## Tech

Python 3 · Jupyter · OpenAI Python SDK · GPT-6 Luna · GPT Image 2.6
