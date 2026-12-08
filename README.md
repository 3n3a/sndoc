# sndoc

A local-first **CLI** for the official **ServiceNow product documentation** —
**hybrid semantic + keyword search** and fetch as clean Markdown — usable by both
humans and AI agents. The single source of truth is the
[`ServiceNow/ServiceNowDocs`](https://github.com/ServiceNow/ServiceNowDocs)
GitHub mirror, which the CLI clones on first run, refreshes daily, and reindexes
whenever the docs change. The same capabilities are also exposed over **MCP**
(`sndoc serve`) for use in Claude Code / Desktop, or remotely over Streamable
HTTP (`sndoc serve --http`) for claude.ai/Enterprise custom connectors.

## Install

### Pre-built binary (recommended)

Download the latest release from [GitHub Releases](../../releases):

- **Windows**: `sndoc-setup.exe` (installer) or `sndoc-windows-amd64.exe` (portable)
- **Linux**: `sndoc-linux-amd64`
- **macOS** (Apple Silicon): `sndoc-macos-arm64`

The Windows installer adds `sndoc` to your PATH and can install the Claude skill for you.

The macOS binary is not notarized, so after a download make it executable and
clear the quarantine flag, otherwise Gatekeeper blocks it:

```bash
chmod +x sndoc-macos-arm64
xattr -d com.apple.quarantine sndoc-macos-arm64   # "No such xattr" is fine
```

### From source

Uses [Rust](https://www.rust-lang.org/) (stable), a C compiler, and `cmake`
(for the bundled SQLite + sqlite-vec, and for git2's vendored libgit2 build).

```bash
cargo install --path .   # installs a global `sndoc` command
# or, in a checkout:
cargo build --release && ./target/release/sndoc --help
```

On first run `sndoc` clones the docs repo (a full clone via
[libgit2](https://libgit2.org/) — vendored in via the [`git2`](https://github.com/rust-lang/git2-rs)
crate, so no `git` binary is needed) and downloads the embedding model
(`minishlab/potion-retrieval-32M`, cached). A version fine-tuned on these docs
is available as an opt-in, see [Embedding model](#embedding-model).
Everything it writes lives under the per-user data dir, e.g.
`~/.local/share/sndoc/` on Linux — override with `--data-dir` or `SNDOC_DATA_DIR`.

### Build the native binary locally

The release binaries are a single self-contained `cargo` build — the bundled
SQLite (with FTS5), the `sqlite-vec` `vec0` extension, and the git client
(libgit2, vendored via `git2`) are all compiled in, so there is no loadable
extension and no `git` binary at runtime. Building from source needs `cmake`
on `PATH` (libgit2's vendored build uses it); the release binaries themselves
don't. The embedding model is **not** bundled — it is downloaded from Hugging
Face on first run.

```bash
cargo build --release        # produces target/release/sndoc[.exe]
# Windows installer (requires Inno Setup):
iscc installer\installer.iss
```

[`.github/workflows/release.yml`](.github/workflows/release.yml) builds all three
platforms on `v*` tags.

## Commands

| Command | What it does |
| --- | --- |
| `sndoc search "<query>" [--limit N] [--json]` | Hybrid search over the latest release; returns topics with a repo `path` to fetch |
| `sndoc fetch <path> [--version <release>] [--live] [--json]` | Fetch a topic as Markdown by its repo `path` |
| `sndoc fetch-url <url> [--live] [--json]` | Fetch a topic from a `docs.servicenow.com` URL or an `r/...` reader path |
| `sndoc list-versions [--json]` | Available release versions, newest first (latest flagged) |
| `sndoc index [--branch <release>] [--force]` | Build/rebuild the search index from the local clone |
| `sndoc update [--no-index]` | Refresh the clone and reindex on change — the cron/daemon entry point |
| `sndoc serve [--http <addr> --token <token>]` | Run the MCP server: stdio by default, or Streamable HTTP (bearer-token gated) when `--http` is given |
| `sndoc doctor` | Check sqlite-vec + FTS5, the index, and clone status |
| `sndoc query-log [--export <file.tsv>] [--json]` | Summarise the opt-in query log and export candidate eval questions (see [Query log](#query-log)) |

Pass `--json` to any read command for structured output (agent-friendly). Global
flags `--data-dir` and `--no-index` go before the subcommand
(`sndoc --no-index update`); `update` also accepts `--no-index` directly.

`fetch`/`fetch-url` read from the **local clone** by default — fully offline for
every release, since the full clone has all branches' blobs (docs are read
straight from the git object store, no working-tree checkout). Pass `--live` to
read live from `raw.githubusercontent.com` instead, or set
`SNDOC_FETCH_SOURCE=live` to make live the default.

```bash
sndoc search "how to query a GlideRecord"
sndoc fetch administer/reference-pages/concept/c_GlideRecordQueries.md
sndoc fetch-url https://www.servicenow.com/docs/r/administer/.../c_Foo
sndoc list-versions --json
```

## How it works

```
 first run / daily / sndoc update
   ├─ clone ServiceNowDocs via libgit2/git2 (full clone: all refs + history + blobs, no git binary)
   ├─ fetch (throttled to once/24h on the auto path; forced by `update`)
   └─ if latest-branch commit != indexed commit → reindex
         read markdown/** from the object store → chunk by heading → embed (model2vec, local)
                                                → SQLite (FTS5 + sqlite-vec)
                                                  │  data dir: index/latest.db + manifest.json
 search ─┐  core/search.rs ── core/index_store.rs (rusqlite + sqlite-vec, hybrid RRF)
 fetch  ─┤                 └─ core/embed.rs (model2vec-rs query embedding)
 list   ─┘  core/repo.rs ── libgit2 refs (versions, newest first) · raw.githubusercontent.com (--live)
```

- **Index.** On change, the CLI reads every `markdown/**` file on the latest
  release branch straight from the git object store, chunks by heading, embeds
  each chunk with a **local**
  [model2vec](https://github.com/MinishLab/model2vec) static model
  (`minishlab/potion-retrieval-32M` by default, 512-dim — a token→vector lookup
  + mean pool, no transformer forward pass, no API) via
  [model2vec-rs](https://github.com/MinishLab/model2vec-rs), and builds a SQLite
  file with an **FTS5** (BM25) table and a **`sqlite-vec`** vector table.
- **Search (hybrid).** Embeds the query, runs BM25 + vector KNN, and fuses them
  with weighted **Reciprocal Rank Fusion**. BM25 weights title and frontmatter
  description hits above body text and ignores function words ("how", "to");
  the vector arm catches queries that share no words with the topic. Results
  are deduped to the best chunk per file, and the same topic published under
  several paths is listed once.
- **Release notes** (`release-notes/**` and the combined upgrade notes under
  `delta-*/`) count half in the ranking unless the query asks about release
  notes or upgrades, so they no longer crowd out the feature docs.
- **Search quality.** `cargo run --release --example eval` measures retrieval
  (R@k, MRR) against the built index, both on sampled topics and on the
  hand-written questions in `examples/eval-questions.tsv`
  (`-- --queries examples/eval-questions.tsv --verbose`); `--sweep*` flags
  grid-search the ranking knobs in `SearchParams`. MRR on held-out topics
  (title / description / description minus title) went from 0.70 / 0.84 / 0.58
  in v0.5 to 0.87 / 0.96 / 0.81, and the right page for real questions is in
  the top 10 for 24 of 27 (v0.5: 22). Details:
  [`tools/train-vectors`](tools/train-vectors/README.md#results).
- **Index freshness.** The index records the docs commit, its layout version
  and the embedding model; if any of them changes, the next run rebuilds it.
- **Fetch & versions.** Markdown is read from the local clone's object store on
  the requested branch (latest by default), or from `raw.githubusercontent.com`
  with `--live`. Versions are the clone's release branches, **newest first**
  (no hardcoded release list). The repo's default branch (origin/HEAD) is the
  latest. The others follow in release order: names run A–Z and then wrap
  (Xanadu, Yokohama, Zurich, Australia, Brazil), so each is placed by how far
  its first letter lies behind the latest's. Tip commit date is only a
  tie-break, because older branches get backport commits. An unknown
  `--version` is an error, never a silent switch to the latest.
- **When a fetch fails.** If the fetch fails, retry the same `path` with the
  next older release from `list-versions` (newest first), one release at a
  time. If every release fails, the path is probably wrong: search for the
  topic title, fetch the matching result's `path`, and tell the user which
  path and release the content came from. Search runs once. If no hit's title
  matches, stop and report the path, the releases tried and the query. Never
  order releases by name, since Australia is newer than Zurich. Examples:
  - `fetch <path>` fails on brazil (latest) → `fetch <path> --version australia`
    succeeds → answer "from australia (older than latest brazil; may be out of date)".
  - The link target `it-service-management/now-assist-itsm-aiagents-voice.md`
    fails on every release → `search "Now Assist ITSM AI agents voice"` →
    fetch the returned
    `it-service-management/now-assist-for-it-service-management-itsm/now-assist-itsm-aiagents-voice.md`
    → report that the original path failed and give the corrected one.

## Embedding model

The default is the general-purpose `minishlab/potion-retrieval-32M`. A copy
fine-tuned on these docs with [`tools/train-vectors`](tools/train-vectors/) is
published as the [`embed-model-v1`](../../releases/tag/embed-model-v1) release
and can be used instead:

```bash
export SNDOC_EMBED_MODEL=https://github.com/3n3a/sndoc/releases/download/embed-model-v1
sndoc index   # downloads it once into <data dir>/models/ and rebuilds the index
```

It clearly wins on synthetic held-out queries, but on the 27 real questions
collected so far the difference is within noise, so it is opt-in until more
real questions (see [Query log](#query-log)) show a clear gain. Results:
[`tools/train-vectors`](tools/train-vectors/README.md#results).

## Query log

With `SNDOC_QUERY_LOG=1` (on in the Docker image), every search and fetch is
written to `<data dir>/query-log.db` (SQLite): time, source (`cli`,
`mcp-stdio`, `mcp-http`), a session id (the MCP session over HTTP, one per
process otherwise), the query and the returned paths, or the fetched path. No
client addresses or tokens are stored. Queries can contain anything users type,
so treat the file as sensitive; `SNDOC_QUERY_LOG_RETENTION_DAYS` drops older
events. Logging never fails a request.

A search followed, in the same session, by a fetch of one of its results is a
good guess at a (question, answer) pair. `sndoc query-log` summarises the log;
`--export candidates.tsv` writes those pairs in the format of
`examples/eval-questions.tsv`. Review them (an agent sometimes fetches a page
that turns out not to answer the question), then add the good ones and rerun
`cargo run --release --example eval -- --queries examples/eval-questions.tsv`.
On a Docker deployment:

```bash
docker compose exec sndoc sndoc query-log --export /data/candidates.tsv
docker compose cp sndoc:/data/candidates.tsv .
```

## Daily refresh (daemon)

Any command auto-refreshes the clone at most once every 24 h. For an unattended
refresh, run `sndoc update` from cron or a systemd timer:

```cron
# refresh ServiceNow docs + reindex every day at 03:00
0 3 * * *  sndoc update
```

Use `sndoc update --no-index` to refresh the clone only (skip the re-embed).

## Use from Claude (MCP)

`sndoc serve` runs an MCP stdio server exposing the same four capabilities as
tools (`search_servicenow_docs`, `fetch_servicenow_doc`,
`fetch_servicenow_doc_by_url`, `list_servicenow_versions`).

> **Note:** the MCP server defaults to fetching doc bodies **live over HTTP** from
> GitHub (`SNDOC_FETCH_SOURCE=live` under `serve`) so a `fetch` tool call never
> waits on a large clone that hasn't finished yet. Search is unaffected (it reads
> the local index). Set `SNDOC_FETCH_SOURCE=local` to force clone-backed reads
> (fully offline once the clone exists).

> **Heads up:** MCP hosts spawn the server with their own stripped environment,
> not your interactive shell's `PATH`. A bare `sndoc` command therefore often
> fails with `spawn sndoc ENOENT` — the host can't find the executable that
> `cargo install` put in `~/.cargo/bin` (or the Windows installer put in
> `C:\Program Files (x86)\sndoc`). The fix is to give the host a command it can
> resolve: an absolute path to the binary.

**Claude Code** — launched from a terminal, so it usually inherits your `PATH`:

```bash
claude mcp add sndoc -- sndoc serve
# If the host can't find it (spawn sndoc ENOENT), pass the absolute path:
claude mcp add sndoc -- "$(which sndoc)" serve       # macOS/Linux
```

**Claude Desktop** — a GUI app; it does **not** inherit your shell `PATH`, so use
the absolute path (find it with `which sndoc` / `where sndoc`) in
`claude_desktop_config.json`:

```jsonc
// macOS/Linux (cargo install → ~/.cargo/bin)
{ "mcpServers": { "sndoc": { "command": "/Users/you/.cargo/bin/sndoc", "args": ["serve"] } } }
```

```jsonc
// Windows (installer → C:\Program Files (x86)\sndoc)
{ "mcpServers": { "sndoc": { "command": "C:\\Program Files (x86)\\sndoc\\sndoc.exe", "args": ["serve"] } } }
```

### Remote MCP over HTTP

To run `sndoc` on a server and reach it remotely (Claude Code, Claude Desktop,
or a claude.ai/Enterprise custom connector) instead of spawning it locally over
stdio, use `--http`. Every request must carry a bearer token — there is no
transport-level TLS, so put a reverse proxy in front for HTTPS:

```bash
sndoc serve --http 127.0.0.1:8080 --token <a-long-random-secret>
# or via env instead of flags: SNDOC_HTTP_ADDR / SNDOC_HTTP_TOKEN
```

The server listens for [Streamable HTTP](https://modelcontextprotocol.io/) at
`/mcp` (e.g. `http://127.0.0.1:8080/mcp`) and rejects any request without a
matching `Authorization: Bearer <token>` header. It binds plain HTTP on
purpose — terminate TLS in front of it:

```
Claude ──HTTPS──▶ reverse proxy (Caddy/nginx, cert)  ──HTTP──▶  sndoc serve --http 127.0.0.1:8080
```

A minimal Caddy config (automatic HTTPS via Let's Encrypt):

```caddyfile
sndoc.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

Connect from **Claude Code**:

```bash
claude mcp add --transport http sndoc https://sndoc.example.com/mcp \
  --header "Authorization: Bearer <a-long-random-secret>"
```

Connect from **claude.ai** (Settings → Connectors → Add custom connector):
enter the `https://sndoc.example.com/mcp` URL, then add the same
`Authorization: Bearer <token>` header under the connector's request-headers
option.

### Docker / Coolify

A `Dockerfile` and `docker-compose.yml` are included for running `sndoc serve
--http` in a container (e.g. on [Coolify](https://coolify.io/)). The embedding
model is baked into the image at build time, so no HuggingFace access is
needed at runtime; build with `--build-arg SNDOC_MODEL_URL=…/embed-model-v1
--build-arg SNDOC_MODEL_NAME=embed-model-v1` (or the commented `args` in
`docker-compose.yml`) for the fine-tuned model. The image turns the
[query log](#query-log) on; it lives on the `/data` volume.

Local test:

```bash
SNDOC_HTTP_TOKEN=<a-long-random-secret> docker compose up --build
curl -i http://127.0.0.1:8080/mcp   # -> 401 once the server is up (token required)
```

On Coolify:

1. New Resource → deploy this repo (Dockerfile or Docker Compose build pack).
2. Set the `SNDOC_HTTP_TOKEN` environment variable (as a secret).
3. Add persistent storage mapped to `/data` — this holds the docs clone and
   search index; without it every redeploy re-clones the full
   ServiceNowDocs repo.
4. Set the container port to `8080`; Coolify's proxy handles the domain and
   TLS in front of it.
5. Give the healthcheck a generous start period — first boot clones the full
   docs repo and builds the index, which takes a few minutes.

Once up, the MCP endpoint is `https://<your-domain>/mcp`; clients send
`Authorization: Bearer <SNDOC_HTTP_TOKEN>` (same as the [Remote MCP over
HTTP](#remote-mcp-over-http) section above).

## Claude skill

`.claude/skills/sndoc/SKILL.md` is an auto-invoked skill that tells Claude to reach
for the `sndoc` CLI whenever a `docs.servicenow.com` URL appears or ServiceNow docs
are requested — so it works even without the MCP server configured. Install it
globally (available in every project):

```bash
cp -r .claude/skills/sndoc ~/.claude/skills/sndoc
```

On Windows:

```powershell
Copy-Item -Recurse .claude\skills\sndoc "$env:USERPROFILE\.claude\skills\sndoc"
```

The Windows installer (`sndoc-setup.exe`) can do this for you. Create
`~/.claude/skills/` first if it does not exist.

## Configuration (env vars)

| Var | Default | Notes |
| --- | --- | --- |
| `SNDOC_DATA_DIR` | platform data dir | Where the clone, index, and state live (also `--data-dir`) |
| `SNDOC_GIT_URL` | `https://github.com/ServiceNow/ServiceNowDocs.git` | Override the git remote (e.g. a mirror, or a local fixture for tests) |
| `SNDOC_EMBED_MODEL` | `minishlab/potion-retrieval-32M` | model2vec model (512-dim): a Hugging Face id, a local folder, or a folder URL such as the fine-tuned `https://github.com/3n3a/sndoc/releases/download/embed-model-v1` (downloaded once into `<data dir>/models/`). Changing it rebuilds the index on the next run |
| `SNDOC_QUERY_LOG` | off (`1` in Docker) | `1` records searches and fetches in `<data dir>/query-log.db` ([Query log](#query-log)) |
| `SNDOC_QUERY_LOG_RETENTION_DAYS` | unset (keep all) | Delete query-log events older than this many days |
| `SNDOC_FETCH_SOURCE` | `local` | `local` reads docs from the clone (offline-capable); `live` reads from `raw.githubusercontent.com`. Per-command override: `--live` |
| `SNDOC_HTTP_ADDR` | unset | Bind address for `sndoc serve --http` (also `--http`) |
| `SNDOC_HTTP_TOKEN` | unset | Required bearer token for the HTTP transport (also `--token`) |

## Development

```bash
cargo build
cargo test                     # offline test suite (no network; git_backend.rs
                                # exercises clone/fetch/update against a local
                                # file:// fixture repo, not the real mirror)
cargo run -- doctor            # verify sqlite-vec + FTS5 load
```

## Layout

```
src/main.rs                    — clap CLI (entry point: `sndoc`)
src/state.rs                   — lifecycle: clone, daily refresh, reindex-on-change
src/index.rs                   — build the search index (chunk → embed → SQLite)
src/mcp.rs                     — MCP server (rmcp): stdio and Streamable HTTP, shares the core
src/core/      search, fetch, repo, embed, chunk, index_store, models, format,
               http, constants — git (libgit2 via git2) + raw-fetch + hybrid index, no CLI/MCP deps
tests/git_backend.rs           — integration test: clone/fetch/update lifecycle vs. a fixture repo
examples/eval.rs               — retrieval-quality eval (R@k/MRR, parameter sweeps)
examples/eval-questions.tsv    — hand-written questions from real sndoc use, with answers
tools/train-vectors/           — embedding-model trainer (standalone crate, not in the CLI)
installer/installer.iss        — Windows installer (Inno Setup): PATH + skill + cache cleanup
.claude/skills/sndoc/SKILL.md  — auto-invoked Claude skill driving the CLI
.github/workflows/test.yml     — CI: cargo build + test
.github/workflows/release.yml  — CI: 3-platform cargo build + Windows installer on v* tags
```
