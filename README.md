### Daniel Kim

Backend and infrastructure engineer in San Jose. By day: distributed systems, search, and data
infrastructure. After hours: tooling that lets AI coding agents do real work safely.

**Now building [Constellation Works](https://constellation-works.com)**, a set of local-first
tools for working with coding agents. No telemetry.

- **[orbit](https://github.com/constellation-works/orbit)**: a local-first software factory for
  AI coding agents. An agent files work as a task, and Orbit runs it in a sandboxed worktree with
  file locks and review gates. Every run ends in a pull request with an audit log. Works with
  Claude Code, Codex, Grok, Antigravity and Muse.
  `brew install constellation-works/tap/orbit`
- **[scribe](https://github.com/constellation-works/scribe)**: a local record of what you asked
  your agents to remember. It holds marked preferences and opted-in sessions from Claude Code,
  Codex and Antigravity, and one CLI searches them with citations.
  `npm install -g @orbit-tools/scribe`
- **[formation](https://github.com/constellation-works/formation)**: runs Claude Code, Codex and
  Antigravity sessions as one crew, with rosters, seat mail and watches.
  `npm install -g @orbit-tools/formation`
- **[canon](https://github.com/constellation-works/canon)**: engineering standards kept as
  versioned rules. Pinned copies are vendored into each repository, and canon reports whether
  each rule is checked, used and worth keeping.
- **[satellites](https://github.com/constellation-works/satellites)**: general-purpose Rust
  crates spun out of Orbit.
- Orbit plugins: [orbit-office](https://github.com/constellation-works/orbit-office) (meetings to
  to-dos, a cited library),
  [orbit-research](https://github.com/constellation-works/orbit-research) (reproducible research
  workflows), [orbit-decision-mail](https://github.com/constellation-works/orbit-decision-mail)
  (answer held work from your inbox).
- Work in progress: [nebula](https://github.com/constellation-works/nebula) (idea lineage graph),
  [orbit-graph](https://github.com/constellation-works/orbit-graph) (code graph indexing).

**Systems projects**

| | |
|---|---|
| [dsearch](https://github.com/danieljhkim/dsearch) | Distributed search engine: BM25, vector, and hybrid ranking over sharded Lucene indices |
| [kvDB](https://github.com/danieljhkim/kvDB) | Distributed key-value store in Java with shard routing, replication, and a control plane |
| [monodev](https://github.com/danieljhkim/monodev) | Reusable dev overlays (agent instructions, scripts, editor config) without polluting git |

**Background:** distributed systems and fault tolerance · search infrastructure (Lucene,
embeddings, ranking) · Java, Go and Rust backend services · data platforms (Spark, Airflow, Hive,
Hadoop, GCP, AWS).

[danieljhk.com](https://danieljhk.com) · [constellation-works.com](https://constellation-works.com)
