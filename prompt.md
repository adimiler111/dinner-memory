# Codex implementation brief
The original request was “שומע קח את זה אני רוצה שתעשה את זה לבד ושתשלח לי שהכל מוכן אצה יכול לעשות דבר כזה?” with the course files attached. The following working brief was derived from the homework and the design before implementation.

Use the memory design below to implement the supplied Dinner Memory assignment as a self-contained English Colab notebook. Adapt starter.py, retain both Postgres backends, and bundle the exact recipes.json. Use LangGraph, a low-cost structured chatbot, explicit memory tools and Python-enforced recommendations. Include the graph, T1–T8 with unique threads, Store evidence, the restart boundary and optional inspection/deletion. Test offline where possible. Never fabricate cloud evidence or print secrets.

# What counts as dinner?
Rina needs a current answer to “what should we avoid?” and a dated answer to “what did we eat?”. A suggestion answers neither question. A confirmed order of pizza answers the second, even though pizza cannot be recommended.

## Active restrictions • semantic memory
- Namespace (family_id, "rules"). Key kind:person:ingredient, normalized to lower case. Example key allergy:adam:nuts. Each value holds person, kind (allergy, dislike or diet), ingredient and updated_on. Tom's dislike is a separate entry. A diet uses its own label, e.g. vegan.
- During a turn the model extracts explicit household facts from the current message. The write tool validates them and upserts before a recipe lookup. Repetition replaces one fact. Only an explicit correction removes that exact key. For allergy removal the exercise requires accepting the reported doctor's clearance in T6. Require an explicit medical clearance in the message and retain the rule if unclear. A deployed system should seek independent confirmation and check actual product labels.
- The recipe tool reads all active restrictions on every search. The inspection tool reads them for allergy or memory questions. No earlier suggestion or old checkpoint can supply an authoritative rule.

## Confirmed dinners • episodic memory
- Namespace (family_id, "dinners"). The key is the local ISO date, e.g. 2027-03-01. Value fields are date and dish (canonical recipe name or a reported outside dish such as Pizza).
- The model identifies a meal actually made, eaten or ordered and its day. Code resolves relative dates from Context, rejects future dates and writes immediately. One household dinner per day is assumed. A correction replaces that day's value, a different day creates another entry. No automatic deletion at seven days.
- The recipe tool looks up today through six days ago. Exactly seven days ago is eligible. History reads the previous Monday through Sunday, including the seven-day boundary. These bounded lookups also work after 300 dinners. Full inspection pages through the Store.

## Boundaries
The caller supplies the family and date. Family-scoped thread IDs isolate the PostgresSaver transcripts. Only explicit changes enter PostgresStore. No end-of-chat reflection runs. Removing a Store entry does not erase historical transcripts. A real application must authenticate the caller.

The guest's vegan diet applies to tonight's query only. Exhaustion and minutes available expire with the request. A proposed omelette is not proof of dinner. Ages and household size cannot affect this catalogue's filters. “Everyone loved it” is not a standing instruction. Six repetitions might justify asking about a preference, never silently creating one.

I rejected one rolling conversation summary. It could confuse the omelette suggestion with dinner, preserve a revoked allergy, or lose the exact meal date. Separate keys allow corrections without rewriting unrelated facts.
