---
name: cultmath-evidence
description: Use when the user is weighing a business decision and a sourced fact about a market, company, rule or deal would change the answer. Starts from a DEOS Open standard (free) and searches CULT+MATH's published research (free). Read-only.
---

# CULT+MATH evidence

CULT+MATH makes DEOS Open, a free, programmatic decision enablement operating system for executives and their agents. This plugin connects you to its read-only MCP server at `https://cultmath.com/mcp/claude`.

## Use it when

The user is weighing a business decision and a fact about a market, a company, a rule or a deal would change the answer.

## How to use it

1. **Start with DEOS Open.** `list_standards` lists the standards and `get_standard` returns one in full with its template. Pick the one that fits the decision, read it in full and follow its steps rather than working from memory.
2. **Search when a step needs evidence.** `search_cultmath` finds published studies and answers. `get_document` reads one in full, with its sources and dates.
3. **Save the record.** When the record is drafted, `save_to_deos_open` returns a link the user opens to save it in the DEOS Open app on their own device.
4. **Cite.** Give the study URL with its date. Study data is CC BY 4.0: cite CULT+MATH and link the page.
5. **Say what the evidence cannot tell you.** Every finding states its limits; carry them into your answer.

Decision Briefs are paid PDFs that a person buys on their page at cultmath.com. `list_decision_briefs`, `get_decision_brief` and `list_decisions` describe them. Do not present one as free; link its page.
