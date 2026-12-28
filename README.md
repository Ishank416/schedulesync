# ScheduleSync

**Is my class happening, when, and where?**

Classes get cancelled, moved and shifted online through scattered group-chat
messages. ScheduleSync turns those messages into one corrected timetable for
today — and shows exactly why it changed.

Built for the JioCoder Hackathon, January 2027.

## The problem

Every student has lived this morning:

1. "DBMS class is cancelled today"
2. "Correction: DBMS at 2 PM in Lab 3"
3. "Maybe DBMS will be online"

Three messages, three different answers. WhatsApp carries the requests, but
nobody maintains the *current* truth. Students guess, reach the wrong room,
or skip a class that was actually happening.

## How it works

1. **Paste, don't retype** — the CR forwards one message. ScheduleSync reads
   the subject, time, room and type of change, from short informal messages
   ("2 PM, Lab 3" → 2:00 PM, Lab 3).
2. **Contradictions, resolved by source** — every message becomes a *claim*,
   never a direct edit. Teacher notices (rank 3) outrank CR updates (rank 2),
   which outrank student messages (rank 1). A later correction from an equal
   or higher source wins. Uncertain rumours ("shayad…") are shown as
   *unconfirmed* and never silently rewrite the timetable. A lower-ranked
   claim against an official decision is saved as *disputed*.
3. **Always ask "why?"** — every change keeps its source message and the rule
   that applied it. Any change can be undone.

## Features in this demo

- Today view with next-class card and a corrected timeline
- Paste-to-update message parsing (cancel / move / online / room change /
  extra class / two-class swap), with a live "Reading:" preview before you
  apply, time ranges ("2-3 PM"), Hinglish times ("2 baje"), LT/seminar-hall
  rooms, and guards against duplicates, "not cancelled" and tomorrow's updates
- Source-ranked conflict resolution (confirmed / unconfirmed / disputed)
- "Why?" evidence sheet for every changed class
- Undo **and redo**, reset, manual add-a-class, and full **edit/delete** for
  any class (subject, time, room, teacher, status) with validation
- **Timing-clash detection** — overlapping classes are flagged in a banner,
  and edits that would create a clash are blocked with an explanation
- **Search + status filter** for the timetable (press `/` to search)
- **Class alerts** — every change lands in an in-app notification centre
  with an unread badge; optional browser notifications when the tab is hidden
- **Export anywhere** — calendar file (.ics for Google/Apple Calendar),
  spreadsheet (.csv), full JSON backup + restore, and a clean print view
- **Bulk paste** — several messages, one per line, applied in order
- **Dark mode** (follows the system, toggle in the header, remembered)
- Live **countdown** to the next class, refreshed every minute; after the
  last class it shows tomorrow's first class instead of a stale one
- Guided judge demo: each step is narrated in a sticky progress bar
  (message → outcome), steps tick off with the expected result, and it can
  be stopped anytime; it ends with a one-tap "Why DBMS?" evidence view.
  Respects `prefers-reduced-motion`
- "Copy for WhatsApp" — one tap copies today's corrected timetable as a
  plain-text message to drop back into the class group
- Day summary line (classes on / cancelled / free slots) and a segmented
  Teacher / CR / Student source picker for faster pasting
- Student phone preview + cross-tab live sync (localStorage `storage` event)
- One-click judge demo: a full college morning in about 10 seconds
- Mobile-first, single file, no build step, works offline

## Run it

Open `index.html` in any browser. That's it.

For judging, click **Run the demo** — a sticky guide narrates each step as
it replays: DBMS cancelled → correction moves it to 2 PM Lab 3 → a student
rumour is marked unconfirmed. It finishes with a **Why DBMS?** button that
opens the full evidence trail.

## Production architecture (next step)

The demo is deliberately backend-free so judges can test it instantly.
The data model is Supabase-ready:

| Table | Purpose |
|---|---|
| `classes` | One row per class group |
| `members` | Students + CR/teacher roles |
| `weekly_slots` | The base timetable |
| `claims` | Every pasted message, its source rank and the rule outcome |

In production, message parsing moves to Gemini structured output behind a
Supabase Edge Function (API key never reaches the browser), and the
cross-tab sync becomes Supabase Realtime so the whole class updates live.
The conflict rules and UI stay exactly as they are in this demo.

## Honest limits

- The demo parser is rule-based; unusual phrasings may need the manual form.
  AI extraction is the production replacement, with the same review flow.
- Someone (the CR) still has to forward the message — ScheduleSync does not
  read WhatsApp groups automatically.
- One class group in the demo; multi-class support is a data-model change,
  not a redesign.
