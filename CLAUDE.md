# CLAUDE.md — USK Sketchwalk Caption Assistant

Behavioral guidelines first, project context second. The guidelines bias
toward caution over speed — use judgment on trivial edits.

## 1. Think before coding

Don't assume. Don't hide confusion. Surface tradeoffs.

- State assumptions explicitly before implementing. If uncertain, ask.
- If more than one interpretation is possible, present them — don't silently pick one.
- If a simpler approach exists, say so, even if it means pushing back on the request.
- If something is unclear, stop and name what's confusing rather than guessing.

## 2. Simplicity first

Minimum code that solves the problem. Nothing speculative.

- No features beyond what was asked.
- No abstractions for code that's only used once.
- No "configurability" or "flexibility" that wasn't requested.
- No error handling for scenarios that can't actually happen here.
- If it could be a third of the length, rewrite it shorter.

This project in particular is a 4-node linear graph — it should stay
readable as a 4-node linear graph. Resist turning it into a generic
"framework" before there's a second use case that needs one.

## 3. Surgical changes

Touch only what the task requires.

- Don't "improve" adjacent code, comments, or formatting while making an unrelated change.
- Don't refactor working code that isn't part of the request.
- Match existing style even if you'd write it differently.
- Notice unrelated dead code → mention it, don't delete it, unless asked.
- Remove only the imports/variables your own change made unused.

Every changed line should trace directly to the current request.

## 4. Goal-driven execution

Define success criteria, then loop until verified — don't stop at "looks right."

- "Add validation" → write a test with invalid input, make it pass.
- "Fix the bug" → write a test that reproduces it first, then fix it.
- "Refactor X" → confirm behavior is identical before and after.

For multi-step work, state a short plan with a verify step per item before starting.

---

## Project context

**What this is:** a LangGraph pipeline that turns a sketchwalk location
into a ready-to-post caption matching Urban Sketchers Singapore's house
style: `research_location -> get_maps_link -> compose_post`.

**Current phase:** exploring node-by-node in a Jupyter notebook.
**Target phase:** package as a small FastAPI service (one `POST /captions`
endpoint calling the compiled graph). Not built yet — don't scaffold it
early; simplicity-first applies here too.

**Stack:** LangGraph (`StateGraph`), `langchain-groq` (`openai/gpt-oss-120b`
— separate low-temperature instance for research, higher-temperature
instance for the final write-up), `ddgs` for free web search, plain
Google Maps search URLs (no Places API yet — that's a deliberate scope
cut, not an oversight).

**State (`CaptionState`):** `location`, `date`, `time`, `post_number`,
`access_note`, `tone` are inputs. `research_location` produces `research`
and `nearest_mrt`; `get_maps_link` produces `maps_link`; `compose_post`
produces `final_caption`. If you add a field, add it here first.

`tone` is free text (e.g. "architecture focus", "heritage and history
focus", "visual/streetscape focus", or `""` for balanced) that steers
emphasis in `research_location` and `compose_post`.

**Style invariants — do not let prompt edits drift from these:**
- Opens with `Hi Sketchers!`
- Fixed line right before `Nearest MRT:`: "There won't be any briefing at
  <start time>, so feel free to explore and find your desired spot to
  sketch." — start time parsed from `time`. Always included; not a
  fabrication, this is deliberate standing house style.
- `----------------` divider before the logistics block
- Closes with `Date:` / `Time:` / `Google Maps link:` in that order
- Research paragraph: 3–5 sentences, factual, no emojis, no marketing tone
- Never invent nearby landmarks in the research paragraph that didn't come
  from real search results (`nearest_mrt` is exempt — it's a discrete
  factual lookup and may fall back to the model's own knowledge of
  Singapore's MRT network when search results don't confirm it)
- If `access_note` is empty, omit that line cleanly — no filler sentence
- `tone` may shift emphasis/angle but must never override the factual,
  no-emoji, no-marketing-tone rules above

**Explicitly out of scope right now:** real Maps short-links, auto-incrementing
post numbers, posting directly to Instagram. Don't build these unprompted —
ask first if they seem worth pulling in.

*(Behavioral section adapted from [andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills), Forrest Chang's CLAUDE.md distilling Andrej Karpathy's January 2026 observations on LLM coding pitfalls.)*