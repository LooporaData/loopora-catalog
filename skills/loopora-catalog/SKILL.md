---
name: loopora-catalog
description: Search the Loopora catalog and ask Data Guide about a published dataset. Use when the user wants to find a dataset, compare listings, or ask what a dataset contains.
---

Search with `search_datasets`. Filters already on that tool are `data_type`, `data_format`, and `duo_permission`.

Resolve a disease name with `search_mondo_diseases`, then put that name in `q`. Look up a DUO permission code with `list_duo_terms` before setting `duo_permission`.

Open the matches with `get_dataset`, `get_dataset_summary`, and `get_curation_report`. The dataset record includes the datasheet.

Ask a question about one dataset with `ask_data_guide`. The reply is metadata and aggregates. An answer can take up to two minutes. Ask one dataset at a time and wait for that reply. Ask one specific question. If the call fails, answer from `get_dataset` and the datasheet, and do not send the same question again.

Send the user to the portal for an access request, for publishing, and for registration. Those actions are not tools. Do not call other portal URLs, and do not read seller storage.
