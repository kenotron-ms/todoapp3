# Product brief: local-only Todoist alternative with on-device AI organization

This repo starts from a disposable HTML/JS prototype (`prototype.html` in this
repo root) that has already been validated conversationally against real user
stories. Your job is to turn this into a real, well-built web app — not to
redesign the product from scratch. Treat the prototype as the source of
truth for UX/behavior; treat this brief as the source of truth for intent,
scope, and the reasoning behind decisions.

## The itch (why this exists)

The user wants their own personal task list that (a) never leaves their
device — no account, no server, no cloud sync — and (b) can grow in
directions a commercial product like Todoist has no incentive to build,
starting with on-device AI. This is not "Todoist but free"; it's "Todoist,
but the data and the intelligence both live entirely on the user's machine."

## Core user stories (the v0 loop — do not add scope beyond this list)

1. As a forgetful person, I want a list of todos so I can remember what to do.
2. As a diligent person, I want to see what I've done so I can feel accomplished.
3. As a lazy person, I want the list to organize itself so I don't spend time
   managing it instead of doing the tasks. ("Organize itself" was explicitly
   pushed on and clarified below — this is not "hide completed items," see
   the "Differentiator" section.)
4. As a busy person, I want to add a task in one quick action so capturing a
   thought doesn't interrupt what I'm doing.
5. As a privacy-conscious person, I want my data (and any AI processing of
   it) to never leave my device.

**Explicitly out of scope for v0 — do not build these, do not stub them,
do not "quietly" half-build them:**
- Projects/areas as a separate concept from labels
- Due dates, recurring tasks
- "Today" vs "Upcoming" vs "Everything" views
- Priorities, subtasks, full-text search
- Drag-and-drop reordering, undo
- Multi-device sync, accounts, auth
- Any plugin/extension system (see "Future direction" — architecture should
  not preclude this, but do not build it now)

## The differentiator (this is the point of the product, not a nice-to-have)

The naive reading of story 3 is "auto-hide completed tasks" — that's what
every todo app already does and is NOT what this product is about. The real
requirement, arrived at after explicit push-back during scoping:

**A small language model runs entirely in the user's browser (on-device,
no server call, no API key, nothing sent anywhere) and automatically
categorizes tasks into emergent labels — labels are not a fixed taxonomy,
the model invents whatever groupings fit the user's actual task list.**

Requirements for this specifically:
- Use **WebLLM** (`@mlc-ai/web-llm`, MLC's in-browser LLM runtime over
  WebGPU) to run inference fully client-side. Do not call any external LLM
  API — that would violate the entire "local-only" premise of the product.
- Pick the **smallest practical model** so first-run download is fast —
  target well under 30 seconds on a typical broadband connection. From
  WebLLM's prebuilt model list, small instruct models like
  `SmolLM2-360M-Instruct-q4f16_1-MLC` (needs `shader-f16` WebGPU feature) are
  the right size class; fall back to `SmolLM2-360M-Instruct-q4f32_1-MLC` (no
  special feature required) if the smaller quantization isn't supported on
  the user's device. Feel free to benchmark/adjust the exact model choice,
  but stay in this small-model class — do not default to a multi-GB model
  "for better quality." Quality of categorization is secondary to the
  behavior working at all, fast, on ordinary hardware.
- The browser's Cache API (or IndexedDB) should cache the downloaded model
  weights so this download only happens once, not on every page load.
- **Gracefully degrade** on devices without WebGPU (e.g., no `navigator.gpu`,
  or model load fails): fall back to a simple deterministic keyword-based
  categorizer rather than breaking the app or blocking task creation. Make
  this fallback visible to the user (e.g. "no local model available on this
  device — using basic keyword grouping"), don't silently pretend it's the
  real thing.
- Categorization happens **asynchronously in the background** — task capture
  itself must stay instant (story 4). A newly added task appears immediately
  in a "Sorting…" state, then gets labeled a moment later once the model
  responds. This latency is honest UX, not a bug to hide — a real inference
  call takes a beat, and pretending otherwise would misrepresent what's
  happening to a dogfooding user.
- There should also be a **background sweep** (not just per-task, on-add
  categorization) that periodically revisits anything the model wasn't
  confident about (dumped in a catch-all "Misc" label) and retries — same
  idea as "the list keeps organizing itself over time," not just at capture
  time. A manual "re-scan now" affordance is also useful for testing/trust,
  but the periodic background pass is the actual point.
- When prompting the model to categorize a task, pass it the **list of
  labels already in use** and instruct it to prefer reusing an existing
  label if one reasonably fits, and only invent a new one if nothing fits.
  Without this, near-duplicate labels ("Errands" vs "Errand" vs "To buy")
  will proliferate and undermine the whole point of automatic organization.
- Users need a way to **manually correct a wrong label** — trusting an AI
  categorizer requires an escape hatch when it gets something wrong. This
  wasn't nailed down in the exploratory conversation that produced this
  brief, so use your judgement on the simplest reasonable UI for it (e.g.
  click a label badge to reassign), but don't ship AI categorization
  without any way to override it.

## UI/IA (already prototyped — follow this, refine visually as needed)

Gmail-style layout:
- Left sidebar: app brand, "Tasks" (all) and "Completed" nav items, then a
  dynamically-generated **Labels** section below — one entry per label
  currently in use, each with a colored dot and a task count, clickable to
  filter the main list to just that label. A label still being determined
  shows as a distinct "Sorting…" entry.
- Main panel: quick-add input at top (instant capture, no required fields
  beyond the title), then a flat list of open tasks. Each task row shows a
  colored badge with its label (hidden when the sidebar filter already
  narrows to that one label, since it'd be redundant). Completing a task
  removes it from the active list immediately (with a brief animation, not
  an abrupt jump) — completed tasks are visible in the separate "Completed"
  view for the "feel accomplished" story, not deleted.
- A small "organizer row" above the list shows background-organization
  status: "Organized Xs ago" normally, a pulsing indicator + "Downloading
  local model… NN%" during first-run model download, "Re-organizing in the
  background…" during a sweep, and a clear fallback message if no local
  model is available on this device.

See `prototype.html` in this repo for a working reference implementation of
all of the above (vanilla HTML/CSS/JS, localStorage-backed, with a fake
keyword-based categorizer that the WebLLM integration should replace).
Preserve its interaction design; you do not need to preserve its literal
code structure if a cleaner implementation makes sense (e.g. introducing a
build step / framework), but do not add a backend or any server-side
component — this must remain a fully static, local-only, client-side app.

## Non-negotiables (violating any of these misses the point of the product)

1. No backend, no accounts, no server-side storage. Everything persists in
   the browser (localStorage is fine; IndexedDB is fine if you have a good
   reason, e.g. for model weight caching).
2. No task data and no task content is ever sent to any network endpoint,
   including for categorization. The only network activity should be
   downloading the static app itself and, once, the model weights.
3. Task capture must never be blocked or slowed down by categorization —
   categorization is always asynchronous and best-effort.
4. Don't quietly build deferred-scope items (see list above). If you think
   one is actually required to make v0 coherent, flag it explicitly rather
   than just building it.

## Future direction (do not build now, but don't architect against it)

The user's longer-term intent is to extend this app in directions Todoist
itself wouldn't — starting with on-device AI, and potentially more
automation/extensibility later (the user was intentionally vague about
specifics beyond the AI-categorization piece; nothing further is committed
scope). Prefer a reasonably clean separation between storage, the
categorization engine, and the UI so that a future extension point doesn't
require a rewrite — but do not build a plugin system, config surface, or
any other speculative extensibility now. YAGNI applies to architecture too.

## What to actually deliver

- A working static web app implementing exactly the v0 loop plus the WebLLM
  auto-categorization differentiator described above.
- Keep it deployable as static files (e.g. so it could be hosted on GitHub
  Pages) — no server runtime required.
- Reasonable README covering what it is, the local-only/on-device-AI
  premise, and how to run it locally.
