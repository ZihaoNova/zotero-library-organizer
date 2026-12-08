---
name: zotero-library-organizer
description: Organize Zotero collections and tags for an academic library by research topic, study period, and verified author affiliation. Use for taxonomy reviews, item classification, and collection migrations; not for citation formatting or attachment renaming.
---

# Zotero Library Organizer

Organize the user's Zotero library so collections answer **what the paper studies** and tags capture cross-cutting attributes. Use the connected Zotero tools or the local API, following the Zotero skill for API readiness and routes. The user prefers backend/API work over Computer Use for library organization. Never edit `zotero.sqlite` directly.

## Current user conventions

Treat these as established preferences, then inspect the current library before applying them; names and contents may have changed.

- Prefer a shallow topic hierarchy, usually no more than two collection levels. Put `Ecosystem Services` under its own topic name rather than a model name such as InVEST.
- Under `Land Use/Cover`, distinguish change, drivers, effects, simulation, detection, mapping, and urban expansion by the paper's main research question. A future land-use map or scenario is not automatically an effects paper; classify as effects when the paper analyzes consequences.
- Keep author bibliographies under `Team` (including `Xia Li` and `Zhe Zhu`). Match actual creator identities, not a name appearing in a title or abstract. Team membership can coexist with a topic collection.
- Preserve `@Attachment`, `@Team`, Reviews, Nature Collection, and Web Resources unless the user explicitly asks to change them. Preserve any other protected collections named in the current request.
- Use the existing `Historical/current` and `Future scenarios` tags when the study's analyzed period or scenarios support them. Do not infer this from publication year. Use both only when both periods are substantively analyzed. A model name such as `InVEST` may be a method tag when useful; it does not need its own collection.
- In research-topic hierarchies, separate theses from Chinese papers by Zotero item type. Move `thesis` items from topic collections to the top-level `#Dissertation` collection, removing their former topic memberships. Place Chinese `journalArticle` and `conferencePaper` records at the top-level collection of each relevant topic, removing memberships in that topic's child collections (for example, `Forest Age` → `Forest Dynamics` and `Land-Cover Mapping` → `Land Use/Cover`). Use the `language` field and title or bibliographic metadata to identify Chinese papers; a Chinese creator name alone is insufficient. Preserve unrelated memberships such as `@Team`, `#Review`, and intentional cross-topic listings. Inspect the live collection tree before applying this rule; do not redirect records from protected collections merely because they are Chinese.
- When moving a paper to its new primary topic, remove obsolete topic collection membership: the user prefers a move, not a copy. Keep intentional cross-topic memberships, including relevant Ecosystem Services papers, and keep Team memberships.
- For topical collections, include only Zotero bibliographic records (regular parent items) and their child attachments. Do not place webpages or other web-resource items, or media items, in research-topic collections; keep webpages and media in the Web Resources collection. Do not mistake child attachments for separate papers or create topic memberships for standalone files unless the user explicitly asks.

## Classification and migration

1. Read the live collection tree, existing tags, and candidate top-level items. Exclude attachments and notes from paper counts. Inspect title, abstract, creators, publication type, and existing placement; open full text only if the task needs it and access is available.
2. Classify by substantive research question and output, not by a keyword or model alone. Distinguish land-use simulation (producing maps or trajectories) from land-use effects (assessing ecological, carbon, climate, or social outcomes). A paper can cross topics when both are genuine contributions.
3. For a sizable change, prepare a compact review table with item key, short title, current collections, proposed collections, tag additions, and evidence or uncertainty. Surface ambiguous items instead of forcing a confident assignment. The user's direct request to organize or migrate authorizes the corresponding library edits; ask only where a substantive classification choice remains unresolved.
4. Write only the required collection membership and tag changes. Preserve other tags, bibliographic fields, attachments, notes, and deliberate cross-listing. Prefer supported Zotero API operations and short batches with version/conflict checks. Use the user's chosen one-time authorization flow; do not store or print API keys.
5. Read back changed items and collection counts. Check that intended source memberships were removed, intended target memberships and tags exist, Team and protected collections remain intact, and no candidate was silently omitted. Report counts, uncertain items, and any incomplete batch separately.

Zotero collections are memberships, not physical folders. Removing an item from a collection must not delete the item or its attachment from the library.

