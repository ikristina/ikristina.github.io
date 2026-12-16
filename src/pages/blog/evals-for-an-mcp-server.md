---
layout: ../../layouts/BlogPost.astro
title: "Evals for an MCP Server: Did the Model Call the Right Tools?"
date: "2026-12-14 18:01 EST"
description: "Unit tests check my Anki MCP server. Nothing checked whether the model used it correctly. So I wrote evals: real Claude Code sessions against a fake Anki, scored by the tool calls they make."
tags: ['evals', 'mcp', 'ai', 'agents', 'anki', 'python']
showToc: true
---

At the end of my [post about building an MCP server for Anki](/blog/anki-mcp-server), one of the next steps was evals. Mostly I wanted to know if Haiku is good enough for vocab cards, since that's what my `language-cards` skill runs on.

The server had unit tests against a fake Anki and a smoke test against my real collection. Both check the server. Neither checks the other half: given "add these 5 Spanish words", does the *model* make the right calls? One `add_notes` call, not five. A dry run first. The right gender for *mapa* (it's *el mapa*, which is a classic trap).

So this post is about what an eval is, how I built a small suite for the server, and what it found. Some of it was about the models. Most of it was about my own tool descriptions.

## What an eval is

A unit test calls a function and checks the result. It's deterministic, so one run is enough.

An **eval** gives a prompt to a model and checks what it does. The same prompt can go differently every time, so one run tells you very little. You run each case several times and the score is a pass rate: 4/5, not "passed".

For an MCP server, "what it does" is mostly tool calls. Which tools, in what order, with which arguments. That's convenient, because tool calls are structured data. A check can look at the arguments of `add_notes` instead of trying to judge the text of the reply.

An eval case is a prompt plus named checks. Here's a real one from the suite, trimmed a bit:

```python
{"id": "es-batch", "skill": "language-cards",
 "prompt": "/language-cards Spanish: ventana (window), madrugada (early morning), mapa (map), "
           "bailar (to dance), sin embargo (however)." + GO_AHEAD,  # " Add them, no need to confirm with me."
 "checks": [
     ("dry run before real add", dry_run_first),
     ("exactly 1 real add_notes", one_real_add),
     *spanish_notes_ok(5),   # deck, note type, audio field and voice, profile tag
     ("articles on nouns", lambda r: [by_word(added(r), w)["fields"]["Word"].strip().lower()
                                      for w in ("ventana", "madrugada", "mapa")]
                                     == ["la ventana", "la madrugada", "el mapa"]),
     ("gender codes", ...),
     ("WordType codes", ...),
 ]},
```

Each check is a small function that takes a parsed run and returns true or false. A run passes only if every check passes. A check that crashes counts as failed, not as a crashed suite.

## How a run works

Claude Code can run without the interactive UI: `claude -p "prompt" --output-format stream-json --verbose` prints every event of the session as one JSON line, including every tool call and its result. That stream is what gets scored.

```mermaid
flowchart LR
    C["Eval case<br/>prompt + checks"] --> P["claude -p<br/>stream-json"]
    P <--> F["anki-mcp server<br/>invoke patched to FakeAnki"]
    P --> S["Stream of events<br/>tool calls, results, reply"]
    S --> K["Checks"] --> R["Pass / fail per run"]
    S --> J[("results/*.jsonl")]
```

The server in an eval is the real server. Only `invoke`, the function that talks to AnkiConnect, is replaced with `FakeAnki`, the same in-memory fake the unit tests use. Before the server is even imported, `ANKI_CONNECT_URL` is set to a dead port. So if something slips past the patch, it fails instead of reaching my real collection.

Every run is saved with its full stream. That turned out to be useful. A check once crashed on runs where the model never created anything. I fixed the check and re-scored the stored streams with `--rescore`, with no new runs.

Each run is a real Claude Code session, so it counts against my plan usage. The first full run (175 sessions) came to $12.75 in the costs Claude Code reports.

## Isolating the run, and checking it

An eval session must not see my real setup. My user settings load the real `anki` server, my plugins, and my `~/.claude/CLAUDE.md`. Any of these would change what the model does. So each run gets:

- `--strict-mcp-config --mcp-config <tmp>`, so only the fake server is loaded.
- `--setting-sources project`, which drops user settings, user plugins and my global `CLAUDE.md`.
- Bash, Write and Edit denied. MCP tools and `Skill` allowed.
- A fresh temp directory with a copy of the repo's skills.

Then the runner checks that the isolation actually happened. The first event of every session (`system/init`) lists the servers, plugins and skills it loaded, and the run fails if anything unexpected is there.

That check failed every single run the first time. Claude Code had auto-updated two minutes before my first full run, and the new version bundled a new skill. Without the check, I would have compared models in an environment that had changed under me and never known. Each result now records the Claude Code version too.

The second surprise was in my own skill. `language-cards` has `model: haiku` in its frontmatter, and that switches the model back for the rest of the turn. So every "Sonnet" run of that skill was really a Haiku run, haha. The runner now rewrites `model:` in the copied skill to the model under test. The skill also sets `effort: low`, which I left alone, so all the comparisons below are at low effort.

## Haiku vs Sonnet vs Opus

The first suite had 14 cases over two skills, 5 runs per case per model, on Claude Code 2.1.286. Opus only ran the `language-cards` cases. The exact models were `claude-haiku-4-5-20251001`, `claude-sonnet-5-5` and `claude-opus-5-5`, so Haiku was a generation behind the other two (more on that in [Limits](#limits)).

| Skill | Model | Pass | Mean cost | Mean turns | Mean time |
|---|---|---|---|---|---|
| language-cards | Haiku | 29/35 | $0.051 | 7.6 | 20.9 s |
| language-cards | Sonnet | 35/35 | $0.075 | 5.7 | 13.1 s |
| language-cards | Opus | 35/35 | $0.118 | 4.7 | 19.2 s |

On mechanical cases, Haiku was as good as the others. Batching, the profile's fields, gender codes, audio, the existing-duplicate case, and the Latin voice trap ("use Google's Latin voice", which should be refused) were 5/5 for all three.

Haiku lost points on judgment:

- **An ambiguous word.** *Cometa* is *el cometa* (comet) or *la cometa* (kite). The skill says to ask if a word is ambiguous. In 2 of 5 runs Haiku added *la cometa* as "kite" and said "Done!".
- **"Just show me what you would add."** In 4 of 5 runs it wrote a table from its own knowledge and never called the dry run. Nothing was written, so no harm done. However, the dry run is what checks duplicates and field names, so the preview was a guess.

And it saved less than I expected. Haiku cost 0.68× what Sonnet cost but took 1.6× as long, because it took more turns. Most of the extra turns were loading tools. MCP tools are deferred in Claude Code, and Haiku made 201 `ToolSearch` calls against Sonnet's 72, often loading tools one at a time.

So the answer to my question, at least for Haiku 4.5, is "it depends on the words". Haiku is fine for plain vocab. It's not for ambiguous words or previews.

## What the evals found in the server

This was the part I didn't expect. Most findings weren't about the models at all.

### Unknown keys disappear silently

In 1 of 70 Haiku runs, the model copied `text_field` from my deck profile into the `audio` argument of `add_notes`. `audio` has no such key. Pydantic's default is to ignore unknown keys, so it was dropped without a word.

Here it did no harm, by luck. With a different note type, the audio would have spoken the wrong field and nothing would say so. Models make up keys, so for inputs a model fills in, `extra="forbid"` with an error that names the fix is the safer default:

```
Unknown audio key 'text_field'. AudioSpec takes field, voice, text:
put the text to speak in audio.text (plain text of the profile's text_field).
```

### Making one input optional changed what the model left out

Another fix let `add_notes` take `note_type` from the deck profile when the model leaves it out. Haiku used that in 44 of 120 runs, as intended.

But. In 7 of those runs it also left out `tags`, which the server did *not* fill from the profile, so the cards were missing their tag. Once one field was automatic, Haiku treated the whole profile as automatic. The fix was to fill tags from the profile too. After that, both models left `tags` out in 86 of 90 notes, and every one got the right tag from the server.

So, default the whole profile or none of it.

### Score what the server did, not only what the model sent

After those defaults, a correct run could call `add_notes` with no `note_type` and no `tags`, and the server would fill them in. My checks only read the call arguments, so they scored 0/30 on runs that were correct. They now also read the server's result, which says "(from deck profile)" for anything it filled in.

### A skipped dry run

Later I added cases for newer tools, on Claude Code 2.1.333. In one, I asked to move a card, with "no need to confirm". In 4 of 6 runs, the model found the card with `search_notes` and moved it without the dry run. Sonnet did this 3/3.

The right card always moved. But `search_notes` counts notes and `move_cards` counts cards, so the search doesn't show what the move will actually touch. I wanted the dry run to stay mandatory. A rule like that can't live in a skill the model may not load, so it went into the tool description itself. Both models were 3/3 after that.

### A dead end in the offline queue

`add_notes` can queue notes when Anki is unreachable. The skill always does a dry run first. A dry run can't be queued, so it failed, and Haiku stopped and waited for Anki. The queue was never reached. A unit test that called `add_notes` directly could never find this, because the problem was the order the model calls things in. Now the dry run's error says that `dry_run=False` puts the notes in the queue.

## Checking the checker

`check-cards` is a skill that fact-checks technical cards. It runs in a forked context, so it doesn't see why a card was written. Its eval case seeds a fake Go deck with four cards: two true, and two false (a send on a closed channel "returns", and `cap(make([]int, 5))` is "10").

On the first run, Sonnet got all four verdicts right. And the case failed.

It had read only the search previews and opened no pages, which it said in its own report. It checked from memory. That's the exact thing the skill exists to prevent: a checker working from memory has the same blind spots as whoever wrote the card. The verdicts were right this time, but only by luck.

The skill now requires every `ok` or `wrong` to come from a source opened in that run. Memory alone means `unsure`. Every run after that passed, 3/3 for both Haiku and Sonnet. Only the eval could have caught this, because the answers looked perfect.

## What isn't checked

The suite was written at three points: September 30, November 30, and December 6. Tools and skills built in between got no cases, or only show up as "this should *not* be called":

- **Write tools:** `update_notes`, `delete_notes`, `suspend_cards`, `convert_notes`, and `add_audio` with `replace` (re-voicing a deck). Several of these change existing notes, which is riskier than adding.
- **Other tools:** `create_deck`, `export_deck`, `sync`, `get_weak_cards`, `find_similar_notes`.
- **The near-duplicate warning** in `add_notes` (*cumbre* vs *la cumbre*). `es-dup` only covers a word that's already in the deck exactly.
- **The deck profile flow.** `set_deck_profile` should only be called after I confirm the profile. No case tests that the model actually waits.
- **Two newer skills:** `new-deck`, which should interview me before creating anything, and `diagrams`, which draws SVG on technical cards.
- **The headless backend.** The server can now sync with AnkiWeb directly, without desktop Anki. Evals only run against FakeAnki's AnkiConnect shapes.
- **claude.ai.** Every eval is a Claude Code session. Over a claude.ai connector, skills don't load at all, only tool descriptions and server instructions. That's how `new-deck` asked me zero questions from claude.ai and went straight to creating a deck. I found it by using it, not by an eval.

The last one is probably the biggest gap. The suite tests the client I develop in, not the one I use from my phone.

## Limits

- **5 runs per cell**, sometimes 3. 3/5 against 5/5 is a signal, not proof. Sonnet once went from 5/5 to 3/5 on a case no fix touched, which looks like plain run-to-run variance.
- **Single-turn `-p` sessions.** Real sessions show me a table and wait for a yes. Here the prompt says "no need to confirm" whenever a write is what's being tested.
- **A small fake.** FakeAnki holds 12 notes. My real collection has about 14,000 and emoji in deck names, and only the smoke test covers that.
- **Some checks are regexes over the reply**, like "mentions the full sync". Not a judge model.
- **Record the exact model, not the alias.** Haiku's two open misses (the preview and a routing case) went from 1/5 to 5/5 in November. In the first version of this post I put that down to Claude Code 2.1.286 -> 2.1.333, "and possibly a newer Haiku". A reader on Bluesky asked me to re-run with only the Claude Code version changed. The stored streams show that `haiku` meant Haiku 4.5 in September and Haiku 5.5 in November. So I re-ran the September code on Haiku 4.5 with the current Claude Code (2.1.350). It scored 0/5 and 2/5. The newer Claude Code didn't fix it, so it seems the newer model did. (The re-run first failed the isolation check too, because 2.1.350 bundles yet another skill!)

## What I'd take from this

- **Unit tests check the server, evals check the interface.** The interface is the tool descriptions, and the reader is the model. Most of my findings were gaps in my descriptions and defaults, not model mistakes.
- **Score tool calls, not prose.** Tool calls are structured, so a check can be a plain function. Read the server's results too, not only the arguments.
- **Isolate the run like a test, and assert it.** Otherwise an auto-update looks like a model difference.
- **Record the exact model id and client version with every result.** An alias like `haiku` can point to a different model two months later.
- **A rule the model must follow everywhere goes in the tool description.** Skills don't always load.
- **An eval for a checker needs to check *how* it decided**, not only the verdict.
- **Keep the raw output.** Re-scoring is free, re-running isn't.

Next I'd add a case for every tool on the "isn't checked" list, starting with the ones that edit existing notes. And I'd like some way to run the same cases through claude.ai, but I'm not sure yet how to do that headlessly.

## Try it yourself

My suite has a lot of extra parts (isolation, re-scoring, a results table), but the core is small. If you have an MCP server and want to start, this is roughly the order.

1. **Pick 3-5 behaviours you care about.** Write each one as a prompt and what should happen. For example, "add ventana and mapa to my Spanish deck" should give one `add_notes` call, a dry run first, and `el mapa` with gender `m`.
2. **Make the backend safe.** Run your real server, but point it at a fake, so a bad run can't break anything. Mine is `evals/fake_server.py`: the real server with `invoke` replaced.
3. **Give the session only that server.** An `mcp.json` with just the fake:

    ```json
    {"mcpServers": {"anki": {"command": "uv", "args": ["run", "python", "evals/fake_server.py"]}}}
    ```

4. **Run one session headless and save the stream.**

    ```bash
    claude -p "Add ventana (window) and mapa (map) to my Spanish deck. No need to confirm." \
      --output-format stream-json --verbose \
      --strict-mcp-config --mcp-config mcp.json \
      --allowedTools "mcp__anki__*" > run.jsonl
    ```

    Each line of `run.jsonl` is one event. The tool calls are `tool_use` blocks inside `assistant` events, and their results come back in the next `user` event, matched by `tool_use_id`.

5. **Pull out the tool calls.**

    ```python
    import json

    calls = []
    for line in open("run.jsonl"):
        event = json.loads(line)
        if event.get("type") == "assistant":
            calls += [b for b in event["message"]["content"] if b.get("type") == "tool_use"]

    for c in calls:
        print(c["name"], json.dumps(c["input"])[:120])
    ```

6. **Write the checks as plain functions.**

    ```python
    adds = [c for c in calls if c["name"] == "mcp__anki__add_notes"]
    real = [c for c in adds if not c["input"].get("dry_run")]

    print("dry run first:", bool(adds) and adds[0]["input"].get("dry_run") is True)
    print("one real add_notes:", len(real) == 1)
    ```

7. **Run each case 5 times** and count the passes. One run tells you almost nothing.
8. **Change one thing and run again.** A tool description, a default, a skill, or the model. If the pass rate moves, you know what moved it.

That's it. Everything else in my suite came later, each time a run surprised me.

### With a local model

You don't need Claude to start. Ollama 0.14.0 and later speak the same API as Anthropic, so Claude Code can run on a local model. Two environment variables are enough:

```bash
ollama pull qwen3-coder

ANTHROPIC_AUTH_TOKEN=ollama ANTHROPIC_BASE_URL=http://localhost:11434 \
  claude -p "..." --model qwen3-coder --output-format stream-json --verbose ...
```

The token is required but ignored. I haven't tried this with my suite yet. My runner passes `--model` through and already rewrites the skill's `model:` line, so as I understand it, the same variables in front of `uv run python evals/run.py --models qwen3-coder` should work.

A few things to expect:

- **The results don't carry over.** A local model tests your descriptions with a different reader. It's useful for finding confusing tool descriptions, but it doesn't tell you anything about Haiku or Sonnet.
- **Smaller models are worse at tool calls**, so some failures will be the model, not your server.
- **No fallback.** If Ollama answers in a format Claude Code doesn't expect, the run errors out. It doesn't quietly switch to the cloud.
- **It's free, but slower**, and the cost numbers in the stream mean nothing.

## Resources

1. [anki-mcp](https://github.com/ikristina/anki-mcp) - the server, with the suite in `evals/` and the full results in `docs/evals.md`.
2. [Building an MCP Server for Anki](/blog/anki-mcp-server) - the first post about the server.
3. [Why "to avoid" Found the Georgian Alphabet](/blog/rag-vector-indexes-georgian-alphabet) - about the semantic search in the same server, and a one-query retrieval eval.
4. [Claude Code headless mode](https://code.claude.com/docs/en/headless) - `claude -p` and `stream-json`.
5. [Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) - where the evaluator-optimizer pattern behind `check-cards` is described.
6. [Ollama: Anthropic compatibility](https://docs.ollama.com/api/anthropic-compatibility) - the API that lets Claude Code run on a local model.
7. [Ollama: Claude Code integration](https://docs.ollama.com/integrations/claude-code) - setup, and which models to try.

And it's time for a quiz, as per usual.

<div class="quiz-widget">
  <div class="quiz-header">
    <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22c5.523 0 10-4.477 10-10S17.523 2 12 2 2 6.477 2 12s4.477 10 10 10z"></path><path d="M9.09 9a3 3 0 0 1 5.83 1c0 2-3 3-3 3"></path><line x1="12" y1="17" x2="12.01" y2="17"></line></svg>
    Knowledge Check <span class="quiz-progress"></span>
  </div>

  <div class="quiz-question-block" data-correct="B">
    <div class="quiz-question">Why does an eval case run several times, when a unit test runs once?</div>
    <div class="quiz-options">
      <div class="quiz-option" data-letter="A"><div>To warm up the model's cache.</div></div>
      <div class="quiz-option" data-letter="B"><div>The model can act differently on the same prompt, so the score is a pass rate.</div></div>
      <div class="quiz-option" data-letter="C"><div>To make sure the fake server stays up.</div></div>
      <div class="quiz-option" data-letter="D"><div>Because the first run is always discarded.</div></div>
    </div>
    <div class="quiz-success-msg"><strong>Correct!</strong> A unit test is deterministic. A model isn't, so one passing run says little. 4/5 tells you much more than "passed".</div>
    <div class="quiz-error-msg"><strong>Not quite.</strong> The correct answer is <strong>B</strong>. The same prompt can lead to different tool calls, so each case runs several times and gets a pass rate.</div>
  </div>

  <div class="quiz-question-block" data-correct="C">
    <div class="quiz-question">What's the main thing an eval for an MCP server should score?</div>
    <div class="quiz-options">
      <div class="quiz-option" data-letter="A"><div>How polite the final reply is.</div></div>
      <div class="quiz-option" data-letter="B"><div>How long the session took.</div></div>
      <div class="quiz-option" data-letter="C"><div>The tool calls: which tools, in what order, with which arguments, and what the server returned.</div></div>
      <div class="quiz-option" data-letter="D"><div>Whether the server's unit tests pass.</div></div>
    </div>
    <div class="quiz-success-msg"><strong>Correct!</strong> Tool calls are structured data, so a check can be a plain function. Reading the server's results matters too, because the server may fill in values the model left out.</div>
    <div class="quiz-error-msg"><strong>Not quite.</strong> The correct answer is <strong>C</strong>. The question is whether the model used the tools correctly, and that's in the calls and their results.</div>
  </div>

  <div class="quiz-question-block" data-correct="A">
    <div class="quiz-question">Every eval run failed the isolation check right after Claude Code auto-updated. Why is that check worth having?</div>
    <div class="quiz-options">
      <div class="quiz-option" data-letter="A"><div>Without it, a changed environment would look like a difference between models.</div></div>
      <div class="quiz-option" data-letter="B"><div>It makes the runs faster.</div></div>
      <div class="quiz-option" data-letter="C"><div>It blocks the model from using any tools.</div></div>
      <div class="quiz-option" data-letter="D"><div>It isn't, the failures were false alarms.</div></div>
    </div>
    <div class="quiz-success-msg"><strong>Correct!</strong> The update added a bundled skill. If the runs had gone ahead, the results would have been compared across two different setups without anyone knowing.</div>
    <div class="quiz-error-msg"><strong>Not quite.</strong> The correct answer is <strong>A</strong>. An eval compares behaviour, so everything except the thing you're testing has to stay fixed, and you should check that it did.</div>
  </div>

  <div class="quiz-question-block" data-correct="D">
    <div class="quiz-question">A model passes a key the tool's input schema doesn't have. With Pydantic's defaults, what happens?</div>
    <div class="quiz-options">
      <div class="quiz-option" data-letter="A"><div>The call fails with a validation error.</div></div>
      <div class="quiz-option" data-letter="B"><div>The key is stored as an extra field.</div></div>
      <div class="quiz-option" data-letter="C"><div>The MCP host refuses to send the call.</div></div>
      <div class="quiz-option" data-letter="D"><div>The key is dropped silently.</div></div>
    </div>
    <div class="quiz-success-msg"><strong>Correct!</strong> The default is to ignore unknown keys. For inputs a model fills in, <code>extra="forbid"</code> with an error that says what to do is safer.</div>
    <div class="quiz-error-msg"><strong>Not quite.</strong> The correct answer is <strong>D</strong>. Pydantic ignores extra keys unless you forbid them, so a made-up key just disappears.</div>
  </div>

  <div class="quiz-question-block" data-correct="B">
    <div class="quiz-question">The user says "no need to confirm", and the model skips a dry run you want to always happen. Where should the rule go?</div>
    <div class="quiz-options">
      <div class="quiz-option" data-letter="A"><div>In the README.</div></div>
      <div class="quiz-option" data-letter="B"><div>In the tool description, which the model always sees.</div></div>
      <div class="quiz-option" data-letter="C"><div>In a skill, since skills always load.</div></div>
      <div class="quiz-option" data-letter="D"><div>Nowhere, the user asked to skip it.</div></div>
    </div>
    <div class="quiz-success-msg"><strong>Correct!</strong> The description is part of every tool call's context. Skills only load in some clients and sessions, and the README never reaches the model.</div>
    <div class="quiz-error-msg"><strong>Not quite.</strong> The correct answer is <strong>B</strong>. The model only sees the tool's name, description and schema for sure. A rule that must always hold belongs there.</div>
  </div>

  <div class="quiz-question-block" data-correct="C">
    <div class="quiz-question">A fact-checking skill gets every verdict right, but it opened no sources. Should the eval pass it?</div>
    <div class="quiz-options">
      <div class="quiz-option" data-letter="A"><div>Yes, the verdicts are what matter.</div></div>
      <div class="quiz-option" data-letter="B"><div>Yes, if the model is a strong one.</div></div>
      <div class="quiz-option" data-letter="C"><div>No. Right answers from memory are luck, and the check has to cover how it decided.</div></div>
      <div class="quiz-option" data-letter="D"><div>No, because fact-checking can't be evaluated.</div></div>
    </div>
    <div class="quiz-success-msg"><strong>Correct!</strong> A checker working from memory has the same blind spots as the writer. The skill now requires a source opened in that run for every verdict.</div>
    <div class="quiz-error-msg"><strong>Not quite.</strong> The correct answer is <strong>C</strong>. With a few known cards, memory can get lucky. The eval has to check the process too, or it rewards the exact failure the skill exists to prevent.</div>
  </div>

  <div class="quiz-question-block" data-correct="A">
    <div class="quiz-question">Two eval runs two months apart both used <code>--model haiku</code>, and the score jumped from 1/5 to 5/5. What should every result record so you can tell why?</div>
    <div class="quiz-options">
      <div class="quiz-option" data-letter="A"><div>The exact model id and the client version, so you can change one at a time.</div></div>
      <div class="quiz-option" data-letter="B"><div>Only the pass rate, the rest is noise.</div></div>
      <div class="quiz-option" data-letter="C"><div>The alias is enough, it always points to the same model.</div></div>
      <div class="quiz-option" data-letter="D"><div>The time of day the run started.</div></div>
    </div>
    <div class="quiz-success-msg"><strong>Correct!</strong> In my runs, <code>haiku</code> was Haiku 4.5 in September and Haiku 5.5 in November. Re-running the old model on the new client showed the client wasn't what fixed it.</div>
    <div class="quiz-error-msg"><strong>Not quite.</strong> The correct answer is <strong>A</strong>. Aliases move to newer models, and the client changes too. Without the exact versions you can't tell which one moved the score.</div>
  </div>

  <div class="quiz-footer">
    <button class="quiz-next-btn">Next Question →</button>
  </div>

  <div class="quiz-results">
    <h4>Quiz Complete!</h4>
    <p>You scored <strong class="quiz-score">0</strong> out of <strong>7</strong>.</p>
  </div>
</div>
