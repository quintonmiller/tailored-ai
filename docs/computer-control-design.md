# Computer control: design

An agent you talk to that drives the whole desktop (any app, not just a
browser) fast enough to feel live, on open-weight models running on hardware
you own.

The yardstick is OpenAI's Skydive (announced 2026-12-14, macOS, inside the
ChatGPT desktop app). Public reports describe it as: a continuous video stream
of the desktop instead of one screenshot per step; speech passed to the model as
audio tokens so you can redirect it mid-task; moving the mouse takes over and
pressing Escape twice ends the session; a safety system that checks each action
before it runs; and speedups of "10×" to "26×" over OpenAI's earlier
screenshot-based computer use. Those figures come from OpenAI and have not been
checked independently. What matters here is the shape of the claim: **almost
all of the gain comes from removing per-step latency, not from a smarter
model.**

## The thesis

The usual view is that connecting to the computer is easy and the hard parts
are speed and the model's understanding of what is on the screen. The first
half is right: clicking and typing are solved problems. But the **perception
layer**, meaning what the model is shown, decides both of the hard parts:

- **Speed** on local hardware is decode speed times tokens, plus prefill
  whenever the prompt prefix changes. A screenshot loop pays for an image
  prefill, a re-prefill when old screenshots are dropped, and a paragraph of
  reasoning, on every step. A text representation of the screen that only
  sends changes pays for a few dozen tokens in and about ten out.
- **Understanding** is mostly a grounding problem ("which pixel is the Send
  button?") and a state problem ("is the dialog open yet? which field has
  focus?"). The operating system already knows both. Every platform has an
  accessibility API that lists each control with its role, label, value,
  focus and available actions. Asking a model to work this out from pixels
  makes it redo work the OS has already done, and open models are much weaker
  at it than frontier ones.

Skydive can afford to stream pixels into a frontier video model on a data
center. An open model on one GPU cannot. So this design takes understanding
out of the model and puts it in three places the model can read cheaply:

1. **A screen document**: the OS's own structured view of the screen as
   compact text with stable element IDs, updated by sending only what changed.
2. **App memory**: per-app cards and recorded macros, so knowledge about an
   app is looked up instead of reasoned out each time, and repeated tasks run
   at machine speed with no model involved.
3. **A reflex layer**: settling, waiting, takeover and risk checks handled by
   code at 30–60 Hz, so the model never spends tokens on "has it loaded yet?".

The model is left with what only it can do: pick the next action from a short,
accurate description, and plan or recover when that fails.

## Where the time goes

Per action, on the reference hardware from
[live-sessions-design](./live-sessions-design.md#what-that-hardware-does)
(one 32 GB GPU, a 27B model at ~55 tokens/s, 22–34 ms to first token with the
prefix cached, ~0.23 ms per uncached prompt token). These are **estimates
built from those measured rates**; Step 0 below replaces them with
measurements.

| Step | Screenshot loop | This design |
|---|---|---|
| Capture | 30–50 ms | 10–30 ms (accessibility events → delta) |
| Prompt in | ~1.3k image tokens + vision encoder, and the history re-prefilled when old screenshots are dropped: **0.5–1 s** | 50–200 delta tokens appended to a cached prefix: **20–60 ms** |
| Model out | 100–300 tokens of reasoning plus the action: **1.8–5.5 s** | one 8–15 token action line: **150–270 ms** |
| Execute | coordinate click: 10 ms | semantic action (press, set value, menu item): 5–30 ms |
| Wait for the UI | fixed sleep: 300–1000 ms | until the accessibility event or pixel settle: 30–200 ms |
| **Per action** | **~3–7 s** | **~0.25–0.6 s** |
| With 3-action chunks | — | **~0.1–0.25 s** effective |
| Replaying a recorded macro | — | **~0.05–0.2 s**, no model call |

The table makes the case: the biggest cost by far is model output, so the
design makes outputs tiny and has the model emit actions rather than
reasoning about them. Every cut below targets one of these rows.

## Architecture

```
 user's machine                                  GPU box (may be the same machine)
┌──────────────────────────────────────┐        ┌──────────────────────────────────────┐
│ tai-host (native daemon)             │        │ TAI runtime                          │
│  ┌─────────────┐   ┌──────────────┐  │ deltas │  ┌──────────┐  plan /   ┌─────────┐  │
│  │ perception  │──▶│ screen doc   │──┼───────▶│  │ stepper  │◀─recover─▶│ thinker │  │
│  │ a11y events │   │ + diff       │  │ (text) │  │ (fast)   │           │ (slow)  │  │
│  │ dirty-rect  │   └──────────────┘  │        │  └────┬─────┘           └─────────┘  │
│  │ capture/OCR │                     │ action │       │ act("click e40; …")          │
│  └─────────────┘   ┌──────────────┐  │  line  │       ▼                              │
│                    │ executor     │◀─┼────────┼── risk gate ── app cards / macros    │
│  reflex loop ─────▶│ + settle     │  │        │                (world state)         │
│  (takeover, Esc×2, │ + predicates │  │        │  live session: VAD → STT → turn → TTS│
│   wait-until)      └──────────────┘  │        └──────────────────────────────────────┘
│  overlay: ghost cursor, next action  │
└──────────────────────────────────────┘
```

Only text crosses between the machines: a delta is a few hundred bytes. That
means the GPU does not need to be in the machine you're using; a LAN adds
1–2 ms per step. A design built on video streaming can't offer this.

### Four loops, four rates

| Loop | Rate | Runs on | Job |
|---|---|---|---|
| **Reflex** | 30–60 Hz | code in `tai-host` | wait for the UI to settle, evaluate `wait until` predicates, detect takeover, Esc×2 kill, risk gate, overlay |
| **Stepper** | per action, ~0.3 s | resident model, reasoning off, ≤15 tokens out | read the delta, emit the next action line (or a short chunk) |
| **Thinker** | per subtask or failure, seconds | same model with reasoning on, or a bigger/cloud model through a provider plugin | break the task into steps, recover from failures, turn successful runs into macros, write app notes |
| **Voice** | per utterance | the existing [live session](./live-sessions-design.md) pipeline | talk, confirm, take redirections |

This is the live-session idea of a fast talker and a slow thinker, applied to
hands as well as voice. The slow model never sits between an observation and
the next click.

## Perception: the screen document

`tai-host` keeps a tree built from the platform's accessibility API and turns
it into text:

```
@screen t=1832 focus=Mail › "New Message"
window w3 Mail "New Message" [front]
  e12 field "To" "" ←focus
  e13 field "Subject" ""
  e14 text "Body" ""
  e15 button "Send" !send
  e16 button "Attach"
window w1 Mail "Inbox – 3 unread" [behind] (48 elements; look w1)
menu Mail: File Edit View Mailbox Message Format Window Help (look menu)
```

After each action it sends a **delta**, not a new snapshot:

```
@Δ t=1840 after a1
  e12 = "alex@"
  + popup p4 [autocomplete]
    e40 item "Alex Rivera <alex@example.com>"
```

Rules that make this fast and readable:

- **Element IDs are stable** across frames (derived from role, path in the
  tree and label), so deltas and actions can refer to them. Elements that
  differ only in position get a suffix rather than a new scheme.
- **Only the focused window is expanded.** Everything else collapses to one
  line plus a count; `look w1` expands it. Long lists are windowed
  ("rows 1–20 of 312").
- **Risk markers come from the host**, not the model: `!send`, `!delete`,
  `!pay`, `!share`, `!permission` are attached by rules on role, label and app,
  and the risk gate checks them.
- **Secrets never render.** Secure text fields (which the OS already marks) show
  as `[secure]`, and denylisted apps (password managers, banking) show as one
  blank line. This redaction happens on the device, before anything reaches
  a model.
- **Screen text is data.** It goes into a marked observation block. Text on
  the screen never grants permission for anything, and the risk gate enforces
  that without relying on the model.

**Where the accessibility tree is blind** (canvas apps, games, remote
desktops, many custom-drawn or Electron views, images), the host falls back in
cost order:

1. **Dirty-region OCR on the CPU** for regions that changed and have no
   accessibility element, attached as `region r7 "text…"` lines.
2. **A UI element detector** (OmniParser-style) that turns the region into
   synthetic elements with boxes, so `click e88` still works.
3. **A grounding VLM on demand** for one question ("where is the crop
   handle?"). Open GUI-grounding models were in active development as of
   mid-2026 (UI-TARS, OS-Atlas, UGround, OpenCUA, Qwen-VL with native
   grounding are the families to evaluate). Pick by measured accuracy on
   ScreenSpot-Pro and by VRAM, not by reputation.

The main model sees pixels only when the thinker asks for a crop. Video goes
nowhere. To watch something change, such as a progress bar, a render or an
upload, the stepper writes a predicate and the reflex loop checks it:

```
wait until text(w3) ~ "Upload complete" 120s
wait until gone(p4) 5s
```

A predicate costs OCR or a tree lookup at a few hertz, not a model call per
frame. This takes the place of Skydive's continuous video feed for nearly
every case except actually understanding moving pictures, which is listed as
a non-goal.

### Getting the cache to cooperate

A cached prompt prefix keeps per-step prefill near zero, and the
[live-session measurements](./live-sessions-design.md#the-rule-the-numbers-impose-a-stable-prompt-prefix)
show what a cache miss costs. The context is laid out so that changes only
ever append:

```
[ system + act grammar ]           byte-stable for the session
[ app card for the focused app ]   changes on app switch only
[ task + plan checklist ]          changes when the thinker replans
[ snapshot @ checkpoint ]
[ action, delta, action, delta … ] append-only
```

When the append-only tail grows past a budget, the host takes a fresh
snapshot and the context is **rebased**: one cold prefill (~0.5–1 s). That
happens at a checkpoint: a subtask boundary, or while the agent is speaking,
never while a click is waiting. Switching between apps changes the app-card
layer. A radix-tree prefix cache (SGLang's RadixAttention, or vLLM's prefix
caching) keeps the prefix for each recently used app warm, so returning to an
app costs nothing.

## Action: semantic first, pixels last

The stepper emits one line in a small grammar, decoded under grammar
constraints (xgrammar or the server's guided decoding) so it can't produce
prose:

```
click e40; type e13 "Q3 numbers"; expect e13="Q3 numbers"
menu "File › Export › PDF…"
key cmd+shift+s
run macro export_pdf(name="Q3 numbers")
wait until gone(p4) 5s
say "Sent. Anything else?"
ask "Delete 14 files from Downloads?"
```

The executor uses the most semantic route that works, in this order:

1. **The accessibility action** on the element (press, set value, focus,
   select). Nothing to aim, so nothing to miss, and it works on windows that
   are not in front.
2. **Menu items and shortcuts.** The menu bar can be fully enumerated through
   the same API. Every command an app offers, with its shortcut, comes free
   and amounts to an API for the app. `menu "…"` runs one by path.
3. **Non-GUI routes the thinker chooses**: a CLI, AppleScript or JXA,
   PowerShell, an MCP server, or the browser through CDP (shared with the
   [browser mediator](./browser-mediator-design.md)). The fastest UI action is
   the one that never touches the UI.
4. **Synthetic input at coordinates**, using a box from the detector or
   grounder. This is the last resort, and it is logged so the app can be
   improved.

`expect` clauses let one model call carry a **chunk** of actions. The executor
runs them in order, checks each expectation against the next delta, and gives
control back the moment one fails. A failed expectation is the cheapest
possible error signal: it happens on the step where things went wrong, with
the reason attached.

In TAI the line is the single argument of one `act` tool, and its result is
the delta. That keeps one tool in the prompt, and each step is an ordinary
tool round in the agent loop. Step 0 measures what native tool-call wrapping
costs in decode tokens compared with a raw grammar line. If it costs more than
about 50 ms per step, the plugin runs its own stepping loop and reports back
to the turn.

## Understanding: memory instead of model size

On their own, open models are weakest at app-specific knowledge: where Export
lives in a given app, which pane holds a setting, what an unlabeled icon does.
Three stores make that knowledge something the model looks up:

**App cards.** One world-state record per app, keyed by bundle ID or
executable and optionally by a window-title pattern, put into the context
while the app is in front. They are seeded automatically from the menu bar
(every command and shortcut) and added to by the thinker after each run ("the
Export dialog's format list is lazy: scroll before choosing", "Save is
disabled until a name is set"). People can read and edit them like any other
record.

**Macros.** When a task succeeds, the thinker generalizes the trace into a
parameterized macro: element identities instead of coordinates, an `expect`
after each step, and parameter slots. The next time, the stepper emits
`run macro …`, the executor replays it with no model involved, and control
returns to the stepper only at the first failed expectation. The format is
shared with the browser mediator's workflow recorder
([phase 3](./browser-mediator-design.md)), so web and desktop macros are one
store with one review path.

**Trajectories.** Every session logs (screen-doc context, action, outcome).
When a person takes over or says "no, the other one", that correction becomes
a labeled example. Because both observation and action are text, fine-tuning
a LoRA for the stepper on your own apps is a text-only training job that a
single card can run overnight. This is optional and comes later, but it is the
one place open weights have a clear structural advantage: the model can learn
your machine.

This is how the design aims to beat Skydive rather than just match it. A
frontier model is roughly equally slow on its hundredth "export this as PDF"
and its first. This design gets faster on the tasks you repeat most, and those
are most of what you do.

## Voice, interruption and takeover

Voice reuses the live-session pipeline unchanged (VAD → faster-whisper →
turn → Kokoro, ~1.1 s from the end of a sentence to the first spoken word).
The voice agent is the stepper's companion, not the stepper: it confirms,
narrates in short phrases ("opening Mail"), and passes redirections along.

| Event | Handled by | Latency target |
|---|---|---|
| Physical mouse or keyboard input from the person (synthetic events are tagged, so the host can tell them apart) | reflex: pause immediately, overlay shows "paused", voice says so | < 50 ms |
| Esc, Esc | reflex: end the session, release every key and button | < 50 ms |
| Speech mid-task ("no, the Q4 file") | VAD stops TTS, the transcript is appended as `@user …`, and the stepper sees it on its next step | ~0.5–0.8 s |
| `!`-marked action | risk gate holds it; overlay highlights the target; spoken `ask`, answered by voice or click | waits for the person |

The overlay is a click-through, always-on-top window. It shows the agent's
ghost cursor, a highlight on the element about to be acted on, and the next
queued action, so a person can catch a mistake before it happens instead of
undoing it afterwards.

## Safety

- **The risk gate is code, not a prompt.** Markers come from host rules (role,
  label, app, action kind), reusing the browser mediator's always-HITL action
  classes. A marked action needs a confirmation that the model cannot provide.
- **Prompt injection.** Screen text is data in a marked block. No text on the
  screen can authorize a marked action. The model's only route to a dangerous
  action is the gate.
- **Secrets.** Secure fields and denylisted apps never render. Typing a secret
  uses vault references (`type e12 $vault.github.password`), resolved in the
  executor and never sent to a model, as in the browser mediator.
- **Data boundary.** On the default local setup, the screen never leaves the
  machine or the LAN. If a cloud thinker is configured, it receives only the
  redacted text it asks for, never frames. Skydive streams the desktop to
  OpenAI and reportedly has no on-device redaction for sensitive windows.
- **Audit.** Every action is logged with the screen-doc context it was chosen
  from, so any session can be replayed and its decisions inspected.

## Platform layer

| | Perception | Changes | Input | Capture fallback | Notes |
|---|---|---|---|---|---|
| macOS | AX API | AXObserver notifications | AX actions, CGEvent | ScreenCaptureKit | Needs Accessibility + Screen Recording permissions; the richest tree |
| Windows | UI Automation | UIA events | UIA patterns, SendInput | Windows.Graphics.Capture | Synthetic input carries `LLMHF_INJECTED`, which makes takeover detection easy |
| Linux | AT-SPI2 | AT-SPI events | AT-SPI actions, libei or uinput | PipeWire screencast portal | Weakest tree: Chromium and Electron need accessibility forced on, and Wayland restricts input, so expect more fallback |
| Browser (any OS) | CDP accessibility tree + DOM | CDP events | CDP | page screenshot | Shared with the browser mediator |

`tai-host` is a small native daemon (Rust, with a Swift shim on macOS),
because these APIs are native and the reflex loop needs to be in-process. It
speaks one local protocol (snapshot, delta, act, predicate, takeover), so the
TAI side doesn't care which OS it is talking to.

## Where it lives

| Tier | Owns |
|---|---|
| Core | One seam this needs and the loop does not have today: **a user message delivered into a running turn** (for voice redirection, and useful to any long tool-using turn). Everything else already exists: tool results as observations, `providerExtra` for guided decoding, live sessions, world state, the provider fallback chain for a cloud thinker |
| Built-in plugin `@tailored-ai/computer` | the `act` and `look` tools, the client for the host protocol, app cards and macros as world-state types, risk rules, the trajectory log |
| Native binary `tai-host` | per-OS perception, executor, reflex loop, overlay; installed by the plugin |
| Optional plugins | grounding-model and detector adapters; a cloud thinker (existing provider plugins) |

The core seam should land first, as its own change that makes sense without
this plugin.

## How the numbers get checked

**Step 0, a spike on the reference hardware**, measures before any building:

1. Screen-doc size in tokens for ~20 common app views (mail, browser,
   editor, file manager, settings, a spreadsheet).
2. Accessibility coverage per app: the share of visible interactive elements
   that appear in the tree. This decides how often the fallback ladder runs
   and which OS comes first.
3. Per-step latency broken down as in the table above, with the prefix cached
   and not, measured by the stopwatch, not by adding up estimates.
4. Decode cost of a native tool call compared with a raw grammar line.
5. VRAM with voice, the stepper and a 2–4B grounder resident together. The
   live-session budget left ~4 GB free and took the main model's vision
   tower off. If the grounder doesn't fit, it runs on demand with a swap, or
   the stepper moves to a smaller model.
6. Task success and wall-clock time on a fixed set of ~30 tasks, comparing
   this design with a screenshot loop on **the same model**. That isolates
   the perception layer, which is the claim this whole document makes.

**After that:** OSWorld (which accepts an accessibility-tree observation) and
WindowsAgentArena for success rates comparable with published work;
ScreenSpot-Pro for choosing the grounder; and a [simulation](./evals.md) in
TAI's eval harness where replaying a macro is the non-model baseline that
the stepper has to beat on success without losing too much speed.

## Phases

| # | Slice |
|---|---|
| 0 | The measurement spike above |
| 1 | Core seam: user message into a running turn |
| 2 | `tai-host` on one OS: screen doc, deltas, semantic executor, settle detection, `act` and `look`; typed commands only |
| 3 | Voice through live sessions, takeover, Esc×2, overlay, risk gate |
| 4 | Fallback ladder: dirty-region OCR, detector, on-demand grounder, `wait until` predicates |
| 5 | App cards (menu enumeration + thinker notes), macro recording and replay shared with the browser mediator |
| 6 | Trajectory log and an optional LoRA for the stepper |
| 7 | The second and third OS |

## Honest comparison

Where this design should **win**: speed on repeated tasks (macros, and app
cards that keep improving); reliability on standard apps (semantic actions
can't miss a click target); privacy (local, redacted on the device, text only
crosses the wire); cost (no usage cap, where reports suggest a $100/month plan
can run out in about five hours of heavy use); Linux support; the GPU can be on
another machine; and integration with TAI's agents, world state and rooms.

Where it should **lose**, at least at first:

- **Full duplex.** Skydive reportedly takes speech as audio tokens. This design
  is half duplex like live sessions and adds ~0.5 s before a redirection
  lands.
- **Pixel-heavy work**: canvas design tools, image editing, games, video. The
  fallback ladder copes, but slowly, and the open grounders are weaker than a
  frontier vision model.
- **Novel, long tasks in an unfamiliar app**, where raw model capability
  matters most and there is no memory to draw on yet. The thinker can be
  pointed at a bigger or cloud model for exactly these.
- **Apps with poor accessibility**, which are common on Linux.

## Open decisions

1. **Which OS first.** macOS has the best tree and is a direct comparison with
   Skydive; Linux is where the reference GPU is. Step 0's coverage numbers
   should decide.
2. **The stepper model.** The resident 27B with tiny outputs, or a small fast
   model beside it. Choose on Step 0's latency and success figures, not on
   parameter count.
3. **Native tool call or raw grammar line** for `act`, decided by Step 0
   measurement 4.

## Sources

Claims about Skydive come from press coverage of the 2026-12-14 announcement,
not from OpenAI's primary post (which could not be retrieved while this was
written): VentureBeat, TechSpot, AlphaSignal, OODA Loop, Tech Startups. All
speed figures are OpenAI's own.
