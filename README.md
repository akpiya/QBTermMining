# QB Term Mining

Convert quiz bowl tossup questions from JSON format into Anki flashcards focused on key terms and clues.

## Overview

This project processes quiz bowl tossup questions and uses LLMs to extract key clues from them to create Anki flashcards. Each tossup contains multiple clues that progressively lead to an answer, making them ideal for spaced repetition learning.

The system:
1. Reads tossup questions from a JSONL file
2. Identifies the "indicator" phrase (e.g., "this country", "these objects")
3. Uses an LLM to extract 5-7 key clues from each question
4. Validates the extracted clues by testing if they can lead to the correct answer
5. Generates Anki flashcards pairing clues with answers

## Input Format

- **Source**: `data/tossups.json` (JSONL format - one JSON object per line)
- **Fields**:
  - `question_sanitized`: The full tossup question text
  - `answer_sanitized`: The correct answer
  - `category`: Subject category (e.g., "History", "Literature", "Geography")
  - `subcategory`: More specific topic classification

Example entry:
```json
{
  "question_sanitized": "An author living in this country formed the 'South Wind' literary group...",
  "answer_sanitized": "Germany",
  "category": "History",
  "subcategory": "World History"
}
```

## Processing Pipeline

### 1. Category Filtering
Filter tossups by category (History, Literature, Geography):
```python
hist_lit_geo_tossups = extract_categories(tossups, set(["history", "geography", "literature"]))
```

### 2. Indicator Extraction
Find the recurring phrase that refers to the answer (e.g., "this country", "these people"):
```python
indicator = extract_indicator(entry)  # Returns ("this", "country")
```

### 3. Clue Extraction via LLM
Use GPT-OSS-120B to extract structured clues from the question text:
```python
clues = attempt_extract_clues(entry)
```

Output format:
```
--[this country]--
--[Rafik Schami's "South Wind" group and A Hand Full of Stars about economic migrants to this country]--
--[The Blank Agency under Theodor Blank rebuilt this country's army]--
--[Ludwig Erhard oversaw this country's economic miracle under Konrad Adenauer]--
--[Reunification with its eastern neighbor after the fall of the Berlin Wall]--
```

### 4. Validation (Optional)
Verify extracted clues can lead to the correct answer using semantic similarity:
```python
LLM_answer = attempt_guess(clues)
score = util.cos_sim(sentence_model.encode(true_answer), sentence_model.encode(LLM_answer))
```

## Dependencies

- `json` - Parse JSONL input
- `re` - Extract indicators and clues with regex
- `openai` - Interface with LLM API
- `sentence_transformers` - Semantic similarity validation
- `textwrap` - Format prompts

See [requirements.txt](requirements.txt) for full dependencies.

## Key Features

- **LLM-Powered Extraction**: Uses GPT-OSS-120B via ALCF inference API to intelligently extract clues
- **Semantic Validation**: Verifies extracted clues lead to correct answers using sentence embeddings
- **Indicator Detection**: Automatically identifies "this/these X" patterns
- **Category Filtering**: Focus on specific subject areas
- **Structured Output**: Consistent `--[clue]--` format for easy parsing

## Usage

See [explore.ipynb](explore.ipynb) for the full implementation and examples.

## Output

Anki flashcards with:
- **Front**: Key clues extracted from the tossup
- **Back**: The answer

Each flashcard focuses on binary associations between specific facts and the answer, optimized for quiz bowl preparation.
