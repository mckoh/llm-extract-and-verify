# Language-Model-Based Keyword Extraction with Guardrails

Language models - especially small ones (e.g. `llama3.1:latest`) have a strong tendency towards halucination. It is therefore adviced to only use them for extraction tasks if their extraction work is supervised.  This demo repo shows how to safely extract keywords from a text using a language model.

## Preparation

```sh
# Setup virtual Environment
python -m virtualenv .venv
source .venv/bin/activate
pip install -r requirements.txt
```