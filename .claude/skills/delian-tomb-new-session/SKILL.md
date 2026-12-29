---
name: delian-tomb-new-session
description: Process a new The Delian Tomb session transcript into a polished summary and update the campaign
argument-hint: <session-number>
disable-model-invocation: true
---

# The Delian Tomb — New Session Processing

Process the transcript for session **$ARGUMENTS** and produce all campaign journal updates for the The Delian Tomb campaign.

## Steps

1. **Read context**: Read `delian-tomb/CLAUDE.md` (DM-campaign rules, private intake). Then read `delian-tomb/the_story_so_far.md` and the previous session's summary from `delian-tomb/summaries/` to understand where the story left off.

2. **Read the new transcript**: Read the full transcript at `delian-tomb/transcripts/transcript_session_$ARGUMENTS.md`. It will be large — read it in chunks to get everything.

3. **Write the session summary**: Create `delian-tomb/summaries/summary_session_$ARGUMENTS.md`. Start the file with Jekyll front matter, then the content:
   ```
   ---
   layout: session
   title: "Session $ARGUMENTS: [Evocative Title]"
   session_number: $ARGUMENTS
   permalink: /delian-tomb/sessions/$ARGUMENTS/
   campaign: delian-tomb
   ---
   ```
   Followed by:
   - **Characters present**: Who was there this session
   - **Recap**: 1-2 sentences on where last session left off
   - **Narrative summary**: Past tense, third person, broken into ### sections by major scene. Engaging prose — not bullet points.
   - **Key discoveries & decisions**: Bullet list
   - **Open threads**: What's unresolved
   - **Notable quotes**: Funny or memorable lines

4. **Update the running narrative**: Edit `delian-tomb/the_story_so_far.md`:
   - Update the "Last updated after" line
   - Add a new `## Chapter N` section with the session's events as continuous narrative prose
   - Update **The Party** section if any character details changed
   - Update **What We Know** — add new NPCs, lore, inventory
   - Update **Open Threads** — add new questions, resolve answered ones

5. **Update the NPC directory**: Edit `_data/delian-tomb/npcs.yml`:
   - Add a new YAML entry for every named NPC the party met or learned about for the first time
   - Update the `last_session` field on existing entries that appeared again
   - Update `status`, `location`, or `long` if anything important changed (defeated, joined as ally, moved, revealed information)
   - Use only knowledge the party has gained in-game — no spoilers
   - Status values: ally | neutral | hostile | defeated | missing | deceased | unknown

6. **Update the journey timeline**: Edit `_data/delian-tomb/journey.yml`:
   - Add a stop for each notable location the party visited this session
   - Add region banners and lines as the party enters new areas
   - Every `region:` key used must be declared under `regions:` in `delian-tomb/journey.html` (key, label, color)

7. **Update the website**:
   - Add the new session to the card lists in `delian-tomb/index.md` and `delian-tomb/sessions.md`
   - Update character pages in `delian-tomb/characters/` with any new information revealed this session

8. **Present results**: Show the user the new summary and a brief changelog of what was updated (story, NPCs, journey, characters).

## Critical Rules

- **NO SPOILERS**: Never include information from the published module that the players haven't discovered in their sessions.
- **Tone**: Write like a campaign chronicler. Vivid but concise. Preserve the group's humor and personality.
- **Character names**: Use character names, not player names, in the narrative.
- **Consistency**: Match the prose style of existing chapters in `the_story_so_far.md`.
