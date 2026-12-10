# Kinfolio research skill

Family-history research with your private [Kinfolio](https://kinfolio.xyz) notebook, for Claude Code and Codex.

Say **"Start my Kinfolio search for Rosa"** (with your relative's name). Your assistant finds the relative in your notebook, or asks for the minimum clues and adds them. It searches open archives and FamilySearch in your own browser, saves each candidate record with its citation under the right person, and shows progress on your phone. You review every candidate; nothing is added to your tree for you.

## Install

Paste one line into Terminal, sign in to Kinfolio in the browser page that opens, and press **Connect**.

Claude Code:

```
sh -c "$(curl -fsSL https://kinfolio.xyz/skill/install-claude.sh)"
```

Codex:

```
sh -c "$(curl -fsSL https://kinfolio.xyz/skill/install-codex.sh)"
```

Or add this repository as a plugin marketplace yourself:

```
claude plugin marketplace add Fuzzyslippers412/kinfolio-skill
claude plugin install kinfolio@kinfolio
```

## Remove

```
sh -c "$(curl -fsSL https://kinfolio.xyz/skill/remove-claude.sh)"
sh -c "$(curl -fsSL https://kinfolio.xyz/skill/remove-codex.sh)"
```

Then open a research plan in Kinfolio, choose **Manage**, then **Disconnect**.

## What is in here

- `plugins/kinfolio/skills/kinfolio-research/SKILL.md`: how the assistant researches.
- `plugins/kinfolio/.mcp.json`: the Kinfolio connector address, `https://kinfolio.xyz/mcp`. You sign in from your browser; nothing private is stored in this repository.
- `.claude-plugin/` and `.agents/plugins/`: the marketplace files for Claude Code and Codex.

## What the assistant can and cannot do

It can find a relative by name, add a relative and question from clues you give in chat, start or resume a search, save candidate records with citations, and record which sources were searched. It cannot delete anything, change your family tree, or see another person's notebook. It never types a password, passes a human check, starts a trial or pays. On Ancestry you run the search yourself and the assistant records what you report.

## Where your data goes

- **Kinfolio (kinfolio.xyz):** the relatives, questions, progress and candidate records are read from and saved to your own Kinfolio notebook, and kept there until you delete them.
- **Archive sites:** to search, your assistant enters the relative's name, place and dates into archive sites in your own browser: open collections such as the Library of Congress, the National Archives Catalog and the Internet Archive, and FamilySearch. Nothing else from your notebook is sent to them.
- **Nowhere else.** The skill sends no data to any other service.

Help: https://kinfolio.xyz/help · Privacy: https://kinfolio.xyz/privacy · Terms: https://kinfolio.xyz/terms

Kinfolio is independent and is not affiliated with Anthropic, OpenAI, Ancestry or FamilySearch.
