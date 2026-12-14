---
name: reframe
description: Reconsider the approach to a problem. Use when asked to reframe, rethink from scratch, step back, try a different angle, or when repeated attempts fail or the user says the reasoning is wrong.
---

Start with the observable outcome the user needs. Set aside the attempted implementation. Preserve explicit constraints and distinguish them from assumptions introduced during debugging.

1. Identify the premise shared by previous attempts. What evidence would disprove it? Do not repeat a failed action unchanged.
2. Check the relevant project path in applicable instructions and current code. Compare a known working example with the failing case using the same environment, input and time window. Distinguish test fixtures, logs from tests, cached records and live observations.
3. Consider at least two materially different explanations or approaches when plausible. Include a simpler option. Rank by ability to meet the goal, evidence, risk and effort.
4. Run the cheapest safe check that distinguishes them. For example, if a preorder is missing, follow one product from the shop through harvest, live overlay, grouping and display before changing scrape frequency. Check whether that shop and collection are actually watched.
5. Revise the diagnosis based on the result. For an implementation request, apply the smallest justified fix and verify the original symptom and nearby behavior. For a discussion, stop at the recommendation. Avoid live purchases, messages or production mutations as tests.

Lead with what changed in the diagnosis and the decisive evidence. State any remaining uncertainty and the next useful check. Keep exploratory detail brief.
