# Recipe to Image with OpenAI and DALL-E 3

A small LLM pipeline from the **LLMOps Specialization (Duke University)**. It turns a dish name into a shopping list with a chat model, then turns an item on that list into a picture with an image model.

```
"Chipotle chicken and rice bowl"
        │  prompt template
        ▼
 GPT-3.5 Turbo (chat completions)  →  shopping list, pairings, cooking steps
        │  regex: lines starting with "- "
        ▼
 Python list of shopping items
        │  first item as the image prompt
        ▼
 DALL-E 3 (images.generate, 1024x1024)  →  image URL
```

## What it shows

- **Prompt templating:** `create_shopping_list()` wraps any recipe name in a reusable instruction prompt.
- **Chat completions:** calls `gpt-3.5-turbo` through the official `openai` Python SDK (v1 client), with `temperature` and `top_p` exposed for experimenting.
- **Parsing model output:** pulls bulleted items out of free text with a regular expression, turning an unstructured answer into data the next step can use.
- **Chaining models:** feeds the output of one model (text) into another (image generation).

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

- **DALL-E 3 has been retired.** OpenAI shut down the DALL-E models in the API on May 12, 2026 ([deprecations page](https://developers.openai.com/api/docs/deprecations)), so the final image cell no longer runs as written. The notebook is kept as it was built for the course. To run it today, switch the image step to a current image model such as `gpt-image-1`, which returns base64 image data (`data[0].b64_json`) instead of a URL.
- The regex expects the model to format the list with `- ` bullets. If the model answers with numbered or `*` bullets, the list comes back empty and the image step fails, which is a good example of why structured outputs are worth using in production.
- Never commit an API key. The key cells are left as commented-out placeholders on purpose.

## Tech

Python 3 · Jupyter · OpenAI Python SDK · GPT-3.5 Turbo · DALL-E 3
