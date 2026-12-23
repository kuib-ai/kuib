# Product definition — what kuib is (session notes)

Research date: 2026-12-18. Status: in conversation with the owner; paused 2026-12-19 night.

Where it stands: rulings so far — primers (the name and the thesis), primers as a complete set
picked by agents, orchestrator primes and primers move in every direction, one interface with
annotate built in, agent-driven only with no editor, WireGuard first, engine before UI, inference
kept for single calls, Ana first and Ana runs on the subscription harnesses. Next: measure voice
latency through a headless Claude Code turn; check whether Cohere Transcribe trains on MPS with a
one-hour subset; read the Cohere Transcribe 2.0 cards; set up the three-arm primer test. Canvas:
design/tui.figr (direction, Ana, tmux sketch, shots, engine, build split).

## Why this is being asked

The owner's concern: "there are 100s of them by now" — building another agent TUI is not a
product. The question is what kuib is before any screen or technology.

## The owner's answers so far (their words, lightly trimmed)

- What it is: "i don't know yet honestly what it is". First user: the owner, daily.
- **Ana**: "one singular agent that can be driven through voice … something that is persistent
  and that can wake up by itself and can interact on things by itself based on some particular
  events that it receives. … it should be proactive and help me make some decision that I'm
  missing, rather than me driving it. … something like a companion … something that I can reach
  to always, and something that can also reach back to me with … reminders or some events."
- What should make Ana reach back is hard to state: "very, very dynamic and maybe it can keep
  changing on a day to day basis."
- Hardware (not the point now): a ReSpeaker microphone array, possibly wireless, with an
  existing speaker, instead of jailbreaking an Echo.
- **One core**: "we can keep one single core for both of them. So I also require a coding agent."
- **The workflow the owner is comfortable with today**: "one single orchestrator chat that I
  always speak to, and it has access to my Tmux session and it can spawn any coding agent that
  it wants" — which agent is chosen "based on the work and … the kind of load that is required
  … in real time."

### The workflow in detail (second message, 2026-12-18)

- The orchestrator runs on Claude Code (Opus, and its harness keeps a persistent setup running).
  It is "the only session that I myself talk to". It reaches the whole box through tmux and opens
  any coding agent, chosen by load and use case.
- **"Agent" = any provider, any CLI tool, any coding agent with a specific configuration of a
  model.** Typical roles: a *designer* (engineering design: which modules and files change, where
  the boundaries go so the code is less buggy and performant), then a *builder* (currently
  Antigravity with Gemini 4 Neon: fast and does some deep work), then a *reviewer* (usually Opus).
  It scales: parallelism is decided with the orchestrator.
- **The gap: context reuse.** "every time any agent starts reading files, every time the result is
  different in what it has read through and what it has assumed about the entire code base." The
  wish: club a chunk of context (what to build on, assumptions, gotchas, ways of work to avoid)
  into an arrangement that can be shared across every worker and referred to elsewhere "without
  explaining to it the whole thing or without giving it that specific set of files to read" —
  ideally reusing the provider's cache to make it faster. This is what **discussions** meant.
  "a potential novelty … a specific feature that I found to be missing on all … configurations
  of my workflow."
- **Constraint: subscriptions, not API keys.** "I possibly cannot use an API key for any of my
  coding purposes. I will have to rely on these harnesses such as Claude Code and Codex and Cursor
  or maybe Antigravity." Building a custom harness for everything is not possible. "the inference
  package maybe might be moot" — perhaps relevant for Ana, perhaps a thin layer, but "for model
  inference and all that, I don't think it's really worth it to build it that way."
- **Multi-device**: "that single CLI to exist everywhere, but all of those CLIs should share one
  single session, one single place of work." Streaming over the WireGuard mesh is the easy part.
  "this is reason enough to start building it. But the approach of building is now a lot
  different." Still to figure out what to build.

- **ACP**: the owner is building, at their place of work, a desktop application that drives the
  harnesses on their native subscriptions over ACP, "so I have handled a lot of the things. You
  don't have to build from scratch" — a reference to start from. The owner wants a visualization
  of the direction next.

### What discussions are for (third message, 2026-12-18)

- **Not caching.** "caching is not the point … what gets improved is basically the value and
  experience of reloading older context, of reusing older context."
- Why caching dropped out: "caching was a problem earlier, but now if I use the subscription usage
  itself, it's really not that much of a problem … not as big of a saving as it was for the API
  credits."
- **The conversation, not the file.** "Even with a file, the way the model has understood
  something is pretty different every single time it reads, but if I give it the conversation
  itself, then it knows what it should assume on itself. … If I already share some kind of AI
  reasoning where I mention it what it should have thought … that's the bigger ask."
- **The name for it: "maintenance of quality across agent calls."** Today it is inconsistent:
  flaky code, inconsistencies between implementations, "the potential to break things of the past
  because it has understood differently even after giving context." "That's what I feel like
  would be the major unlock."
- Matches the v1 scoping in [[roadmap/items/R101-context-transparency-and-control]]: a saved
  message-set is referenceable context, "not boiled down into a markdown summary".

### Ana and the workflow (fourth message, 2026-12-19)

- Does not know the current standard for voice; notes Claude has added a voice-to-voice mode,
  "maybe it uses the reasoning models itself".
- Ana must reach the whole workflow: "I can ask Ana itself to let me know what's the status on …
  some kind of desktop app work that I had left running." "I want of course all of these
  interfaces to have access to every single thing across my workflow."
- "maybe both of them can share the exact same code. I think they are mostly the same thing" —
  the difference is session creation and how topics are initiated in Ana.
- Open and hard: "very complicated to keep it relevant … or maintain different topics … I can
  also talk about many different things with Ana. I don't know how session management or context
  management should happen there."

### Topics are not discussions (fifth message, 2026-12-19) — owner's correction

- **"discussion is something that's local to coding agents."** A topic in Ana is a
  conversation: "the conversation is the best word".
- The origin of Ana: opening a laptop to install RAM, or opening the Echo to jailbreak it, and
  talking hands-free while working — "there are five screws, then which ones to open? … it has
  three or four USB ports and … two or three UART interfaces, like which are the ones that I
  should interact with." At the same time the owner may ask about the status of some work.
- "Ana will have a separate management of context entirely and maybe it will be one single chat
  where all of these are shallowly managed … yet to be discussed … I don't know how the quality
  and everything gets affected based on how we arrange the context."
- "have the ability to have separate conversations with the exact same person parallelly is
  kind of something no human can do … I think mostly it will be one single conversation where I
  talk about many separate things."
- Superseded from this session: the draft that Ana is the orchestrator with a voice and that
  Ana's topics are discussions.

### Ruling: the name is "primer" (2026-12-19)

- The owner chose **primer** for a curated chunk of the orchestrator conversation (turns plus
  reasoning) that a coding agent starts from: "primed with something, making it prime before it
  begins … Let's call it primer from now on". "discussion", "conversation" and similar words keep
  their plain English meaning. The protocol's `discussionID` (D009) is to be renamed later.
- The owner, after this: "I am currently in the blank. I don't even know how to proceed with
  getting this done."
- Voice research for Ana: [[roadmap/research/voice-assistant-landscape-2026-12]].

### Ruling: stay inside tmux (2026-12-19)

- "this orchestrator and multiple agents kind of thing … we can also make it natively right in
  the CLI … I would of course still use Tmux, but maybe inside Tmux I could ask it to manage all
  these agents by itself. … I shouldn't leave Tmux … it is the default for multiplexing multiple
  things. So I don't think I should leave Tmux and make a separate thing."
- Consequence drafted on the canvas: kuib is one tmux window (orchestrator + agent board); agents
  keep their own windows; kuib drives tmux rather than replacing it (unlike Kiro's kmux, Herdr or
  Claude Code's Agent View).

### Ruling: priming first, small effort (2026-12-19)

- The coding-agent side "is quite heavy and it is quite complicated"; whether to bundle tmux or run
  on top of it is undecided. "I don't feel like giving much effort because my current workflow is
  already pretty good and solved to some degree."
- Wanted beyond that: what Claude Code fails to provide natively — configuring and turning off
  some of its behaviour, what it takes in, how MCPs run: "some particular things … I want to gain
  control over."
- **Primary problem: priming** — "currently very, very missing and very dynamic and quite
  uncertain … inefficient is the term that describes it best. So, that is the primary thing that
  I want to solve."
- Consequence on the canvas: scope is now primers, then control of what each harness loads; the
  tmux workspace, devices and Ana move to later.

### The thesis behind primers (2026-12-19)

- "messages that I pass and that the agent has understood and it passes back to me, like this is
  one of the best modes of context … of anything. Rather than plain reading files because in files
  there are so many unrelated things as well. That you don't know what you should consider."
- "that is the primary reason that models read differently the same file … the understanding
  that it receives … is so different … because there are so many unrelated things as well. So
  that is what basically I want to try to solve."
- Drafted consequence (not yet ruled): a primer keeps the messages and the agent's restatements
  and reasoning, and leaves out raw tool output (file dumps) by default, since that is the same
  noise files carry.

### Validation of the primer thesis (2026-12-19, asked for by the owner)

The owner asked: "don't believe me blindly and don't help me build something that doesn't make
sense. Validate my claims." Assessment, from known published work (cited from memory, not
re-checked this session):

- **Holds: irrelevant context hurts.** Shi et al. 2023, "Large Language Models Can Be Easily
  Distracted by Irrelevant Context"; Liu et al. 2023, "Lost in the Middle"; Chroma 2025, "Context
  Rot". Accuracy drops as unrelated material is added.
- **Holds, and is the stronger reason: decisions are not in the files.** Cognition 2025, "Don't
  Build Multi-Agents": subagents given partial context make conflicting implicit decisions; share
  full agent traces, not just task messages. Files hold code, not why it was decided.
- **Overstated: "the primary reason" agents differ is noise in files.** Other causes: each agent
  reads different files in a different order (exploration path), sampling, model differences,
  and decisions written nowhere. Priming fixes the last fully and the first partly.
- **Risks:** a raw conversation has its own noise (dead ends, superseded ideas, corrections), so
  curation matters and must be cheap; an agent's misunderstanding in the conversation spreads
  consistently to every worker (consistent is not correct); a primer goes stale as code moves;
  pasted text reads as someone else's conversation, while forking a real session makes it the
  model's own past (models stay consistent with their own prior turns).
- **Tension with the draft:** Cognition argues for full traces including actions; the draft drops
  raw tool output. Untested either way.
- **The real competitor is not files but the brief the orchestrator already writes.** Within
  Claude Code, `--fork-session` already gives a worker the whole orchestrator context, uncurated.
  kuib's novelty is curation plus crossing harnesses; the test must beat both.
- **Test design:** same task, three arms — orchestrator brief only; brief + primer; forked
  session. Two builders per arm. Measure: does each restate the same assumptions before coding;
  do the two builds agree; does either break an earlier decision.

- Owner's reply: "I personally don't add much noise … my conversations with agents are quite
  iterative … we describe a lot of approaches. Then we describe some particular consequences of
  some actions, and … we agree upon one particular thing … which I really want to persist and
  keep across my agent sessions. … a me specific thing … you should still validate me."
- Assessment: the shape is right for primers (approaches, consequences, agreement is exactly the
  implicit-decision content files lack), but the rejected approaches are noise to a receiver even
  when they are signal to the owner; models handle "not this" worse than "this" and can pick up a
  rejected option. This session is an example: it holds superseded drafts (Ana as the
  orchestrator, topics as discussions, caching as the goal). Drafted consequence: a primer keeps
  the turns and adds an explicit outcome (what was agreed, what was rejected and why), the same
  shape as the journal's rulings in the owner's words.
- Correction after the owner challenged it: calling rejected approaches "noise" was wrong.
  Rejected approaches with their reasons and consequences are useful context — they tell the
  builder what not to build and what to take care of, and stop it re-proposing them. The risk is
  narrower: only when it is unclear which approach won. Evidence for that risk is moderate
  (models handle negation worse than affirmation; vendors advise saying what to do rather than
  what not to do); the owner's conversations end on the agreement, and recency works in their
  favour. The outcome line is cheap insurance, not a fix for a large problem.

### Primer and brief are additive (2026-12-19)

- Owner: "both could be complementary? additive? priming and then briefing".
- Agreed, with a division drafted: the primer is the shared understanding (approaches,
  consequences, what was agreed and rejected), the same for every worker; the brief is this
  worker's task (scope, files, what done means), different per worker. Order: primer first, brief
  last, so the actionable part sits nearest the work. Risk: the brief paraphrases a decision
  differently from the primer. Drafted rule: the brief points at the primer and never restates or
  overrides its decisions; changing a decision means a new agreement and a new primer.
- The orchestra already injects a task brief at session start; a primer goes before it. The test's
  arms are already brief / primer + brief / fork + brief.

### Primers are a UX, and a complete set (2026-12-19) — owner's ruling

- "it's not about a rule; it's about the ability/UX of priming and helping people get what they
  unlock (people mostly being myself for now …). of course if you create a bad primer it will
  negatively impact."
- The pain stated precisely: "when you ask your agent to read the last transcript; it gets the
  best of the context back but it has to spend a lot of tokens to then again find out what
  portions of the conversation the user is currently dealing with because it has to read all of it
  to act on a specific subset … i want to make this a complete set; not subset."
- So the product is the act of making a primer: picking, from one or more transcripts, the
  complete self-contained set for the work at hand, so the receiving agent never has to search a
  transcript for the relevant part. Supersedes the "outcome line" framing above as a rule.
- Validation: the hard part is completeness — a constraint set hours earlier, or in another
  session, is easy to miss, and a primer missing it is worse than the whole transcript. Drafted UX
  answers: the orchestrator proposes the cut because it was in the conversation, the owner adjusts
  it, and kuib flags turns the picked ones depend on ("this refers back to an earlier turn:
  include it?"). On subscriptions the cost of reading the whole transcript is less tokens than
  time and the chance of the agent choosing the wrong part.

### The orchestrator primes (2026-12-19) — owner's ruling

- "the orchestrator is also given the ability to prime other agents; agents managing context is
  the best UX of all" and "basically the agent only deals with the relevant portion of the
  conversation".
- Validation and drafted consequences: agrees with the earlier draft that the orchestrator proposes
  the cut. Conditions: (1) the orchestrator selects turns **by reference** and kuib copies them
  verbatim from the stored transcript — otherwise the orchestrator paraphrases and the primer
  becomes a summary; (2) it must cut from the transcript on disk, not its memory, because after
  compaction it no longer holds the original turns; (3) the owner can always see what each agent
  was primed with and change it — the R100 transparency bet in its new form.

### The user talks to workers too (2026-12-19)

- Owner: "designers and builders as well as reviewers are currently not exposed to the user at
  all; so the context and things that they're exposed to are far more detailed than the
  orchestrator; the user also has to act on that context; do we simply keep an orchestrator <-->
  user kind of workflow? me personally i talk to the designers too sometimes".
- Today's protocol: ask the orchestrator to tell the designer to wait; switch to the designer's
  tmux window; talk through specifics and edge cases directly; come back to the orchestrator.
- Assessment and drafted consequence: an orchestrator-only workflow is a bottleneck, and the
  orchestrator's account of a worker is lossy — the same problem primers solve. So **primers move
  in every direction**: any agent's conversation can be cut into a primer, and any agent, the
  orchestrator included, can be primed. Returning from a direct talk with the designer, kuib
  proposes priming the orchestrator with what was agreed there, so nobody retells it or re-reads
  the designer's transcript. Open risk: agreements made in two places can conflict; the newer one
  should be visible as replacing the older. Supports keeping agents in native tmux windows.

### The reference app is Figr (2026-12-19)

- Owner: "the desktop application that i was saying would be the good reference is `figr` itself
  through which you're currently talking to me". This design session runs in Figr, driving Claude
  Code (the session reports running within the Claude Agent SDK).
- What Figr already does that kuib needs (observed from inside the session): drives a harness
  from a host app on the owner's subscription; puts host notes before each message (open design,
  selection, comments, edits) — the host shaping context per turn; several chats working on one
  design, told what other chats changed; tools served over MCP; messages sent mid-turn surfaced
  into the running turn.
- To check: how Figr authenticates the subscription, against Anthropic's terms
  ([[roadmap/research/voice-assistant-landscape-2026-12]]: consumer credentials in third-party
  apps banned, unmodified Claude Code binary allowed, Agent SDK builds told to use API keys).

- Owner's ruling on the policy question: "personal usage is definitely allowed and safe". The
  research summary did not separate personal from third-party use and the terms were not read
  first-hand this session; re-check them if kuib is ever offered to other people.

### One interface, and a server for many sessions (2026-12-19)

- Owner: "this would also be the 1 single interface for using all of the nice agents … also making
  possible a server <--> client architecture to save on RAM for multiple sessions; idk … whether
  claude lets you do this; i think codex does through the app-server approach" and "agy also has
  the server option they recently released now".
- What is known: Codex app-server (accepts a ChatGPT plan token), opencode 2.0 (one server for
  TUI, web and desktop), Crush (clients sharing a cwd join one workspace server) and Antigravity
  1.6 (`/detach` onto a shared background server) all have a server. Claude Code: no shared server
  found; whether its background sessions share a process is unknown — to test.
- The owner develops mostly on rs10@eos (tailnet, SSH configured); this session ran on septimus.
  Measured on septimus, 2026-12-19: agy 2 processes 889 MB, codex 3 processes 490 MB, claude 1
  process 258 MB; 15.6 GB total. Measured on eos, same day: claude 3 processes 765 MB, node 3
  processes 295 MB, codex 2 processes 172 MB; **7.5 GB total**. Per session roughly 250–450 MB, so
  on eos six agents take a third of the machine.
- eos specs: MacBook Air M1 (MacBookAir10,1) on Linux, 8 cores, 8 GB RAM, 16 GB swap, 128 GB
  disk. Owner: "that's my always running machine but 8gb doesn't help with much orchestrator <-->
  workers scale." RAM is the binding limit on scale there. How much a shared server
  saves is unmeasured: per-session state stays, the duplicated runtime goes.
- Tension with the tmux sketch: one interface plus servers means agents run headless and kuib
  draws them, which gives up walking into an agent's native TUI. Drafted resolution: headless by
  default; taking over opens that same session in the harness's own TUI in a tmux window by
  resuming it (where the harness can resume a server's session), and returns it after.

### Ruling: one interface, one way to read, annotate built in (2026-12-19)

- Owner: "on the UI side i want 1 single interface; 1 single way to read the text; i also want to
  build my annotate plugin built in".
- The annotate plugin (eos: `~/dotfiles/tmux/annotate`, tmux prefix + e): opens the current pane's
  text in nvim in a popup — for Claude Code the whole conversation read from the session's own
  file, through per-program adapters, otherwise scrollback — the owner marks passages
  (`<leader>mc`), writes a message below a marker, and `:wq` copies the marked passages and the
  message to the clipboard.
- Consequences drafted: agents run headless and kuib draws every agent's conversation the same
  way; talking to the designer directly becomes focusing the designer's conversation inside kuib,
  not walking into its native TUI — this supersedes the tmux sketch's "agents keep native TUIs in
  their own windows" and the resume-to-take-over idea. Annotate built in: mark passages in any
  agent's conversation, write a message, and send it to any agent, or cut the marked passages
  into a primer — annotate is already a hand-made primer.

### Ruling: lean, agent-driven only; no editor (2026-12-19)

- Owner: "earlier on with kuib i started with the intention to also be hands on with the code by
  pair programming; i've noticed human speeds are a huge bottleneck; but human judgment is what
  holds everything together; so … my opinions have shifted towards context and understanding and
  making judgements also reflecting on similar past calls and taking decisions; so we can keep the
  interface lean as well; agent driven only; earlier we had a path to add nvim etc; we can skip all
  that; today also for code if i ever want to read i have nvim i can do it separately".
- Touches on the roadmap: [[roadmap/items/R104-editor-handoff]] and the nvim bridge (R308, in
  R011) are dropped by this; the Code surface of [[roadmap/items/R102-comprehension-layer]] goes
  with them. Not yet written into those items.
- Drafted consequences: the human's job in kuib is judgment, so the interface serves decisions —
  what is being decided, the context for it, and **similar past calls**, surfaced from the rulings
  already kept in the owner's words. Risk: with no code surface the owner judges from agents'
  accounts, the filtered-with-a-slant context primers exist to avoid; the decision view should
  quote agents' own turns, not summaries. Past calls are shown, never applied automatically, since
  similarity can be false.

### Annotate and Figr's quote (2026-12-19)

- Owner on annotate: "i find it very convenient now"; and: "it's very similar to the quote text
  that you can find on this figr app also … i can quote text like this; it's the opposite on
  there but you get the point".
- Observed from the receiving side: a Figr quote reaches the agent as a structured reference
  (`<quote from="assistant">…</quote>`), so the agent knows exactly which passage is meant and
  whose it is. Drafted consequence: in kuib a quote, an annotation and a primer selection are one
  thing — a reference to an agent, a turn and a span, not pasted text — so the same mark can be
  sent as feedback, cut into a primer, and kept as a record of the owner's judgment.

### Should the core be built? (2026-12-19)

- Owner: "the main question is should we build the core for this?" and, while it was being
  answered: "i still want to keep it wireguard first".
- Recommendation given: build only the slice of the core that tests primers and that everything
  else needs — read each harness's transcript into one neutral sequence of turns with stable turn
  IDs (Claude Code first), cut primers by turn reference copied verbatim, deliver a primer to a
  worker; then run the three-arm test before building headless driving and the one interface. The
  core is a server from the first day (on eos, reached over the WireGuard mesh, local clients
  through the same protocol); discovery and replication wait. Reusable as it stands: the event
  log, the protocol's message and part schemas (with the `excluded` flag and `discussionID`, to
  become the primer reference), and `@kuib-ai/transcript`'s fold into display entries. Mostly moot
  for now: kuib's own agent loop and the inference package.

### Inference keeps a smaller job (2026-12-19)

- Owner on R020: "do we need it? we can have some separate personal features that run our own
  inference such as collection of context as primers too that run separate from any agent; maybe
  with the separate API token quota that i have" and "that's what can help me focus on exactly
  what to build while keeping the core parts in; earlier i had to build and maintain a separate
  agent loop myself".
- Drafted consequence: no agent loop of kuib's own — the harnesses run the loops. kuib's own
  inference becomes single, short calls on the owner's API quota for kuib's own jobs: proposing a
  primer cut, finding the turns a cut depends on, noticing a newer agreement replacing an older
  one, finding similar past calls, and later Ana's small turns. The inference package is kept as
  built and scoped to what those jobs need; its broader plugin architecture is not pursued now.

### kuib's own harness for its own jobs (2026-12-19)

- Owner: "i am thinking we can adopt another open source configurable agent loop/harness setup
  something like pi.dev however that is still too big for my liking … the performance
  considerations that i have; i also want to enforce that; for that a custom harness is the only
  way … but i will ensure i don't optimise that for the main experience; of course tools and some
  specific agentic behaviour will be required for even the simplest of tasks".
- Pushback given: the jobs named so far (propose a cut, find dependencies, notice a replaced
  agreement, find similar past calls) need no tools when kuib assembles their context itself —
  the transcript turns, the primers, retrieved past rulings — and the model only judges, in one
  structured call. That is the primer thesis applied to kuib's own calls. A job that has to
  explore (read files, run commands) belongs to a harness agent. If a bounded loop is still
  needed, `packages/engine` already holds kuib's agent loop; a small read-only, step-capped use of
  it is cheaper than adopting Pi. Open: which job the owner sees needing tools.
- Owner then: "even for arriving at the structured answer it needs to be given an efficient
  interface right? or … keep it simple? thought and reasoning loops?" Answer given: the effort
  goes into the interface — how turns are presented (IDs, roles, time, tool output marked) and the
  answer's schema (IDs plus a reason each); reasoning is the model's own thinking inside the one
  call, with a budget, not a loop kuib maintains; multi-step jobs are fixed pipelines in kuib's
  code (propose, then check dependencies), and transcripts too long for one call are split by
  kuib, not explored by the model.

### Engine before UI; web as a client (2026-12-19)

- Owner: "i am a pure terminal person man but we can try making a web interface? do you think
  that's a good approach? i want to first visualise in terms of the engine though before i make
  the UI?"
- Answer given: engine first, agreed. Terminal stays the main interface; a web client is cheap
  later if the engine's protocol is clean, and is the easiest phone client over the tailnet
  (matches [[roadmap/items/R012-host-protocol-and-web-host]]: the web host is a viewer). An engine
  board was drawn on the canvas: clients, the engine server on eos, harness adapters (read and
  drive), turn store, primers, references, agreements, kuib's own calls, events, workers on the
  mesh; marked by primer slice, later, and code that exists.

- Owner: "i think that's a better way forward? … also what about ana? and how should the split be
  on building it?" Proposed split (drawn on the canvas, not ruled): A — engine primer slice (server
  on eos, Claude Code read adapter, turn store and primers, CLI), gated by the three-arm test;
  B — drive adapters, agent registry, events, references and annotate, kuib's own calls, the
  terminal client; C — Ana in parallel: voice on minerva, one conversation with threads, standalone
  first, joining the engine as a client once B has events and state; gated by the ReSpeaker.

- **Ruling: Ana first.** Owner: "i think ana is a simpler scoped problem … so let's get that over
  with first". Assessment given: simpler only as a standalone voice companion (wake word → STT →
  model → TTS, one conversation); the owner's own two hard parts — keeping many topics in one
  conversation, and deciding when to reach out — and the status-of-running-work case (needs the
  engine's events and state) are not simpler. Drafted scope for Ana first: the standalone voice
  loop on minerva and one conversation with threads; proactive contact and engine integration
  later. Gated by hardware only for the room mic.

- **Correction: Ana runs on the harnesses too.** Owner: "no ana also consists of the same
  subscription harness runtime". So Ana's brain is a harness session (Claude Code) driven by the
  engine, not single API calls or a local model. Consequences given: Ana is not independent of the
  engine — Ana-first builds the engine server and the Claude Code drive adapter first, which track
  A/B needed anyway; the first risk to measure is voice latency through a harness turn (time to
  first token headless, streamed sentence by sentence to TTS, with a fast model and low effort for
  conversational turns); a single long harness session gives Ana the harness's own compaction,
  i.e. option A by default, so threads (option B) need the engine to manage Ana's sessions.

- Owner: "there are some blocking parts of ana too; such as the training of the cohere new model on
  the bengali and hindi language" ([[features/stt-engine/plan]] P03-I04, planned). Assessment
  given: the adaptation blocks Ana in code-mixed Hindi/Bengali, not Ana itself; what blocks any
  voice loop sooner is streaming partials and end of utterance (P02-I01, P02-I02, both planned).
  Suggested: Ana v1 in English on the existing service with P02 done, and the adaptation as its own
  long-running track fed by Ana — every utterance kept with its audio, transcript and the owner's
  corrections becomes adaptation data.

### Cohere Transcribe: language tag and Roman-only output (2026-12-19)

- Model card findings (huggingface.co/CohereLabs/cohere-transcribe-03-2026, read 2026-12-19): 14
  languages, no Indic; the language is passed as `language="en"` to the processor; "trained to
  expect a language tag and monolingual audio"; "does not feature explicit, automatic language
  detection and exhibits inconsistent performance on code-switched audio"; prompt only controls
  punctuation (`punctuation=False`), no hotwords; Apache 2.0, gated download. The card points to
  successors cohere-transcribe-2.0 (2B) and 2.0-nano (0.5B) with automatic language detection —
  not read.
- Owner: train on the Mac mini with own recordings; "is it possible … to scrape all other languages
  out and solely train it on hindi/bengali … the main point is to train it to output roman
  characters only … roman characters help llm reasoning the best … the easiest for me to also talk
  in and read".
- Answer given: Roman-only output can be enforced at decode time by masking non-Latin tokens, no
  training needed for that part; trimming other scripts from the vocabulary is possible but saves
  little. Train under the existing `en` tag with Roman targets, since the output script is Latin.
  Do not train on Hindi/Bengali alone: the owner's speech mixes English technical words, so the
  data must be mixed or English degrades. Biggest risk: Roman Hindi/Bengali has no standard
  spelling (toh/to, bhalo/valo); targets need one convention or output, and the LLM's reading of
  it, stays inconsistent. Reasoning claim: plausible and partly supported (romanization helped
  some LLMs on Indic tasks, and keeps English words intact in mixed speech), not settled; the
  owner's own reading and typing is reason enough.

## Existing direction on disk

- North star: [[roadmap/items/R100-transparent-comprehension-first-agent]] (transparency,
  context control, discussions, comprehension-first review, intervention ladder, phaseless).
- Ana: [[roadmap/items/R016-ana-assistant]], [[roadmap/items/R113-ana-proactive-notifications]].
- Orchestration today: [[features/agent-harness/plan]] (the tmux orchestra).

## Open

- Whether Ana and the orchestrator are the same agent.
- Whether kuib runs its own coding loop, conducts existing coding agents, or both.
- What triggers proactive contact, and how the owner sees and shapes it.
