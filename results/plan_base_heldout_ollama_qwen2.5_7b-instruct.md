112 heldout tasks, 32 skills, llm=ollama:qwen2.5:7b-instruct, embedder=hash

| context | success (95% CI) | first try | repairs | plan length / optimal | prompt chars |
|---|---|---|---|---|---|
| full | 0.705 (0.62-0.79) | 0.250 | 1.04 | 1.28 | 6845 |
| gold | 0.696 (0.61-0.78) | 0.518 | 0.70 | 1.00 | 1560 |
| bm25+expand@5 | 0.420 (0.33-0.51) | 0.357 | 1.12 | 1.01 | 2102 |
| bm25+expand@8 | 0.500 (0.40-0.59) | 0.384 | 0.96 | 1.02 | 2675 |
