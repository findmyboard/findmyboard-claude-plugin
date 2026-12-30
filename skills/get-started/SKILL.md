---
name: get-started
description: Start using FindMyBoard to discover available embedded board categories and define a first engineering search. Use for FindMyBoard setup or a first board search, rather than general account administration.
---

Help the user begin a FindMyBoard board search using live catalog information. Follow the user's explicit requirements and existing authorization.

Use `get_search_options` to obtain current categories, matching counts, and filter choices. Pass any known engineering requirements into that call. Present only returned nonzero facet values as available choices; supported categories may have a zero count. Treat a truncated facet as incomplete. Counts and filter discovery contain no product records.

If the user has not provided a category or engineering requirement, present the returned categories and ask what they need. Clarify meaningful ambiguities such as a system-on-module versus a development kit. Keep every stated processor, memory, connectivity, temperature, operating-system, and supplier requirement.

When the user wants matching products, call `search_boards` with the validated constraints. Above thirty matches, show the count and returned refinements without substituting saved boards or sampling other processor families. At thirty or fewer matches, show the returned boards and explain unknown specifications as unknown. An empty result does not establish an indexing problem. If a FindMyBoard call fails, report its actual error. Offer a broader search or another source only when the user wants that change; keep its provenance separate.

Use `show_findmyboard` with the server-issued result reference when an interactive view helps. Supply selections from that result. Without UI support, provide the same useful facts and canonical links as text.

If authentication is required, direct the user through the client's normal FindMyBoard connection flow. Never ask for OAuth secrets or tokens. Account writes require the user's intent. A full list preserves its selections; project and saved-search deletion remain website actions.
