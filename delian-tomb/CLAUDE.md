# The Delian Tomb — Campaign Project

## What This Is
A D&D campaign journal for a group playing **The Delian Tomb**. This project contains session transcripts, summaries, and character pages. Claude helps produce polished session summaries and maintain a running narrative.

## The Golden Rule: NO SPOILERS

**NEVER include information the players have not yet discovered in-game.** This is the most important rule in this project.

- Only reference campaign/module knowledge that has already been revealed in the transcripts.
- Do not hint at, foreshadow, or allude to future events, NPC true identities, or plot twists from the published module that the players haven't encountered yet.
- If unsure whether the players know something, leave it out.

## Project Structure

```
delian-tomb/
  transcripts/          # Raw session transcripts
  summaries/            # Polished session summaries (Claude-written)
  characters/           # Character pages (generated from session content only)
  the_story_so_far.md   # Running narrative and tracker
```

## Workflow: Adding a New Session

1. Drop a new transcript into `delian-tomb/transcripts/`.
2. Run `/delian-tomb-new-session <number>` to process it.
3. Review the output and request edits.

## Summary Format

Each summary should include:
- **Session number and title** — a short evocative title
- **Characters present** — who was there this session
- **Recap** — 1-2 sentence reminder of where we left off
- **Narrative summary** — past tense, third person, engaging prose
- **Key discoveries & decisions** — bullet list
- **Open threads** — what's unresolved
- **Notable quotes** — funny or memorable lines

## Tone
- Write like a campaign chronicler: vivid but concise.
- Preserve the humor and personality of the group.
- Use character names, not player names, in the narrative.

## This Campaign: DM's Journal

The user is the **DM** of this campaign. The site is read by the **players**, so the no-spoilers rule applies to the players' knowledge.

- **Source adventure**: The Delian Tomb (a Patreon post; Claude can't fetch it). Never fill gaps from the published adventure. Write only what happened at the table. The DM narrates the creatures as "cat-like creatures" (half goblin, half cat), so call them that.
- **Rules**: D&D 5e, 2024 rules. Characters started at level 1.
- **Private intake** lives in `_intake/` (gitignored, excluded from the build): `characters.md` holds player names and **full written backstories**, and `dm_notes.md` holds spellings and secrets. Use them to understand the story, but **never publish them**:
  - Natasha's, Toby's and Olga's full backstories are private until revealed in play. Character pages and summaries may only contain what was said at the table.
  - Player names never appear on the site.
- **Transcripts** come from Notion's meeting notes (one shared microphone; speaker labels A–W are meaningless). Identify speakers by content, and only attribute a quote when the context makes the speaker clear (who was just addressed, who is described, what their character would do); otherwise leave it unattributed. Table talk mixes English with some Dutch.
- **Speaker hints** (confirmed by the DM): Olga is the spiritual one (symbols, meanings, cacao). Natasha is the money-minded, sassy one. Dagmar drinks and is blunt. Toby is the nature/animal one.
- **Names**: Ignal (the smith, transcribed as Igno/Iggal/Igne), Dira (his daughter; transcribed as "Dila"/"Dara"), Jacque (the waiter), Daggerford (also "Daggerforth"), the Boar Woods.
- **Journey regions** are declared in `delian-tomb/journey.html` (`town`, `woods`, `tomb`). Add new ones there before using them in `_data/delian-tomb/journey.yml`.
