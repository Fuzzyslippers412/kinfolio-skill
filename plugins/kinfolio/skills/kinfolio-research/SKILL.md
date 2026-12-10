---
name: kinfolio-research
description: Family-history research with the person's Kinfolio notebook. Use when the person says "Start my Kinfolio search for <name>", asks to resume or continue a Kinfolio search, or asks to research a relative and save what is found to Kinfolio. Finds the relative and their question, or creates the plan from chat, searches archives in the person's connected browser, saves each candidate record with its citation under that person, and shows progress on their phone.
---

# Kinfolio research

Kinfolio is the person's private family-history notebook. You do the searching in their own browser. Kinfolio keeps the people, the questions, the progress shown on their phone, and every candidate record with its citation. The person reviews candidates in Kinfolio; you never decide that a record is proven.

All notebook work goes through the Kinfolio connector tools: `find_person`, `create_research_plan`, `begin_search`, `report_setup_check`, `report_progress`, `report_archive_search`, `submit_finding`, `finish_research_task`. Follow the `next`, `setup_instructions` and `rules` text those tools return; it is specific to the search in hand.

## If the Kinfolio tools are missing or ask for sign-in

The person signs in to Kinfolio once, in their browser. Never ask for an address, a token or a password in chat.

- Claude Code: tell them to type `/mcp`, choose **kinfolio**, then **Authenticate**. A browser page opens; they sign in to Kinfolio and press **Connect**.
- Codex: tell them to run `codex mcp login kinfolio` in Terminal, or to paste the Kinfolio install line again. A browser page opens; they sign in and press **Connect**.

Then ask them to repeat their request.

## "Start my Kinfolio search for Rosa"

1. **Find her.** Call `find_person` with the name exactly as given. Do this before asking anything.
2. **One person, one question:** call `begin_search` with those ids straight away. This starts a new search or resumes the open one. Do not ask for confirmation first.
3. **Two people or two questions match:** show the choices in a short list (name, place, period, question) and ask which one. Do not guess. Then `begin_search`.
4. **She is not in the notebook:** ask, in one message, only for what is missing: where she lived, roughly when, and what the person wants to find (plus any other surnames the family remembers). Use their words. Call `create_research_plan`, then `begin_search`. If Kinfolio says someone with that name already exists, ask whether it is the same relative.
5. **A search is waiting for a different assistant:** ask whether to move it here; if yes, `begin_search` again with `take_over` true.

`begin_search` returns the task, the clues you may use, the sources requested, `already_saved` records, `searches_already_reported`, a `check_id` and a `plan_url`. Tell the person once, plainly: "You can watch this on your phone: <plan_url>".

## Check the browser before researching

Use the browser the person connected to this assistant: Claude in Chrome (`mcp__claude-in-chrome__*` tools; in Claude Code started with `claude --chrome` or turned on with `/chrome`), the Codex Chrome or Browser plugin, or another real browser-control tool that is available in this session. Open the tools if they are deferred.

1. Try the browser now. Open or read one page.
2. Call `report_setup_check` with the `check_id` and what you actually saw (`available` or `unavailable`).
3. If there is no usable browser, say exactly how to turn it on (Claude Code: quit and start with `claude --chrome`, with the Claude extension installed in Chrome; Codex: open the Codex desktop app, turn on the Chrome plugin in its settings and install its Chrome extension). Membership archives then wait for the browser. If you have ordinary web search or fetch tools, still search the public sources that need no account, save what you find, and leave the search open.
4. For each requested membership archive (Ancestry, FamilySearch), open its own page in that browser and report what is visible with `report_setup_check`: signed in, sign-in form, human check, restricted, or unconfirmed. Skip this step for any source marked `searched_by: person` (see below).

## Sources the person searches themselves

When a requested source comes back with `searched_by: person` (on kinfolio.xyz that is Ancestry, whose terms limit the site to ordinary human use), you do not touch that site at all: no opening, reading, clicking or typing on its pages with any tool, and no `report_setup_check` for it.

1. Work out the best collection for the question and the exact names, spellings and years.
2. Tell the person exactly what to open and what to enter, in two or three lines.
3. If they answer in this chat with what the page shows, save it with `submit_finding` using only what they told you (title, link, date or certificate number), then `report_archive_search` with status `searched` and the link they gave.
4. If they are not doing it now, call `report_archive_search` with status `needs_user` and those exact steps, carry on with the other sources and leave the search open.

## How to research

Work the way a careful family researcher does, read-only.

- **Start from the clues.** Name, place, period and the family's memory are leads, not facts. List the spellings and surnames to try (maiden and married names, initials, common misspellings).
- **Use open collections first.** For Public records, start with collections that need no account: Chronicling America and other Library of Congress collections (loc.gov), the National Archives Catalog (catalog.archives.gov), the Internet Archive (archive.org), and state or county archive and library sites.
- **Choose collections that could hold the answer.** For a death: the state death index or certificates, cemetery and burial records, obituaries and local newspapers, probate. For parents: birth, marriage and death records, then census households. For places: census, city directories, draft cards. Prefer the collection that covers the right place and years over a general name search.
- **Say what you are doing.** Call `report_progress` (status `searching`) when you move to a new collection, in one plain sentence.
- **Save each candidate as you find it.** Call `submit_finding` at once, before going on: the record's title as the archive shows it, the archive, the collection, a lasting https link to the record or index entry, the date, certificate number or page, what agrees with the clues, what conflicts or is missing, the individual facts the record states, and why it may or may not be this person. One record is one finding; do not wait to batch them.
- **Follow leads.** When a record names a spouse, parent, informant, address or cemetery, use it to search again for the same question, and say in the next finding which record the lead came from.
- **Record every source you searched.** For each requested source call `report_archive_search` with status `searched`, the actual collection, the names and dates tried, and the link, including when nothing was found.
- **Do not repeat.** Skip anything in `already_saved` or `searches_already_reported` unless you are adding something new.

## When an archive needs sign-in, a human check or a subscription

Never type a password, pass a CAPTCHA, sign up, start a trial or pay. Instead:

1. Call `report_archive_search` for that source with status `needs_user` and the exact step, including the page to open (for example: "Open https://www.ancestry.com/account/signin in Chrome and sign in").
2. Carry on with the other sources. Findings already saved stay saved.
3. Tell the person in chat exactly what to open and do, and that the search stays pending in Kinfolio. Give the words to resume: "Start my Kinfolio search for <name>".
4. Do not call `finish_research_task` while a source is waiting. Leave the search open.

Only the person can skip a source; they do that on the question's page in Kinfolio.

## Interrupted or resumed

Repeat the same steps from `find_person`. `begin_search` resumes the same search: it returns what is already saved and already searched and a new `check_id`. Run the browser check again, because access may have changed, then continue with the sources still outstanding.

## Finishing

Call `finish_research_task` only when every requested source has been searched or skipped by the person: outcome `found` when at least one candidate was saved, otherwise `no_match`, with every collection, the names and the date range tried. If Kinfolio answers that sources are still outstanding, the search stays open; say so.

End with a short summary in chat: candidates saved (title and why), sources searched, what is waiting on the person and the exact words to resume. Remind them the candidates are waiting for their review in Kinfolio.
