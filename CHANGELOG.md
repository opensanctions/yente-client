# Changelog

All notable changes to **yente-client** (the Python SDK) and **yente-cli**
(the command-line tool) are documented here.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- **SDK helpers:** `Algorithm.features` maps each scoring feature to a
  `FeatureDoc` (description, coefficient, source link);
  `yente_client.__version__`; `Entity.get(prop)` for a property's plain
  values; `entities.entity_class(name)`; and typed views of the bundled model
  (`schemas.schema_spec()`, `property_specs()`, `all_property_specs()`,
  `type_spec()`).
- **Bundled model updated to followthemoney v4.11.3.** New entity classes
  `Control` and `Territory`; `Risk` gains `authority`, `program`,
  `programId` and `programUrl`; `LegalEntity` gains `cikCode`; and the
  `Topic` enum gains `corp.clone` and `geo.risk`.
- **`Client.with_api_key()` / `AsyncClient.with_api_key()`** — get a client
  that sends a different API key over the same connections and ETag cache.
  Use it to serve many API keys, such as one per caller, from one connection
  pool.
- **OAuth2 login for `yente-mcp`.** With `YENTE_MCP_OAUTH_ISSUER` and
  `YENTE_MCP_PUBLIC_URL` set, the server serves the protected resource
  metadata, accepts only valid access tokens from the issuer, forwards them to
  the API, and answers all other requests with `401`.
- **`yente-mcp` advertises a title and description** ("Yente" and a one-line
  summary) for MCP clients to display. Override them with `YENTE_MCP_TITLE`
  and `YENTE_MCP_DESCRIPTION`.
- **Each `yente-mcp` record carries a `url`**: an entity's page on the
  OpenSanctions website. Match candidates, search results, profiles and
  relationship edges link to their own page. Description entries and
  statements link to the page of the entity they describe. Clients that cite
  only records with their own link, such as Harvey, can now cite each record.
  The field only appears when the server runs against the hosted
  OpenSanctions API.
- `py.typed` marker, which the `Typing :: Typed` classifier promises. Without
  it, mypy in downstream projects skips `yente_client`.

### Changed

- **`yente-mcp` no longer advertises the `openid` scope.** With OAuth2 set
  up, the protected resource metadata lists only `offline_access`. MCP
  clients then request no ID token, which the server never reads.

- **MCP server output redesigned for screening and research.** Response
  shapes change throughout:
  - `fetch_entity_by_id` returns a profile: the record plus previews of its
    sanctions, risk listings, positions and other relationships
    (`full=True` for the raw record). Prose moves to the new
    `fetch_entity_descriptions`, credited per source, official sources first.
  - `match_entity` shows the compared values behind each scoring feature,
    gains `cutoff`, and returns `near_misses` when nothing clears it. Its
    root names the `query_properties` sent, the schema's key properties the
    query lacked (`query_suggested_properties`), and the topics of every
    matching candidate (`match_topics`). Each scoring feature shows its
    signed `contribution` to the score, and features that didn't move it are
    listed with what they compared.
  - Every entity-bearing response decodes its codes in one `legend`, dated by
    `as_of` (the collection set by the new `YENTE_MCP_DATASET`).
  - Candidates, search results and relationship far ends are abridged refs.
    Every list carries `next`, the exact call for its next page; pages
    default to 10, at most 25.
  - `describe(kind, name)` replaces the `describe_*` tools; dataset and
    program lookups need a name and suggest close ones.
  - Results are sent as text only, the `ftm://` resources are removed, and
    the server instructions and tool descriptions are rewritten.
- **API errors include yente's field-level validation reasons** in
  `APIError.detail`. CLI "did you mean" hints share one format.
- **`schemas.property_matchable()` takes a `PropertySpec`** instead of a raw
  model dict.
- **The `yente-mcp` HTTP transport is stateless**, so more than one instance
  can serve it behind a load balancer.
- The MCP server sends all tool calls through one API client and one
  connection pool, whatever key the caller sends. It no longer keeps a client
  per API key. `yente_client.mcp.auth.client_for()` and `resolve_api_key()`
  are removed.
- **Clients no longer warn when built without an `api_key` against the hosted
  API.** The first call fails with `AuthenticationError` ("No API key
  provided."), which reports the same problem.
- **The `mcp` extra needs `fastmcp>=4.0`** (MCP SDK 2.x). The server uses
  the SDK 2.x field names for tool annotations and icons.
- **The missing-extra hints for `yente-cli` and `yente-mcp` show the `uvx`
  command first**, then the `pip install` command. The docs show `uvx` as
  the recommended way to run both tools.

### Fixed

- **`yente-mcp` without the `mcp` extra prints the install hint** in place of
  a raw `ModuleNotFoundError: No module named 'mcp'`.
- **MCP tools forward the caller's bearer token.** FastMCP leaves the
  `Authorization` header out of `get_http_headers()` unless it is asked for by
  name, so the tools always used the server's `OPENSANCTIONS_API_KEY` or no key.

## [0.2.0] - 2026-07-23

### Added

- **`Client.match_iter()` / `AsyncClient.match_iter()`** — stream `/match`
  calls over any iterable of `(key, entity)` pairs with bounded concurrency
  (`workers`, default 4). Results yield in completion order; input is pulled
  lazily so memory stays flat on large runs. `on_error="collect"` returns
  per-item failures in-band as the new **`MatchError`** dataclass instead of
  aborting the stream.

- **`cutoff` parameter** on `match()` / `match_iter()` — drop candidates
  scoring below the given value from the response entirely (server default
  0.50), complementing `threshold`, which only sets the `match` flag.

- **`yente-cli screen`** — batch-screen a CSV of entities against `/match`.
  Maps input columns to FtM properties (`-i col=prop`, `--schema-column`),
  runs concurrent queries (`--workers`, default 20), and writes one output
  row per candidate with all input columns passed through and `match_`-prefixed
  result columns (`--url`, `--explanation`, `-o prop=column` for candidate
  properties). Failed rows surface in a `match_error` column and exit code 5
  rather than aborting the run.

- **`schemas.describe_schema()` / `schema_index()` / `schema_properties()` /
  `property_matchable()` / `describe_type()` / `type_values()`** — a shared,
  condensed FtM model projection (schemata, properties, and value types) used by
  both `yente-cli ref` and the MCP `describe_schema`. Keeps the high-signal
  fields (descriptions, `extends`, `range`/`reverse`) and drops structural cruft
  (`label`/`plural`/flattened ancestor closure on schemata;
  `maxLength`/`qname`/`deprecated`/`format` on properties), and omits empty
  values. Boolean flags (`matchable`, `edge`) appear only when true, and
  `matchable` resolves the FtM type default. `describe_schema` splits its fields
  into `properties` (settable scalar attributes — the `match_entity` inputs) and
  `relations` (entity-typed edges as compact `{name, range, reverse}` — the
  `fetch_entity_relations` targets).

- **`Statement.origin`** — how a claim was produced (`"inferred"`, `"patch"`,
  …; unset for plain crawled data), previously dropped when parsing the
  `/statements` wire format.

- **`Client.programs()` / `AsyncClient.programs()`** — fetch the
  sanctions-program catalog (`Program` / `ProgramIssuer` / `ProgramsResponse`
  models), resolving the `programId` codes sanctioned entities carry into
  program title, issuer, policy summary, and measures. Served from the public
  artifact at `PROGRAMS_URL` (data.opensanctions.org), independent of
  `base_url`.

- **ETag revalidation** for `programs()` and `datasets()`: clients keep a
  per-URL `(etag, body)` pair and send `If-None-Match`, serving the held body
  on `304 Not Modified`. Transparent — servers without `ETag` support (yente's
  `/catalog` today, see opensanctions/yente#1202) get plain-fetch behavior.

- **`yente-cli programs [KEY]`** — list sanctions programs, or show one
  program's full metadata; `KEY` also resolves via program aliases.

- **Documentation site** published at
  [yenteclient.followthemoney.tech](https://yenteclient.followthemoney.tech/)
  (GitHub Pages, deployed from `main`), including a new MCP server page. The
  repository and package now carry the MIT license text (the metadata already
  declared MIT).

### Changed

- **Entity properties accept `None` as "unset"**: `Person(name="X",
  birthDate=None)` now validates, coerces to an empty list, and omits the
  property from the wire payload — so optional source fields (a CSV cell, a
  nullable database column) pass through without guards. Previously an
  explicit `None` raised a `ValidationError`.

- `yente-cli ref schemas` / `ref schema NAME` output is leaner (the projection
  above): the `abstract`/`required`/`deprecated` columns/fields are gone.

- **MCP server** (`yente-mcp`, `pip install 'yente-client[mcp]'`): exposes the
  matching surface to LLM agents over the Model Context Protocol as five
  entity tools (`match_entity`, `search_entities`, `fetch_entity_by_id`,
  `fetch_entity_relations`, `fetch_entity_statements`) plus `describe_*`
  lookup tools (`describe_schema`, `describe_topics`, `describe_countries`,
  `describe_dataset`, `describe_program`) and `ftm://` resources, built on
  `AsyncClient`. Every code in entity-bearing results resolves inline: topic
  and country labels from the bundled model, dataset and program titles as
  attached `dataset_titles` / `program_titles` legends (cached live lookups,
  failure-soft); matching algorithms are deliberately not exposed (server
  default applies). Runs over streamable-HTTP; auth is bearer-token pass-through (the
  token is the caller's OpenSanctions API key, forwarded downstream).
  Skeleton — the schema/model surface and response shaping are covered by
  tests; the network tools are not yet exercised end-to-end.

### Fixed

- **`yente-cli` help epilogs render as written**: Typer's rich help collapses
  single newlines in epilogs, which mangled every command's EXAMPLES /
  OUTPUT / EXIT CODES block into run-on paragraphs. The blocks now print
  verbatim, preserving indentation and alignment.

## [0.1.0] - 2026-06-07

First public release of the `yente-client` Python SDK and the `yente-cli`
command-line tool.

### Added

- **Python SDK** over the yente / OpenSanctions matching API, with parallel
  sync (`Client`) and async (`AsyncClient`) surfaces:
  `match()`, `search()`, `fetch()`, `adjacent()`, `datasets()`,
  `algorithms()`, `statements()`, `healthz()`, `readyz()`. A v2-flat
  response shape over the v1 wire (one HTTP call per `match()`).
  `statements()` is OpenSanctions-API only; yente instances raise a
  pointed `NotFoundError`.
- **Per-schema entity input classes** (`Person`, `Company`, `Vessel`, …),
  generated from a bundled followthemoney model snapshot, with camelCase
  fields matching the wire format. Bundled model: followthemoney v4.9.0.
- **`MatchFilters` / `SearchFilters`** for dataset / topic / schema /
  country narrowing.
- **Schema-level matchable enforcement**: `Client.match()` raises
  `ConfigurationError` client-side when the target schema isn't matchable,
  preempting the server-side 4xx.
- **Expanded `Dataset` metadata**: `summary`, `url`, `category`, `tags`,
  `entity_count`, `thing_count`, `updated_at`, `last_export`,
  `deprecated`/`deprecation`, plus nested `coverage` (`DataCoverage`) and
  `publisher` (`DataPublisher`) objects.
- **`YenteError` exception tree**: `ConfigurationError`, `APIError`
  (subtypes `Authentication`, `BadRequest`, `NotFound`, `RateLimit`,
  `Server`), and `TransportError`.
- **`yente-cli` command-line tool** (ships with the `yente-client[cli]`
  extra): `match`, `search`, `fetch`, `datasets [NAME]`, `statements`,
  `algorithms`, `status`, and the `ref` subcommands (`schemas`,
  `schema NAME`, `topics`, `countries`). Built for LLM-agent automation:
  workflow blocks, per-command worked examples, output-shape documentation,
  and fuzzy schema/property suggestions on typos. `ref schema NAME` surfaces
  each property's `matchable` flag (table column and `-f json` field) with a
  legend clarifying it's a matcher routing detail, not a "useful for
  matching" indicator — non-matchable properties (`firstName`, `weakAlias`,
  `gender`, …) are real scoring inputs. `datasets NAME` renders one
  dataset's full metadata, including only the fields a given dataset carries.
- **Documentation** under `python/docs/` (mkdocs + Material theme +
  mkdocstrings): tutorial, CLI overview, and auto-extracted API reference.
  Covers schema inheritance (e.g. `LegalEntity` spanning `Person`,
  `Organization`, `Company`, and `PublicBody` in a single call) and
  entity-reference graph traversal via statements.

[Unreleased]: https://github.com/opensanctions/yente-client/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/opensanctions/yente-client/releases/tag/v0.1.0
