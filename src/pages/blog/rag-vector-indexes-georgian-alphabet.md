---
layout: ../../layouts/BlogPost.astro
title: 'Why "to avoid" Found the Georgian Alphabet: RAG and Vector Indexes'
date: '2026-12-08 16:50 MDT'
description: 'My Anki MCP server has semantic search over 10k flashcards. One query returned Georgian alphabet cards instead of the obvious Spanish match. The cause was two separate problems: an approximate vector index that gave up early, and vectors that sit close to everything.'
tags: ['rag', 'embeddings', 'vector-search', 'redis', 'anki', 'mcp', 'ai']
showToc: true
---

In my [post about building an MCP server for Anki](/blog/anki-mcp-server), the server could search my flashcards only by keyword. Since then it has a semantic index: "cards about consensus" finds notes that only say "Raft", and "the cat" finds *el gato*. It also warns me when a card I'm about to add means the same as one I already have.

This week I searched for "to avoid". I have a Spanish card for *evitar*, which means exactly that. The top results were cards from my Georgian alphabet deck: the Georgian spelling of Oslo, Oman, and "control". Not what I expected, haha.

So this post is about how the search works, what a vector index is, and the two separate things that went wrong.

## RAG in one paragraph

RAG stands for retrieval-augmented generation. A model answers better if you first *retrieve* relevant text and put it in front of it, so it doesn't have to rely on what it remembers. There are two halves:

1. **Retrieval**: find the pieces of text most relevant to a question.
2. **Generation**: a language model reads those pieces and writes the answer.

In an MCP server, the server only does the first half. Claude is the generator. It calls `find_similar_notes`, reads the results, and decides what to say. No language model runs inside my server.

## Embeddings: text as a point in space

To retrieve by meaning, you need a way to compare meanings. That's what an **embedding model** does. It's a small neural network (mine is `paraphrase-multilingual-MiniLM-L12-v2`, which runs locally) that turns a piece of text into a list of numbers, here 384 of them. You can think of that list as a point in a 384-dimensional space.

The model is trained so that texts with similar meanings land near each other, even across languages. "to avoid", *evitar* and the Norwegian *å unngå* end up in the same neighbourhood. "Closeness" is usually measured with **cosine similarity**: 1.0 means pointing the same way, around 0 means unrelated.

```mermaid
flowchart LR
    subgraph Indexing["Indexing (once, then incrementally)"]
        N["Anki note<br/>evitar | to avoid | V"] --> E1["Embedding model"] --> V1["384 numbers"] --> R[("Redis")]
    end
    subgraph Query["Every search"]
        Q["to avoid"] --> E2["Same model"] --> V2["384 numbers"] --> K["Nearest stored vectors"]
    end
    R --> K --> C["Claude reads the matching notes"]
```

Indexing runs once over the whole collection (10,615 notes took 103 seconds on my laptop) and after that only re-embeds notes that changed. Each vector is stored in Redis next to the note's id, deck and note type.

A search embeds the query with the *same* model and asks Redis for the stored vectors closest to it. The index is what does that last step ("find the nearest vectors").

## Vector indexes: exact or approximate

### What an index is, and why vectors need a different kind

An index is a separate structure that helps you find rows without reading all of them. In a regular database that's usually a B-tree. The values are kept sorted, so "find id 42" or "find everything between 10 and 20" only touches a small part of the tree.

That works because numbers and strings have an order. Vectors don't, at least not one that helps. You can't sort 384-dimensional points so that the ones close to each other end up next to each other in the list. And the question is different too. It isn't "find this exact value", it's "find the few points closest to this one", for a query point that has never been seen before. A vector index is a structure built for that question.

In Redis the index is also separate from the data. The vectors live in ordinary hashes (one per note), and the index is a definition on top of them: "index every hash with this key prefix, and treat this field as a 384-number vector". That separation turns out to matter later.

### Flat: compare with everything

The obvious way to find the nearest vectors is to compare the query with every stored vector and keep the best few. That's a **flat** (brute-force) index. It's exact, so it always returns the true nearest neighbours. However, its cost grows linearly with the collection. For 10k vectors of 384 numbers that's about 4 million multiply-adds per query, which takes a few milliseconds. For a billion vectors it's hopeless.

### Approximate: HNSW and IVF

So vector databases offer **approximate nearest neighbour** (ANN) indexes. You give up a little accuracy and get a lot of speed. The most popular one is **HNSW** (Hierarchical Navigable Small World, [Malkov and Yashunin, 2016](https://arxiv.org/abs/1603.09320)):

- Every vector is a node in a graph, linked to a handful of its near neighbours.
- There are several layers. The top layers are sparse, with long-range links, and the bottom layer has everything. It's a bit like a skip list.
- A search starts at the top, walks greedily towards the query, drops a layer, and repeats. On the bottom layer it explores the neighbourhood around where it landed.

How much of that neighbourhood it explores is a setting. In Redis it's `EF_RUNTIME`: the size of the candidate list kept during the search. The default is 10. A bigger value means more nodes visited, better recall, and a slower search.

There are two more settings, and these ones apply when the graph is *built*, not when it's searched:

- `M` is how many neighbours each node links to (16 by default in Redis, and twice that on the bottom layer). More links means a better connected graph, but more memory and a slower build.
- `EF_CONSTRUCTION` is the same candidate-list idea as `EF_RUNTIME`, used while inserting each vector to pick its neighbours (200 by default). A bigger value builds a better graph, slower.

So HNSW costs more than a flat index in two ways. It stores the graph on top of the vectors, and every insert has to find a place in that graph. What you get back is a search that only visits a small part of the collection.

The other common family is **IVF** (inverted file). It splits the vectors into clusters ahead of time, with something like k-means. A search first finds the clusters whose centres are closest to the query, then compares the query only with the vectors in those clusters. The knob is how many clusters to look in (often called `nprobe`). If the true nearest neighbour sits in a cluster you didn't open, you miss it.

It's the same trade as HNSW, just with different knobs. Either way, **approximate indexes can miss the true answer**, and nothing in the result tells you they did.

## What happened: two problems

### Problem 1: the approximate index gave up early

My index was HNSW with Redis defaults. When I ran the same "to avoid" query with a wider search, the results changed completely:

| `EF_RUNTIME` | Top results for "to avoid" |
|---|---|
| 10 (default) | ოსლო (Oslo) 0.54, ომანი (Oman) 0.53, კონტროლი (control) 0.51 |
| 200 | *evitar* 0.80, *evitar* 0.75, *impedir* (to prevent) 0.68, *å unngå* 0.67 |
| 2000 | the same as 200 |

The *evitar* card scores 0.80. The Georgian cards score 0.54. With a narrow search width, the greedy walk landed among 441 Georgian notes that all sit close to each other, filled its candidate list with them, and never reached the Spanish neighbourhood.

So I stopped using an approximate index at all. At ten thousand notes, a flat index costs a few milliseconds, and I'd rather have exact than "probably right". Switching index types in Redis doesn't even need re-embedding: you drop the index definition but keep the stored documents, create a new one, and Redis re-indexes the existing hashes. The migration took 1.2 seconds.

### Problem 2: some vectors are close to everything

With exact search, "to avoid" was fixed. But. A one-word query, just "evitar", still put Georgian cards on top at 0.79, and this time that was the honest answer.

The Georgian deck isn't vocabulary. It's for learning to *read* the script: Georgian letters on the front, the Latin transliteration on the back ("oslo", "zmna", "bidza"), and no English meaning anywhere. The model can't place most of these by meaning, especially very short words and place names. ოსლო scores only 0.50 against "Oslo". It does know Georgian to some degree, though. კონტროლი against "control" scores 0.95.

As I understand it, text the model can't make sense of tends to land near the middle of the space, in a generic spot that isn't strongly *about* anything. A one-word query carries little context too, so it also lands nearish the middle. Two points near the middle are close to each other, so the similarity is high without any shared meaning. In high-dimensional spaces this is a known effect called **hubness** ([Radovanović et al., 2010](https://www.jmlr.org/papers/v11/radovanovic10a.html)): a few points show up as a neighbour of almost everything.

> [!note]
> **Hubness, briefly.** A *hub* is a point that appears in the nearest-neighbour lists of far more points than average. In many dimensions, distances between random points concentrate: most pairs end up about equally far apart, so the points that sit closest to the centre of the data become everyone's near neighbour. Common fixes: keep junk text out of the index (what I did), subtract the mean vector before comparing ("centering"), or adjust each score by how popular that neighbour is in general, as CSLS ([Conneau et al., 2018](https://arxiv.org/abs/1710.04087)) does for cross-lingual word matching.

I tried embedding only the transliteration, to keep the Georgian script out of it. It didn't help. "bidza" still scores 0.51 against "to avoid", because a transliterated Georgian word means just as little to the model.

These cards have no meaning to search by, so I just left them out. Each deck in my server has a profile of saved conventions, and I added an option, `semantic_index: false`. The next index run removed the 441 notes. My duplicate check still covers that deck, because it also does an exact same-word comparison that doesn't use the index.

After both fixes:

| Query | Top results |
|---|---|
| "to avoid" | *evitar* 0.80, *evitar* 0.75, *impedir* 0.68, *å unngå* 0.67 |
| "evitar" | *impedir* 0.68, a Handel piece 0.68, *evitar* 0.66, *evitar* 0.65 |

The Handel card shows that a single word is still a weak query, even without the Georgian deck. I think that's expected, a short phrase gives the model much more to work with.

## What I'd take from this

- **Pick approximate search on purpose.** HNSW exists for millions of vectors. Below roughly a hundred thousand, an exact flat index is usually fast enough, and you stop getting silent misses. If you do use HNSW, the search-width setting (`EF_RUNTIME`, `ef_search`, `ef`) matters, and recall should be measured, not assumed.
- **Not everything belongs in the index.** Text without meaning (IDs, codes, alphabet drills, transliterations) is hard to find, and on top of that it shows up in other queries' results.
- **One bad result can have two causes.** I first blamed the Georgian cards, and I was half right. The approximate index was the bigger problem, and only an exact search showed what the Georgian cards were really doing.
- **Keep a fixed test query.** My smoke test already asserts that "to avoid" finds *evitar*, and it fails on the broken index. One known query and its expected answer, checked after every rebuild, is probably the cheapest retrieval eval you can have.

## Try it yourself

If you run Redis with a vector index, `redis-cli` shows what's going on inside. These are the commands I used while writing this post.

List the indexes:

```
redis-cli
127.0.0.1:6379> FT._LIST
1) idx:anki_notes
```

Show how an index is set up:

```
127.0.0.1:6379> FT.INFO idx:anki_notes
```

The output is long. The parts worth looking at:

- `attributes`: the vector field with its `algorithm` (`FLAT` or `HNSW`), `dim` and `distance_metric`. Mine says `FLAT`, `384`, `COSINE`.
- `num_docs`: how many hashes are indexed. Mine is 10174, which is the 10,615 notes minus the 441 Georgian ones.
- `vector_index_sz_mb`: how much memory the vectors take. Mine is 15.47 MB. The raw vectors are 10,174 × 384 × 4 bytes, about 14.9 MB, so a flat index is basically the vectors themselves.

A flat index has no `M` or `EF_*` settings, so they don't show up in `FT.INFO`. To see the HNSW defaults, create a throwaway HNSW index, read it, and drop it:

```
FT.CREATE tmp_hnsw ON HASH PREFIX 1 tmp: SCHEMA v VECTOR HNSW 6 TYPE FLOAT32 DIM 4 DISTANCE_METRIC COSINE
FT.INFO tmp_hnsw
```

In the `FT.INFO` output, the vector field now lists the HNSW settings Redis filled in:

```
 7) algorithm
 8) HNSW
...
15) M
16) (integer) 16
17) ef_construction
18) (integer) 200
19) ef_runtime
20) (integer) 10
```

Clean up:

```
FT.DROPINDEX tmp_hnsw
```

Nothing uses the `tmp:` prefix, so it indexes no data. And `FT.DROPINDEX` without `DD` only drops the index definition, never the hashes. That's also how I switched from HNSW to flat without re-embedding anything.

## Resources

1. [anki-mcp](https://github.com/ikristina/anki-mcp) - my MCP server for Anki, where the semantic index and `find_similar_notes` live.
2. [Building an MCP Server for Anki](/blog/anki-mcp-server) - the earlier post, from before the semantic index.
3. [Redis: Vector search concepts](https://redis.io/docs/latest/develop/ai/search-and-query/vectors/) - FLAT vs HNSW in Redis, and the defaults for `M`, `EF_CONSTRUCTION` and `EF_RUNTIME`.
4. [paraphrase-multilingual-MiniLM-L12-v2](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2) - the embedding model I use, 384 dimensions, runs locally.
5. [Malkov and Yashunin, Efficient and robust approximate nearest neighbor search using HNSW graphs (2016)](https://arxiv.org/abs/1603.09320) - the HNSW paper.
6. [Radovanović et al., Hubs in Space (JMLR, 2010)](https://www.jmlr.org/papers/v11/radovanovic10a.html) - where the hubness effect is described.
7. [Conneau et al., Word Translation Without Parallel Data (2018)](https://arxiv.org/abs/1710.04087) - introduces CSLS, one of the fixes for hubness.

And it's time for a quiz, as per usual.

<div class="quiz-widget">
  <div class="quiz-header">
    <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22c5.523 0 10-4.477 10-10S17.523 2 12 2 2 6.477 2 12s4.477 10 10 10z"></path><path d="M9.09 9a3 3 0 0 1 5.83 1c0 2-3 3-3 3"></path><line x1="12" y1="17" x2="12.01" y2="17"></line></svg>
    Knowledge Check <span class="quiz-progress"></span>
  </div>

  <div class="quiz-question-block" data-correct="B">
    <div class="quiz-question">An MCP server exposes a semantic search tool to Claude. Which half of RAG does the server do?</div>
    <div class="quiz-options">
      <div class="quiz-option" data-letter="A"><div>Generation: it writes the answer with its own model.</div></div>
      <div class="quiz-option" data-letter="B"><div>Retrieval: it finds the relevant text and returns it.</div></div>
      <div class="quiz-option" data-letter="C"><div>Both, the server runs the whole pipeline.</div></div>
      <div class="quiz-option" data-letter="D"><div>Neither, the host does all of it.</div></div>
    </div>
    <div class="quiz-success-msg"><strong>Correct!</strong> The server embeds the query and returns the nearest notes. Claude reads them and writes the answer, so Claude is the generator.</div>
    <div class="quiz-error-msg"><strong>Not quite.</strong> The correct answer is <strong>B</strong>. No language model runs inside the server. It only retrieves, and the model in the host does the generation.</div>
  </div>

  <div class="quiz-question-block" data-correct="C">
    <div class="quiz-question">Why doesn't a regular B-tree index work for finding similar vectors?</div>
    <div class="quiz-options">
      <div class="quiz-option" data-letter="A"><div>B-trees can't store floating point numbers.</div></div>
      <div class="quiz-option" data-letter="B"><div>384 numbers are too big for one B-tree key.</div></div>
      <div class="quiz-option" data-letter="C"><div>Vectors have no sort order that keeps close points next to each other, and the query is "closest to this", not "equal to this".</div></div>
      <div class="quiz-option" data-letter="D"><div>B-trees only work in memory.</div></div>
    </div>
    <div class="quiz-success-msg"><strong>Correct!</strong> A B-tree is fast because its values are sorted. High-dimensional points can't be sorted in a way that keeps neighbours together, so vector indexes use other structures.</div>
    <div class="quiz-error-msg"><strong>Not quite.</strong> The correct answer is <strong>C</strong>. The problem is the lack of a useful order, plus a different kind of question: nearest neighbours of a point you've never seen.</div>
  </div>

  <div class="quiz-question-block" data-correct="A">
    <div class="quiz-question">An HNSW search with <code>EF_RUNTIME</code> 10 misses the obvious match. What does raising it to 200 do?</div>
    <div class="quiz-options">
      <div class="quiz-option" data-letter="A"><div>Keeps a bigger candidate list during the search, so it visits more nodes. Better recall, slower search.</div></div>
      <div class="quiz-option" data-letter="B"><div>Rebuilds the graph with more links per node.</div></div>
      <div class="quiz-option" data-letter="C"><div>Returns 200 results instead of 10.</div></div>
      <div class="quiz-option" data-letter="D"><div>Switches the index to exact search.</div></div>
    </div>
    <div class="quiz-success-msg"><strong>Correct!</strong> <code>EF_RUNTIME</code> is a query-time setting. A wider candidate list let my search get out of the Georgian cluster and reach <em>evitar</em>.</div>
    <div class="quiz-error-msg"><strong>Not quite.</strong> The correct answer is <strong>A</strong>. It doesn't change the graph or the number of results. It only changes how much of the graph each search explores.</div>
  </div>

  <div class="quiz-question-block" data-correct="D">
    <div class="quiz-question">Which HNSW setting is used when the graph is built, not when it's searched?</div>
    <div class="quiz-options">
      <div class="quiz-option" data-letter="A"><div><code>EF_RUNTIME</code></div></div>
      <div class="quiz-option" data-letter="B"><div><code>DISTANCE_METRIC</code> only</div></div>
      <div class="quiz-option" data-letter="C"><div><code>LIMIT</code></div></div>
      <div class="quiz-option" data-letter="D"><div><code>EF_CONSTRUCTION</code> (and <code>M</code>)</div></div>
    </div>
    <div class="quiz-success-msg"><strong>Correct!</strong> <code>M</code> sets how many neighbours each node links to, and <code>EF_CONSTRUCTION</code> sets how hard the build looks for them. Both shape the graph itself.</div>
    <div class="quiz-error-msg"><strong>Not quite.</strong> The correct answer is <strong>D</strong>. <code>EF_RUNTIME</code> is per search. <code>M</code> and <code>EF_CONSTRUCTION</code> are fixed when the graph is built.</div>
  </div>

  <div class="quiz-question-block" data-correct="B">
    <div class="quiz-question">What is a "hub" in a high-dimensional vector space?</div>
    <div class="quiz-options">
      <div class="quiz-option" data-letter="A"><div>The entry point at the top layer of an HNSW graph.</div></div>
      <div class="quiz-option" data-letter="B"><div>A point that shows up in the nearest-neighbour lists of far more points than average.</div></div>
      <div class="quiz-option" data-letter="C"><div>The centre of an IVF cluster.</div></div>
      <div class="quiz-option" data-letter="D"><div>A vector with similarity 1.0 to itself.</div></div>
    </div>
    <div class="quiz-success-msg"><strong>Correct!</strong> Text the model can't place tends to land near the middle of the space, and points near the middle end up close to almost everything. That's what my Georgian cards were doing.</div>
    <div class="quiz-error-msg"><strong>Not quite.</strong> The correct answer is <strong>B</strong>. Hubness is about the data, not the index. Even an exact search returns hubs, because they really are close by cosine similarity.</div>
  </div>

  <div class="quiz-question-block" data-correct="A">
    <div class="quiz-question">You have about 10,000 vectors. Which index makes the most sense?</div>
    <div class="quiz-options">
      <div class="quiz-option" data-letter="A"><div>Flat. It's exact and still only takes a few milliseconds per query.</div></div>
      <div class="quiz-option" data-letter="B"><div>HNSW with defaults, because approximate is always faster.</div></div>
      <div class="quiz-option" data-letter="C"><div>IVF with one cluster.</div></div>
      <div class="quiz-option" data-letter="D"><div>No index, filter in the application.</div></div>
    </div>
    <div class="quiz-success-msg"><strong>Correct!</strong> At this size brute force is cheap, and you never get a silent miss. HNSW starts paying off at much bigger collections.</div>
    <div class="quiz-error-msg"><strong>Not quite.</strong> The correct answer is <strong>A</strong>. Approximate indexes trade recall for speed, and at 10k vectors you don't need the speed.</div>
  </div>

  <div class="quiz-question-block" data-correct="C">
    <div class="quiz-question">A flat index holds 10,174 vectors of 384 <code>FLOAT32</code> numbers. Roughly how much memory do the vectors take?</div>
    <div class="quiz-options">
      <div class="quiz-option" data-letter="A"><div>About 1.5 MB</div></div>
      <div class="quiz-option" data-letter="B"><div>About 150 KB</div></div>
      <div class="quiz-option" data-letter="C"><div>About 15 MB</div></div>
      <div class="quiz-option" data-letter="D"><div>About 1.5 GB</div></div>
    </div>
    <div class="quiz-success-msg"><strong>Correct!</strong> 10,174 × 384 × 4 bytes is about 15.6 million bytes. Redis reports 15.47 MB for my index, so a flat index is basically just the vectors.</div>
    <div class="quiz-error-msg"><strong>Not quite.</strong> The correct answer is <strong>C</strong>. Each number is 4 bytes, so each vector is 1,536 bytes, and 10,174 of them come to about 15 MB.</div>
  </div>

  <div class="quiz-footer">
    <button class="quiz-next-btn">Next Question →</button>
  </div>

  <div class="quiz-results">
    <h4>Quiz Complete!</h4>
    <p>You scored <strong class="quiz-score">0</strong> out of <strong>7</strong>.</p>
  </div>
</div>
