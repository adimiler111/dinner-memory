# What's for Dinner?
[Open in Google Colab](https://colab.research.google.com/github/adimiler111/dinner-memory/blob/main/dinner-memory.ipynb)

The notebook contains the original catalogue, graph drawing and the observed Colab test record. Read the evidence without running any cells. A fresh run needs OPENAI_API_KEY and SUPABASE_DB_URI (or the existing SUPABASE_DB_URL Session pooler secret). Run Setup and A, restart the session, rerun Setup only, then B. Only reset the two demo families in your own homework schema.

## Execution record
The first live A run passed 1/5. The repair was checked with the same five model plans retrieved from PostgresSaver in new threads against a cleared family Store. The replay passed 5/5. After an actual Colab session restart, B passed 3/3 using new model calls. This was not a second eight-call model run. The separate offline log documents preliminary checks with simulated extractions. A read-only query confirmed all four expected final rows in Supabase. The actual dashboard screenshot is embedded in the notebook (cropped to the four fictional homework rows).

## Reflection
The first behavioral failure was T2, where the agent suggested the correct omelette but failed to save the previous night's pasta. The missing dinner later let pasta appear again in T4, and the agent also saved the visiting sister's vegan diet as a permanent household rule. I added a Python check for explicit past meals and scoped guest restrictions to the current request. Replaying the five saved model plans then passed all five checks, and the three live checks after the restart also passed. Unlike the class chatbot's conversation summary, dated dinner records let me distinguish suggestions from meals and enforce a precise seven-day window.
