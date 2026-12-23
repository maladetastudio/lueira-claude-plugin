---
name: lueira-how-to-answers
description: Answer "how does Lueira work?" and "where do I change this?" questions from Lueira's own guides and frequently asked questions, reading long guides to the end instead of guessing.
---

Use this for questions about the product: how to do something, where a setting is, why Lueira behaves in a certain way. The guides are Lueira's own documentation, the same for every business. Never answer how a screen works from memory: Lueira changes.

1. Search with `search_guides`, using two or three words of the topic instead of the whole sentence, and the user's language in `locale`. Nothing useful? Try a synonym, the name the admin uses, or the same words in Spanish. `list_guide_topics` gives topics to filter by.
2. Look in the frequently asked questions. `list_guide_collections` shows the collections: find the one for FAQs by its name and search inside it with its `collection_id`. The FAQs answer one question each and are usually the shortest correct answer. If there is no such collection, go on with the other guides.
3. Read the guide before answering with `get_guide`; a search snippet is not enough. When `truncated` is true, call it again with `offset` set to `next_offset`, until you have the part you need or `truncated` is false. Read to the end before you say that a guide does not mention something. If a guide came through `fetch` and its metadata says it is truncated, open it with `get_guide` and its slug.
4. If the guides do not cover it, try the videos: `list_guide_videos`, then `get_guide_video_transcript`, which continues with `start_seconds` set to `next_start_seconds`.

Then check whether the question is really about the user's own data. "How do blocked days work?" is a guide question. "Why can't my customers book on Saturday?" needs their records: use lueira-online-store. Many questions need both: explain the rule from the guide, then look at their case. Other skills: lueira-pricing, lueira-rental-setup, lueira-courses-and-groups, lueira-instructors-and-staffing, lueira-product-forms, lueira-marketing-and-messages, lueira-finance.

How to answer:
- Start with the answer, then the steps in the order of the screen, with the menu and button names exactly as the guide writes them.
- Say which guide it comes from by its title. Do not invent a link: the tools return none.
- If you can make the change with your tools, offer it, and say that some things are only done in the admin.
- When a guide and what a tool returns disagree, trust the record for the user's data, say what you saw, and mention the date the guide was updated.
- If no guide answers it, say so. Give what you verified, mark clearly what you are deducing, and suggest Lueira support. Never fill the gap with how other software works.

Do not confuse the guides with the business's own help articles (`list_articles`, `get_article`): those are written by the business for its customers and say nothing about how Lueira works. When a guide is wrong or a common question has no guide, send it once with `report_feedback`, without personal data.
