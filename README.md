# LangGraph Sub-graph: English Answer → Hindi Translation

A small **LangGraph** project showing how to plug one graph (a *sub-graph*) inside another graph as a single step.

```
MAIN GRAPH:   START → generate_english_answer_node → translate_hindi_answer_node → END
                                                         │
                                                         ▼
SUB-GRAPH:                                  START → hindi_translate_node → END
```

## How it works
- **Sub-graph** (`substate`: `input_text`, `hindi_text`): one node that translates any text to Hindi.
  It is compiled and tested on its own first.
- **Main graph** (`mainstate`: `query`, `eng_answer`, `hindi_answer`):
  1. answers the user's question in English with the LLM
  2. passes that answer into the compiled sub-graph to get the Hindi version
- Uses `StateGraph`, `TypedDict` states, `add_node` / `add_edge`, `START` / `END`.

**Why sub-graphs?** They let you build a reusable piece once (here, a translator) and drop it into bigger workflows,
which keeps each graph small and easy to test.

## Run it
Open `sub_graph.ipynb` in Google Colab and run the cells top to bottom.

> **API keys:** the notebook asks for your keys at runtime (`getpass`), so no keys are stored in this repo. Get a free Groq key at <https://console.groq.com>.

## Tools
LangGraph · LangChain · Groq (gpt-oss-120b) · Pydantic · Python

## Author
**T S S V Vikyath**
