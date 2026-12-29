# M. Gokul

**AI & Machine Learning Engineering** · Python, PyTorch, TypeScript, SQL and C++

[Portfolio](https://gokul-portfolio-2026.s3.eu-north-1.amazonaws.com/index.html) · [Project repositories](https://github.com/GOKUL5731?tab=repositories)

I build applications that turn documents, conversations and form fields into information people can check. I’m interested in retrieval, multilingual NLP and local inference, and I’m looking for AI and machine learning engineering roles.

## Selected work

### [Meeting Memory](https://github.com/GOKUL5731/Meeting-Memory) · Retrieval and evidence

A user can ask about a decision and open the exact page or transcript segment behind the answer. The API filters meetings by access before ranking passages with MiniLM. I test access boundaries, document extraction and the case where no evidence matches.

[Ranking code](https://github.com/GOKUL5731/Meeting-Memory/blob/main/backend/app/services/memory_search.py) · [Integration tests](https://github.com/GOKUL5731/Meeting-Memory/blob/main/backend/tests/test_project_memory.py)

### [FormMate AI](https://github.com/GOKUL5731/FormMate-AI) · English and Tamil field matching

I tested how much the surrounding form section helps interpret an ambiguous label. On eight synthetic cases, labels alone resolved one field. Adding section context resolved all eight. The bilingual field evaluation also tracks when the extension should leave a field for review.

| Local evaluation | Result |
| --- | --- |
| English fields | 10 correct out of 11 |
| Tamil fields | 10 correct out of 11 |
| Unknown fields | 2 suggestions out of 12 |

These small fixtures measure specific behaviors. Performance on unfamiliar websites remains an open question.

[Evaluation script](https://github.com/GOKUL5731/FormMate-AI/blob/main/scripts/evaluate-field-training.mjs) · [Chromium workflow](https://github.com/GOKUL5731/FormMate-AI/blob/main/scripts/test-extension.mjs)

### [ACOS](https://github.com/GOKUL5731/ACOS) · Local inference

The workspace pairs embedding search with an Ollama chat service. I added a lexical fallback for offline retrieval and a CPU option for machines where GPU inference stalls.

On 12 hand-written paraphrase queries, MiniLM ranked the intended passage first in 12 cases. Token hashing did so in two. I used the same candidate passages for both methods and varied the position of the expected answer.

[Benchmark script](https://github.com/GOKUL5731/ACOS/blob/main/backend/evaluate_retrieval.py) · [Query ranks](https://github.com/GOKUL5731/ACOS/blob/main/backend/retrieval-results.json)

## More projects

| Project | What to explore |
| --- | --- |
| [AERIS](https://github.com/GOKUL5731/AERIS) | Voice, vision, memory retrieval and desktop workflows |
| [LIFEflow](https://github.com/GOKUL5731/LIFEflow) | Multilingual capture, receipt processing and action confirmation |
| [AnalyticsQL](https://github.com/GOKUL5731/Analyticsql) | A C query compiler, Python analytics and forecast visualization |
| [Titan Runtime](https://github.com/GOKUL5731/Titan-Runtime) | C++20 event delivery tested with 10,000 events across four producers |
| [AIOS X](https://github.com/GOKUL5731/AIOS-X) | Content-addressed storage and recovery after interrupted writes |
| [BioKey](https://github.com/GOKUL5731/BioKey) | Biometric research prototype with encrypted local records and a Rust client |
| [Click2Fix](https://github.com/GOKUL5731/Click2Fix) | Flutter clients, a PostgreSQL service API and Python pricing logic |

Each repository includes setup instructions and a description of what its tests cover.
