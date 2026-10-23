# AI Use

**Tool:** Claude Code (Anthropic), in chat sessions, throughout M1, M2 and M3. We did not use any other AI tool.

**Stages where it was used:**
- **Consultations:** answering questions about project concepts and decisions (RAG, hybrid search, reranking, RAGAS, how to evaluate a judge) and about how to run each step in Colab.
- **Review:** reviewing our work against each deliverable's guide and the feedback we received, and detecting failures (for example, that the automatic judge scored incorrect answers highly).
- **Debugging:** environment errors in Colab (dependency versions, `git pull` conflicts) and failures in the scripts.
- **Improvements and corrections:** improving the code and documentation, and applying the M2 corrections (the judge receives the reference answer and the criterion, the reference answers are real answers, and dimension 3 is checked with our own rules).
- **Drafting:** first versions of code and texts (README, report, script comments) that we then reviewed, ran and adjusted.

**How we used it:** we asked for step-by-step explanations, we ran everything in Colab ourselves, we compared the report's figures with the generated files, and we reproduced the full table in a fresh session using `requirements.txt`. Design decisions were made by the team, and we asked for changes when something did not convince us (for example, shorter comments in natural language).

**The models that are part of the system** (flan-t5-small with LoRA, Qwen2.5-1.5B as agent and judge, and the embedding and reranking models) are components of TravelGenie and do not count as AI assistance.

**Responsibility:** the team is responsible for all the content presented: the code, the results, the report, the decisions and the conclusions. We understand what we are submitting, we ran it and we verified it, and we answer for it.