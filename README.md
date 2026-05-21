# search-rs

An on-disk search engine written in Rust. It builds a compressed inverted index over a folder of
text documents and answers both **boolean** queries (`AND` / `OR` / `NOT`) and **free-text** queries
ranked with BM25, with automatic spelling correction. Results can be explored from an interactive
command-line REPL or a web interface.

## Table of contents

- [Features](#features)
- [Project layout](#project-layout)
- [Getting started](#getting-started)
  - [Build an index](#build-an-index)
  - [Search from the web interface](#search-from-the-web-interface)
  - [Search from the command line](#search-from-the-command-line)
- [Query syntax](#query-syntax)
- [Architecture](#architecture)
  - [Inverted index](#inverted-index)
  - [Vocabulary and documents](#vocabulary-and-documents)
  - [Query processing](#query-processing)
- [Development](#development)
- [References](#references)

## Features

- **Compressed on-disk index** — postings, offsets, vocabulary, and document metadata are written
  with [Elias gamma](https://en.wikipedia.org/wiki/Elias_gamma_coding) and
  [variable-byte](https://nlp.stanford.edu/IR-book/html/htmledition/variable-byte-codes-1.html)
  encoding, plus delta and prefix compression.
- **Boolean queries** with `AND`, `OR`, `NOT`, and parentheses.
- **Free-text ranking** combining [BM25](https://en.wikipedia.org/wiki/Okapi_BM25) with a proximity
  (minimum-window) score.
- **Spelling correction** via a trigram index and Levenshtein distance.
- **Text preprocessing** — tokenization, lowercasing, and English stemming.
- **Caching** — an LRU cache for postings lists in the engine and an LRU query cache in the server.
- **Parallel index construction** with a live progress bar.
- Two front-ends: an interactive CLI REPL and an [axum](https://github.com/tokio-rs/axum) web app.

## Project layout

This is a Cargo workspace with two crates:

```
search-rs
├── search/          # core engine library + `search` CLI binary
│   └── src/
│       ├── disk/        # bit-level readers/writers and file helpers
│       │   ├── bits_reader.rs
│       │   ├── bits_writer.rs
│       │   └── file_utils.rs
│       ├── engine/      # indexing, querying, scoring
│       │   ├── builder.rs        # in-memory index construction
│       │   ├── documents.rs      # document paths and lengths
│       │   ├── heap.rs           # fixed-size min-heap for top-k results
│       │   ├── postings.rs       # postings I/O and boolean operators
│       │   ├── postings_cache.rs # LRU cache for postings lists
│       │   ├── preprocessor.rs   # tokenization and stemming
│       │   ├── vocabulary.rs     # terms, frequencies, trigram spellcheck
│       │   └── mod.rs            # public `Engine` API and ranking
│       └── main.rs      # CLI entry point (build / load + REPL)
└── server/          # `server` binary: axum + askama web front-end
    └── src/main.rs
```

Once an index is built, four files are produced inside an `.index` subfolder of the document
directory:

| File          | Contents                                                    |
| ------------- | ----------------------------------------------------------- |
| `idx.postings`| Per-term postings lists (doc id, frequency, positions).     |
| `idx.offsets` | Bit offsets into the postings file, one per term.           |
| `idx.alphas`  | Prefix-compressed vocabulary and collection frequencies.    |
| `idx.docs`    | Prefix-compressed document paths and lengths.               |

## Getting started

You need a [Rust toolchain](https://www.rust-lang.org/tools/install) (stable). The commands below use
the provided `makefile`; the equivalent `cargo` invocations are shown for reference.

### Build an index

```
make cli folder=path/to/folder action=build min_f=1 max_p=0.99
```

Equivalent:

```
cargo run --release --bin search path/to/folder build 1 0.99
```

`folder` is a directory of documents to index. The builder walks it recursively (skipping hidden
folders) and writes the index into a `path/to/folder/.index` subfolder. Non UTF-8 files are skipped
with an error message.

Two parameters control vocabulary pruning:

- `min_f` — drop terms that appear in *fewer* documents than this count.
- `max_p` — drop terms that appear in *more* than this fraction of all documents.

An indexed folder ends up looking like this:

```
example
├── .index
│   ├── idx.alphas
│   ├── idx.docs
│   ├── idx.offsets
│   └── idx.postings
├── 1.txt
├── 2.txt
├── 3.txt
└── subfolder
    ├── 1.txt
    ├── 2.txt
    └── 3.txt
```

### Search from the web interface

Load a previously built index and serve it:

```
make web folder=path/to/folder
```

Equivalent:

```
cargo run --release --bin server path/to/folder
```

This loads the index from `path/to/folder/.index` and starts a server on
[http://0.0.0.0:3000](http://0.0.0.0:3000), where you can enter free-text and boolean queries and
expand matching documents inline.

### Search from the command line

Load an index into an interactive REPL:

```
make cli folder=path/to/folder action=load
```

Equivalent:

```
cargo run --release --bin search path/to/folder load
```

Type a query and press enter to see the top-ranked results, their scores, and the query time.

## Query syntax

Both front-ends accept the same two query forms:

- **Free-text** (default) — type a phrase to get documents ranked by relevance:

  ```
  gun control laws
  ```

- **Boolean** — prefix the query with `b: ` and combine terms with `AND`, `OR`, `NOT`, and
  parentheses:

  ```
  b: hello AND there OR NOT man
  ```

Queries are tokenized, stemmed, and spell-corrected against the vocabulary before being evaluated.

## Architecture

### Inverted index

The backbone of the engine is an inverted index: for each term appearing in the documents we store a
list of document IDs, so we can quickly find every document containing a given term.

For each term we save a postings list of the form:

$$\text{n}\\;|\\;(\text{id}_i, f_i, [p_0, \dots, p_m]), \dots$$

where $n$ is the number of documents the term appears in, $\text{id}$ is the document id, $f$ is the
in-document frequency, and the $p_j$ are the positions where the term appears in document $i$.

We also store an offset per term, allowing us to jump straight to the start of its postings list.
Offsets live in a separate file:

$$\text{n}\\;|\\;o_0, \dots, o_n$$

Document IDs are strictly increasing, so they are delta-encoded; the same is done for term positions
and offsets. Those deltas are written with
[Gamma coding](https://en.wikipedia.org/wiki/Elias_gamma_coding), while generic integers such as list
lengths use
[VByte encoding](https://nlp.stanford.edu/IR-book/html/htmledition/variable-byte-codes-1.html).

### Vocabulary and documents

The vocabulary is written to disk using prefix compression: terms are sorted and stored as a
"matching prefix length" plus the remaining suffix. For example, the three words

$$\text{watermelon}\\;\text{waterfall}\\;\text{waterfront}$$

are encoded as

$$0\\;\text{watermelon}\\;5\\;\text{fall}\\;6\\;\text{ront}$$

Spelling correction runs before answering queries. Given a word $w$, a trigram index finds vocabulary
terms sharing at least one trigram with it; we then pick the candidate with the lowest
[Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance) and, as a tie-breaker, the
highest frequency.

$$
\text{lev}(a, b) = \begin{cases}
    |a| & \text{if}\\;|b| = 0, \\
    |b| & \text{if}\\;|a| = 0, \\
    1 + \text{min} \begin{cases}
        \text{lev}(\text{tail}(a), b) \\
        \text{lev}(a, \text{tail}(b)) \\
        \text{lev}(\text{tail}(a), \text{tail}(b)) \\
    \end{cases} & \text{otherwise} \\
\end{cases}
$$

Document paths and lengths are stored with a similar prefix-compressed format:

$$\text{n}\\;|\\;p_0, l_0, \dots, p_n, l_n$$

### Query processing

**Boolean queries** are converted from infix to postfix (shunting-yard) and evaluated on a stack,
where `AND`, `OR`, and `NOT` operate directly on the sorted document-id lists.

$$\text{gun}\\;\text{AND}\\;\text{control}$$

**Free-text queries** return a ranked collection of documents ordered by
[BM25 score](https://en.wikipedia.org/wiki/Okapi_BM25):

$$\text{BM25}(D, Q) = \sum_{i = 1}^{n} \\; \text{IDF}(q_i) \cdot \frac{f(q_i, D) \cdot (k_1 + 1)}{f(q_i, D) + k_1 \cdot \Big (1 - b + b \cdot \frac{|D|}{\text{avgdl}} \Big )}$$

$$\text{IDF}(q_i) = \ln \Bigg ( \frac{N - n(q_i) + 0.5}{n(q_i) + 0.5} + 1 \Bigg )$$

A window (proximity) score is also computed as the size of the query divided by the smallest window
in the document that contains all query terms, or $0$ if they never all co-occur:

$$\text{window}(D, Q) = \frac{|Q|}{\text{min. window}(Q, D)}$$

The two are combined into a final score:

$$\text{score}(D, Q) = \alpha \cdot \text{window}(D, Q) + \beta \cdot \text{BM25}(D, Q)$$

The top results are kept with a fixed-size min-heap, avoiding a full sort of every matching document.

## Development

Run the test suite:

```
make test          # cargo test --release
```

Lint with Clippy:

```
make clippy            # cargo clippy
make clippy-pedantic   # cargo clippy -- -W clippy::pedantic
```

## References

[Introduction to Information Retrieval](https://nlp.stanford.edu/IR-book/information-retrieval-book.html)
— Christopher D. Manning, Prabhakar Raghavan, and Hinrich Schütze.
