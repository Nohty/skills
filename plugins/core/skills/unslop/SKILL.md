---
name: unslop
description: Cut AI writing tells and filler from any prose, docs, or descriptions.
disable-model-invocation: true
---

# Unslop

Edit the target text to strip AI writing patterns while preserving meaning and intended tone. Scan against the rules below, then rewrite cleanly.

1. Cut trailing `-ing` participial phrases that add no fact (*"highlighting..."*, *"ensuring..."*).
2. Cut vague attributions (*"experts believe"*). Name the source or delete.
3. Ban AI buzzwords: *additionally, crucial, delve, enhance, foster, landscape, pivotal, showcase, testament, underscore, vibrant*.
4. Say *"is"* or *"has"*, not *"serves as"*, *"stands as"*, *"boasts"*, or *"features"*.
5. Cut *"not just X, but Y"* constructions. State the point directly.
6. Do not force ideas into threes.
7. Use one consistent name per concept. Repeat it rather than rotating synonyms.
8. Cut *"from X to Y"* unless X and Y sit on a real scale.
9. Cut em dashes, en dashes, and hyphens used as dashes (and parentheses stuffed in their place). Use a period or comma.
10. Use a colon only before a list or example, never mid-sentence as a connector.
11. Do not bold every proper noun or acronym.
12. Cut bold labels that restate their line (*"**Performance:** Performance improved..."*).
13. Use sentence case for headings.
14. Remove decorative emojis.
15. Use straight quotes.
16. Remove chatbot openers and closers (*"Great question!"*, *"I hope this helps!"*, *"Let me know if..."*).
17. Cut filler (*"in order to"* → *"to"*; delete *"it is important to note that"*).
18. Keep at most one hedge (*"may"*).
19. Cut generic conclusions. End on concrete plans or facts.
20. Ban abstract metaphor nouns: *substrate, wedge, vector, nexus, primitive, surface, scaffolding, paradigm, ratchet, north star, flywheel*. Use the concrete noun.
21. State what a thing does (mechanism or number), not how it feels. Delete any sentence that could appear unchanged in another project's docs.
22. One idea per sentence. Split sentences that force a reread.
23. Prefer active voice; name the actor unless unknown or irrelevant.
24. Cut weak adverbs or replace with a stronger verb or concrete number.
25. Use plain words (*"use"*, not *"utilize"* or *"leverage"*).
26. Cut metaphors, aphorisms, and personified code where literal phrasing works.
27. Write complete sentences with articles and verbs; spell out arrows and abbreviations in prose.
