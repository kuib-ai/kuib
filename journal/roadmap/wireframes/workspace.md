---
screen: workspace
kind: route
status: exploring
sizes: [202x45]
implements: []
---

# workspace

## Motivation

kuib's window 0 inside the owner's tmux session: the orchestrator the owner talks to, and a board
of every agent with what it was primed with. Agents keep their own tmux windows and native TUIs;
this screen never redraws them. It exists for the primary problem — priming — so it must never
obscure which primer each agent was given, what a proposed primer contains, or what it replaces.
Direction and rulings: [[roadmap/research/product-definition-2026-12-18]]. Sized to the owner's
foot terminal (202×45 with the tmux status line). Frames were rendered in a headless tmux and
captured; the bottom row stands in for the tmux status line. Content is made up.

## Variant A — orchestrator and agent board side by side

### Working: the builder is primed and running, the reviewer needs approval

```
┌─ orchestrator · claude · opus · desktop-app ───────────────────────────────────────────────────────────────────────────────────┐┌─ agents · 3 ─────────────────────────────────────────────────────────┐
│ you ›                                                                                                                          ││ designer   claude · opus             ✓ done 12m                      │
│   the session store stays behind one interface; nothing outside it touches sqlite                                              ││   primed   #inference-scope                                          │
│                                                                                                                                ││                                                                      │
│ orchestrator ›                                                                                                                 ││ builder    agy · gemini 4 neon       ● working 4m                    │
│   Agreed. That settles the boundary we went back and forth on: one SessionStore interface, and sqlite lives only inside        ││   primed   #session-store #gotchas                                   │
│   event-log-sqlite. Opening the builder.                                                                                       ││   now      editing packages/engine/src/session.store                 │
│                                                                                                                                ││                                                                      │
│ orchestrator ›                                                                                                                 ││ reviewer   claude · opus             ▲ needs you                     │
│   Opened builder in window 2 · agy · gemini 4 neon                                                                             ││   primed   #session-store                                            │
│   primed with  #session-store 6 turns   #gotchas 3 turns                                                                       ││   asks     run pnpm test packages/engine                             │
│   brief        implement SessionStore over event-log-sqlite; tests in packages/engine                                          ││            a approve · d deny · o open window 3                      │
│                                                                                                                                ││                                                                      │
│ orchestrator ›                                                                                                                 ││ ── primers ───────────────────────────────────────────────────────── │
│   The reviewer wants to run the test suite. Approve on the board, or open window 3.                                            ││                                                                      │
│                                                                                                                                ││ #session-store     6 turns · orchestrator · 10:39                    │
│                                                                                                                                ││ #gotchas           3 turns · orchestrator · 09:15                    │
│                                                                                                                                ││ #inference-scope   9 turns · designer · yesterday                    │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│ ┌─ message the orchestrator ─────────────────────────────────────────────────────────────────────────────────────────────────┐ ││                                                                      │
│ │ ›                                                                                                                          │ ││                                                                      │
│ └────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘ ││                                                                      │
│ enter send · ^p prime · ^t take over an agent · ^a approve · tab board                                                         ││                                                                      │
└────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘└──────────────────────────────────────────────────────────────────────┘
 0:kuib*  1:designer  2:builder  3:reviewer!                                                                                                                  builder working · reviewer needs you  10:47
```

### The orchestrator proposes a primer: picked turns, tool output left out, one earlier turn flagged

```
┌─ orchestrator · claude · opus · desktop-app ───────────────────────────────────────────────────────────────────────────────────┐┌─ agents · 3 ─────────────────────────────────────────────────────────┐
│ you ›                                                                                                                          ││ designer   claude · opus             ✓ done 12m                      │
│   (a). nothing outside it touches sqlite                                                                                       ││   primed   #inference-scope                                          │
│                                                                                                                                ││                                                                      │
│ orchestrator ›                                                                                                                 ││ builder    agy · gemini 4 neon       ○ not opened                    │
│   Agreed. Before I open the builder, here is the primer I would give it, cut from this conversation:                           ││   waits    for #session-store                                        │
│                                                                                                                                ││                                                                      │
│   ┌─ primer #session-store · proposed · 5 of 7 turns ────────────────────────────────────────────────────────────────────────  ││ reviewer   claude · opus             ○ not opened                    │
│   │ ✓ 10:31  you           one interface for the session store, or let the engine read sqlite directly?                        ││                                                                      │
│   │ ✓ 10:33  orchestrator  (a) an interface: engine never sees storage. (b) direct reads: faster, but couples engine to sqlite ││ ── primers ───────────────────────────────────────────────────────── │
│   │ ✗ 10:35  tool          read packages/event-log-sqlite/src/index.ts · 412 lines   tool output, left out                     ││                                                                      │
│   │ ✓ 10:36  orchestrator  (b) would also make the replay tests depend on a database file.                                     ││ #session-store     proposed · 5 turns · 1 flagged                    │
│   │ ✓ 10:38  you           (a). nothing outside it touches sqlite                                                              ││ #gotchas           3 turns · orchestrator · 09:15                    │
│   │ ✓ 10:39  orchestrator  Agreed: one SessionStore interface. Rejected: direct sqlite reads (couples engine to storage).      ││ #inference-scope   9 turns · designer · yesterday                    │
│   │ ! 08:50  you           "event log writes stay append-only"   10:38 depends on this · include?                              ││                                                                      │
│   └─ y accept · i include flagged · e edit turns · v view as the builder sees it · n cancel                                    ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│ ┌─ message the orchestrator ─────────────────────────────────────────────────────────────────────────────────────────────────┐ ││                                                                      │
│ │ ›                                                                                                                          │ ││                                                                      │
│ └────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘ ││                                                                      │
│ enter send · ^p prime · ^t take over an agent · ^a approve · tab board                                                         ││                                                                      │
└────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘└──────────────────────────────────────────────────────────────────────┘
 0:kuib*  1:designer  2:builder  3:reviewer!                                                                                                                       primer proposed · builder waits  10:40
```

### Back from talking to the designer: prime the orchestrator, flag what the new agreement replaces

```
┌─ orchestrator · claude · opus · desktop-app ───────────────────────────────────────────────────────────────────────────────────┐┌─ agents · 3 ─────────────────────────────────────────────────────────┐
│ you ›                                                                                                                          ││ designer   claude · opus             ◆ talked with you               │
│   tell the designer to wait for me, I want to go through the edge cases with it                                                ││   primed   #inference-scope                                          │
│                                                                                                                                ││   turns    14 with you · 11:02 to 11:26                              │
│ orchestrator ›                                                                                                                 ││                                                                      │
│   Done. The designer is waiting for you in window 1.                                                                           ││ builder    agy · gemini 4 neon       ● working 31m                   │
│                                                                                                                                ││   primed   #session-store #gotchas                                   │
│   ── you talked to the designer directly · window 1 · 14 turns · 11:02 to 11:26 ────────────────────────────────────────────   ││   next     #edge-cases at its next step                              │
│                                                                                                                                ││                                                                      │
│ orchestrator ›                                                                                                                 ││ reviewer   claude · opus             ○ idle                          │
│   Welcome back. Prime me with what you agreed there? This is the part I would take:                                            ││   primed   #session-store                                            │
│                                                                                                                                ││                                                                      │
│   ┌─ primer #edge-cases · from the designer · 4 of 14 turns ─────────────────────────────────────────────────────────────────  ││ ── primers ───────────────────────────────────────────────────────── │
│   │ ✓ 11:09  you       what happens when two devices append to the same session at once?                                       ││                                                                      │
│   │ ✓ 11:12  designer  Lock per session, or sequence numbers that reject stale writes. Locks break offline devices.            ││ #edge-cases        proposed · 4 turns · designer                     │
│   │ ✓ 11:18  you       sequence numbers. a stale write is rejected and the device refetches                                    ││ #session-store     6 turns · orchestrator · 10:39                    │
│   │ ✓ 11:19  designer  Agreed. SessionStore.append takes the expected sequence number and fails on mismatch.                   ││ #gotchas           3 turns · orchestrator · 09:15                    │
│   │ !                  replaces part of #session-store (10:39): append takes a sequence number · mark old turn replaced?       ││                                                                      │
│   └─ y accept · r mark replaced · e edit turns · n cancel                                                                      ││                                                                      │
│                                                                                                                                ││                                                                      │
│   then pass #edge-cases to   [x] builder   [x] reviewer                                                                        ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│ ┌─ message the orchestrator ─────────────────────────────────────────────────────────────────────────────────────────────────┐ ││                                                                      │
│ │ ›                                                                                                                          │ ││                                                                      │
│ └────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘ ││                                                                      │
│ enter send · ^p prime · ^t take over an agent · ^a approve · tab board                                                         ││                                                                      │
└────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘└──────────────────────────────────────────────────────────────────────┘
 0:kuib*  1:designer  2:builder  3:reviewer!                                                                                                               back from designer · 1 primer to review  11:27
```

### One interface: annotating the designer's conversation, then sending it or cutting it into a primer

After the 2026-12-19 ruling "1 single interface; 1 single way to read the text" with the owner's annotate plugin built in: agents are drawn by kuib, switched with the tab row, and talking to the designer directly means focusing its conversation here. The "window 1" references in the frame above predate that ruling.

```
  orchestrator    designer ◆    builder ●    reviewer ○
┌─ designer · claude · opus · desktop-app · annotating ──────────────────────────────────────────────────────────────────────────┐┌─ annotation · 2 passages ────────────────────────────────────────────┐
│   you ›                                                                                                                        ││ [1] designer · 11:12                                                 │
│     what happens when two devices append to the same session at once?                                                          ││     Or sequence numbers: each append carries the sequence it         │
│                                                                                                                                ││     expects, and the store rejects a stale write. The device then    │
│   designer ›                                                                                                                   ││     refetches and retries.                                           │
│     Two ways. A lock per session is simple, but a device that goes offline holding the lock blocks everyone                    ││                                                                      │
│     until the lock times out.                                                                                                  ││ [2] designer · 11:19                                                 │
│ ▌   Or sequence numbers: each append carries the sequence it expects, and the store rejects a stale write.  [1]                ││     One edge case: a device that was offline for a long time replays │
│ ▌   The device then refetches and retries.  [1]                                                                                ││     many appends at once, and every one after the first is stale. It │
│                                                                                                                                ││     should refetch once and rebase its queue, not retry each write.  │
│   you ›                                                                                                                        ││                                                                      │
│     sequence numbers. a stale write is rejected and the device refetches                                                       ││ ── your message ──────────────────────────────────────────────────── │
│                                                                                                                                ││ [2] is the one I care about: the phone can be offline for a day.     │
│   designer ›                                                                                                                   ││ Rebase the queue, and tell me how many writes were rebased.          │
│     Agreed. SessionStore.append takes the expected sequence number and fails on a mismatch.                                    ││                                                                      │
│ ▌   One edge case: a device that was offline for a long time replays many appends at once, and every one  [2]                  ││ ── send to ───────────────────────────────────────────────────────── │
│ ▌   after the first is stale. It should refetch once and rebase its queue, not retry each write.  [2]                          ││ (•) designer    ( ) orchestrator    ( ) builder                      │
│                                                                                                                                ││ [ ] also cut [1] [2] into a primer                                   │
│   you ›                                                                                                                        ││                                                                      │
│     what does the user see when that happens?                                                                                  ││ m mark · enter send · ^p cut as primer · esc close                   │
│                                                                                                                                ││                                                                      │
│   designer ›                                                                                                                   ││                                                                      │
│     Nothing, unless a rebased write conflicts with one from another device. Then the device keeps its                          ││                                                                      │
│     version as a draft and asks.                                                                                               ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
│                                                                                                                                ││                                                                      │
└────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘└──────────────────────────────────────────────────────────────────────┘
 0:kuib*                                                                                                                                                          annotating designer · 2 passages  11:21
```
