# Developing `regionalatlas-cli`

Architecture, testing, and the specifics of the Regionalatlas Deutschland. Read this
before changing the client or CLI.

## What this is

A typed client + CLI over the **Regionalatlas Deutschland** of the Statistische Ämter
des Bundes und der Länder, part of the `*-cli` family. It follows the shared two-layer
blueprint (a dependency-free `client/` usable as a library, and a commander `cli/` over
it) with the family's two test seams.

## Commands

```bash
npm install
npm run build       # compiles every workspace (tsc -b) to its dist/
npm run typecheck   # tsc -b over every workspace, as build
npm test            # pretest builds, then `node --test` over each workspace's dist/test
npm run coverage    # the same tests in one run, with a coverage report
npm start -- --help # the locally built CLI (node apps/cli/dist/src/cli/index.js)
npm run bump -- <patch|minor|major>  # bump every published app, commit, tag vX.Y.Z
node --test apps/cli/dist/test/cli.test.js   # one file, after a build
```

CI (`ci.yml`) type-checks, builds and tests on Node 22/24/26, then packs each published app
(the CLI and the MCP server), checks the pack left nothing behind, installs it globally with the
registry out of reach and runs its bins; its `interop` job runs the MCP server against the
official client. `images.yml` builds, smoke-tests and scans both container images on every push
and weekly (see [Container image](#container-image)). `release.yml` (on a `v*` tag, made by `npm run bump`) has three jobs:
`pack` (read-only: verifies the tag against `apps/cli/package.json`, writes the changelog, runs
the tests and `npm pack --workspace apps/cli`, and records the files' sha256 as job outputs),
`sbom` (read-only: the CycloneDX tool from the lockfile-pinned `tools/sbom/`, installed with
`npm ci --ignore-scripts --prefix tools/sbom`, writes the two SBOMs scoped to the `apps/cli`
workspace) and `release` (the only job with `contents: write`: no checkout, no npm; it checks the
digests and runs `gh release create`). To update the SBOM tool, change its version in
`tools/sbom/package.json` and run `npm install --package-lock-only --ignore-scripts` there;
don't chain that install into an npm script (the `tools/docs/` rule). The release also carries
both image archives, their SBOMs, `SHA256SUMS` and signed provenance. `publish.yml` (dispatched
from the release tag) publishes the release's own files: both tarballs to npm via Trusted
Publishing, with provenance, and both images to ghcr.io, each checked first against the immutable
release and the provenance `release.yml` signed.

## Layout

The repository is an **npm workspace** with two folders: `apps/` holds the programs it
publishes, `packages/` the libraries they are built from.

```
package.json         # private workspace manifest: no version, never packed
apps/cli/            # @maschinenlesbar.org/regionalatlas-cli — the published package
  package.json       # its version, bin, files (no workspace package in dependencies)
  src/index.ts       # library entry: re-exports @maschinenlesbar.org/regionalatlas-client
  src/cli/           # the CLI (below)
  test/              # CLI tests and every conformance-*.test.ts
packages/client/     # @maschinenlesbar.org/regionalatlas-client — private, shipped inside the CLI's tarball
  src/               # the API client (below)
  test/              # tests that only touch the client, + the transport helpers and fixtures (recorded.ts: recorded answers)
apps/mcp/            # @maschinenlesbar.org/regionalatlas-mcp — the MCP server, released with the CLI
packages/log/        # the log records (text/jsonl), shared by both apps
tools/image/         # the container images of both apps (build, push, smoke, SBOM)
tools/interop/       # the built MCP server against the official MCP client (own lockfile)
tools/pack/          # prepack/postpack: ship the client (dist/node_modules) and commander in the tarball
tools/bump.mjs       # version bump + commit + tag of every published app (npm run bump)
tools/sbom/          # the CycloneDX SBOM tool, lockfile-pinned, for release.yml only
tsconfig.docs.json   # TypeDoc only: the package entry, with the client read from its sources
```

- **The client is its own package** so the MCP app shares it with the CLI. It is
  never published on its own: `apps/cli`'s `prepack` copies it into
  `apps/cli/dist/node_modules/`, where the CLI's imports find it, and the tarball ships it
  as plain files — so npm lists only commander (bundled) as a dependency, never the
  private client. `apps/cli/package.json` therefore doesn't name the client; prepack finds
  it through `apps/cli/tsconfig.json`'s project references. The library
  entry re-exports the client's `"."`, so `import { RegionalatlasClient } from
  "@maschinenlesbar.org/regionalatlas-cli"` is unchanged.
- **The client's exports:** `"."` is the public library surface (`src/index.ts`);
  `"./internal/*"` maps to any module (`…/regionalatlas-client/internal/engine`) for what
  the CLI needs beyond that; `"./test/*"` reaches the client's test helpers and fixtures
  from the CLI's tests (not bundled). Only `"."` is part of the library.
- **Dependencies point one way:** the app depends on the client, the client on nothing
  in the workspace.
- **The version lives in `apps/cli/package.json`** (and, the same, in `apps/mcp/package.json`).
  The root has none; a plain `npm version` at the root is refused. Release with
  `npm run bump -- <patch|minor|major>`, which bumps every published app together, commits (the
  bare version as the message) and tags `vX.Y.Z`.
- **TypeScript:** `tsconfig.base.json` holds the compiler options; every workspace has a
  `tsconfig.json` (`src/`) and a `tsconfig.test.json` (`test/`), and the root
  `tsconfig.json`/`tsconfig.test.json` reference them, built with `tsc -b`.

The client (`packages/client/src/`) and the CLI (`apps/cli/src/`):

```
packages/client/src/
    types.ts     # geo levels, catalogue types, ArcGIS query envelope, RegionRow
    query.ts     # dependency-free query-string builder
    validate.ts  # the library's input rules (Problem functions + assertValid)
    http.ts      # Transport interface + default node:http/https transport
    engine.ts    # URL building (data host + absolute catalogue URL), GET, retry, decode
    errors.ts    # RegionalatlasError / …ApiError / …NetworkError / …ValidationError / …ParseError
    levels.ts    # geo-level (typ) allowlist: friendly name/alias -> {1,2,3,5}
    catalog.ts   # services.json parsing/filtering + the indicator/year allowlist resolvers
    sql.ts       # builds the dynamicLayer SQL from ONLY validated pieces (the guard)
    client.ts    # RegionalatlasClient (themes / indicators / query) + row parsing/filtering; catalogMaxAgeMs, dataMaxAgeMs
    operations.ts # the skills' use cases: findIndicators / getIndicatorMap / compareRegions / listThemes
    index.ts     # the client's public surface (the library entry re-exports it)
apps/cli/src/cli/
    io.ts        # injectable I/O (CliDeps / CliIO), the logger and the clock — no env seam (no auth)
    log.ts       # the stderr log: records with ts, level, topic; --log-format text|jsonl
    shared.ts    # option parsers (--level, --year, --fields, http-url), global->engine mapping, render
    commands/regions.ts  # themes / indicators / query
    program.ts   # assembles the commander program
    run.ts       # parses argv -> exit code (no process.exit; testable)
    index.ts     # #! bin shim
```

## TWO upstream hosts (the repo-specific divergence)

Most siblings hit one host. The Regionalatlas needs **two**, and the client keeps them
apart:

### (A) Data — the ArcGIS `dynamicLayer` query

```
GET https://www.gis-idmz.nrw.de/arcgis/rest/services/stba/regionalatlas/MapServer/dynamicLayer/query
```

This is the engine's `baseUrl` (default `https://www.gis-idmz.nrw.de`). The query
params are `layer=<urlencoded JSON>`, `f=json`, `outFields=*`, `returnGeometry=false`,
`where=1=1`, `spatialRel=esriSpatialRelIntersects`. The `layer` JSON embeds a **raw SQL
join** in a `queryTable` data source:

```sql
SELECT * FROM verwaltungsgrenzen_gesamt
LEFT OUTER JOIN <TABLE> ON ags = ags2 and jahr = jahr2
WHERE typ = <TYP> AND jahr = <YEAR> AND (jahr2 = <YEAR> OR jahr2 IS NULL)
```

- `<TYP>` is the geo level integer (1 = Bundesländer, 2 = Regierungsbezirke,
  3 = Kreise/kreisfreie Städte, 5 = Gemeinden).
- `<YEAR>` is a 4-digit year. `<TABLE>` is the indicator table code.

The response is Esri JSON: `{fields:[…], features:[{attributes:{…}}]}`. Feature
attributes are `id, typ, ags, jahr, gen` (the region) plus `jahr2, ags2, gen2` (the
joined side — `gen2` is **leading-space padded**, so it is trimmed) plus the indicator
value fields (e.g. `ai0201`) and their `<field>v` variants.

A `<field>v` column is **not** a precision flag (this file said so until
2026-09-17, and the client dropped them on that basis): it is the year-on-year
**Veränderungsrate** of the matching field, a published value the catalogue names
and gives a unit for — percent, or **percentage points** for a share indicator.
Verified against Bremen `AI002-1-5`: `ai0208` 21.4 (2022) → 22.3 (2023) with
`ai0208v` = 0.9 PP. 12 such columns exist over 9 indicators, and for `AI013-1`,
`AI-N-10`, `AI-N-12`, `AI-S-03` and `AI002-4-5` they are half the indicator.
`parseRow` therefore keeps every non-join column.

**Special-value codes.** The upstream writes the table symbols as numbers above
2,000,000,000: `2222222222` nichts vorhanden, `5555555555` Wert geheim zu halten,
`6666666666` Aussage nicht sinnvoll, `7777777777` Wert nicht sicher genug, `8888888888`
Angabe fällt später an (codes and labels from the web app's `app/js/modulRendern.js`,
which also treats every value above 2,000,000,000 as such a class; checked 2026-09-26).
Seen live: `AI005` 1998 `ai0507` (no AfD yet) and `AI002-1-5` 2000 (`ai0202`, and the
`v` columns of the first year). `parseRow` turns `2222222222` into `0` — the Destatis
`-`, exactly zero (`SPECIAL_VALUE_FIGURES`, `specialValueFigure`; the user's decision of
2026-10-06, it was `null` up to 0.4.0) — and every other code into `null`, and records
the code's meaning in `RegionRow.missing` either way (`SPECIAL_VALUES`,
`specialValueReason`). The upstream also writes `2222222222` for a Veränderungsrate
without a previous year (2000), where 0 is no real rate; `missing` is how a caller tells
them apart. No catalogue column is a total that could reach the threshold.

**Columns the catalogue publishes no figure for.** The catalogue describes each value column
in a year by one entry of `years[year]`, in the order of `attributes` (live, one entry per
column for every indicator-year), with its own `geom_levels`; `parseIndicators` keeps them as
`Indicator.fieldLevels`. 34 indicator-years list a column with no figure at any level next to
columns with figures (`AI002-4-5` 2025 `ai0219`, the newest year; `AI017-1` 2000 `ai1702`;
`AIGG-02` 2009 `gsp131`; change rates after a gap in a series). The data host writes
`2222222222` in every region there, which read as exactly 0. `query` makes such a value (and a
null) no figure, with `missing: UNPUBLISHED_REASON` ("not published for this year …"); a real
figure the data host sends anyway is kept. The operations say so in a note, and
`compareRegions` answers `empty` for such a column with the years that have figures
(`columnPublished`).

### (B) Catalogue — the indicator list

```
GET https://regionalatlas.statistikportal.de/taskrunner/services.json
```

This is the engine's `catalogUrl` (fetched via `getJsonAbsolute`, a full URL, so it does
**not** disturb the data `baseUrl`). It is a JSON array of **21 themes**, each with
`children` indicators (**71 total** on 2026-09-26): `{code, title_short, title_long, timestamp,
years:{ "2020": […], … }}`. The SQL table name is derived from the code:
`code.toLowerCase().replace(/-/g,"_")` (`"AI002-1-5"` → `ai002_1_5`). An indicator's
available years are `Object.keys(child.years)`.

The catalogue is fetched once and cached per client instance (a `query` needs it to
resolve the indicator), or for `catalogMaxAgeMs`. Calls that need it while it downloads share
that one download (`listThemes` asks for the themes and the indicators at once); a waiter whose
shared download failed on the network downloads it once more on its own, so a cancelled call
that started it fails no other.

`parseIndicators` leaves out what the SQL guard would refuse later: an entry whose
code is not letters/digits joined by `-`/`_`, a year key that is not four digits
without a leading zero, and a value column whose name is not `[a-z0-9_]+` after the
`-` → `_` mapping. `themes` counts the same entries `indicators` lists, and the default
year comes from the valid year keys only. `sql.ts`'s asserts throw `RegionalatlasError`
(exit 1), not a bare `Error`.

## THE injection guard (repo-specific, security-critical)

The data query embeds **raw SQL** the server executes. To prevent SQL/query injection,
every value that enters the SQL is validated **before any SQL string is built**, and
no raw user text is ever interpolated:

1. **Indicator → catalogue allowlist** (`catalog.ts › resolveIndicator`). The user's
   indicator string is accepted only if it matches a catalogue entry — either the code
   form (`AI002-1-5`, case-insensitive) or the table form (`ai002_1_5`). If not found,
   a typed `RegionalatlasValidationError` is thrown **before** the SQL is built and no
   data request is made. The `<TABLE>` interpolated into SQL is **always** the matched
   `Indicator.table` (lowercase `[a-z0-9_]+`), never raw user text.
   The catalogue host is not trusted beyond the code shape: `parseIndicators` (and
   `parseThemes`, so every command agrees) refuses the whole catalogue with a
   `RegionalatlasParseError` (exit 1) naming the code(s) when a code's table is the
   boundary table `verwaltungsgrenzen_gesamt` (`BOUNDARY_TABLE`), or when two codes name
   the same table (`DUP-1` and `dup_1`: one would be unreachable, and which one a query
   got depended on the catalogue's order). Fail closed: no data request is made. The
   public catalogue has neither (71 codes, 71 tables on 2026-10-05).
2. **Level → typ** (`levels.ts › resolveLevel`). A friendly name/alias maps to one of
   the fixed integers `{1,2,3,5}`; an unknown level (or a non-string one) → typed usage
   error. The lookup goes through `normalizeInput` (trim, NFC; exported) and is
   case-insensitive, so a decomposed umlaut in `bundesländer` resolves; indicator codes
   and field names are normalised the same way. An omitted level is `DEFAULT_LEVEL` (`land`, exported from `levels.ts`), the
   library's default that `--level` shows as its own. Only the integer `typ` enters SQL.
   The allowlist is fixed, so `queryResult` checks the level **first**, before the
   catalogue request: an unknown indicator or a catalogue outage cannot hide a bad level.
   `--level` calls the same `resolveLevel` and reports its message as a usage error.
3. **Year** (`catalog.ts › resolveYear`). Omitted → the indicator's **latest** catalogue
   year (which the data host may not have loaded yet; the CLI then notes the empty result
   on stderr and names the previous year).
   Provided → must be an integer AND present in the indicator's catalogue years, else a
   typed error. Only the validated integer enters SQL. Then `assertLevelPublished`
   refuses a level whose catalogue `geom_levels` count is 0 for every column in that
   year (`years[year][i].geom_levels` = `[land, rb, kreis, gemeinde]` region counts): the
   data host would answer with a row per region, all `null` (live-checked 2026-09-26:
   `AI008-2` 2006 and `AI019-3-5` 2022 at `land`, 16 rows each, no figure). A year
   without usable `geom_levels` is not checked.
4. **`--region` / `--fields` never touch the request.** The client always requests
   `outFields=*` and does region filtering + field projection **client-side**
   (`filterByRegion`/`matchRegion`, `projectFields`). Region: numeric → exact `ags` match
   ignoring leading zeros, or else the row whose shorter key the input pads with zeros
   (`by: "ags-filled"`: `09162000` → the `09162` row of a kreisfreie Stadt at gemeinde,
   `11000` → Berlin's `11` at kreis; the official keys used to match nothing); else the rows whose whole name equals it (case-insensitive,
   NFC) when there are any — the substring hits are then reported as `others` — else every
   row whose name contains it. `queryResult` returns how it matched (`region.by`,
   `region.others`), and the CLI prints an `INFO` note when an exact name left rows out or when
   several rows matched (`regionNote`). A bare substring match used to put the wrong
   region first (`Sachsen` → Niedersachsen, `Gera` → Groß-Gerau, `Berlin` at gemeinde →
   Berlingen), and `jq '.[0]'` took it. Fields: keep only the
   named value fields (an unknown name is refused against the catalogue's field
   dictionary). A blank `region`, or a `fields` list without a non-blank name, is
   refused before any request instead of returning every row or every column.
5. **Defence in depth** (`sql.ts`). Right before interpolation, `buildSql` re-asserts
   the table matches `^[a-z0-9_]+$` and is not the boundary table, the typ is one of `{1,2,3,5}`, and the year is a
   4-digit integer — so a future refactor cannot route unvalidated text into SQL.

The tests prove: a bogus/injection-shaped indicator is rejected and **never reaches the
data transport**; an out-of-range or non-integer year is rejected; an unknown level is
rejected; and the built SQL contains only the allowlisted table plus the integer
typ/year (no `;`, `--`, or quotes).

## Library input validation

The library owns every rule about what a request may contain; the CLI only turns argv
into typed values and maps errors to exit codes. The rules are pure functions in
[`validate.ts`](packages/client/src/validate.ts): a `Problem` returns the reason a value is
invalid, or `undefined`, and `assertValid(name, value, problem)` turns a reason into a
`RegionalatlasValidationError` with the message `Invalid <name>: <reason>`. Client
methods check their input before any request (an async method rejects rather than
throwing synchronously), so a rejected input sends nothing. The CLI's commander parsers
call the same functions and report the reason as a usage error, and `run.ts` maps a
`RegionalatlasValidationError` raised in an action, or while the client is built, to
exit 2 (an `ERROR` record of `regionalatlas.cli`). `apps/cli/test/helpers.ts` has a `parity()` helper that drives one
input through `run()` and through the library on one recording mock transport.

What the library refuses with `RegionalatlasValidationError`, before any request:

- **Every value is canonicalised or refused** (D8 of the 2026-10-21 round; none is sent
  upstream, but each decides what the client matches). Free text — `indicators({ theme,
  search })` and `query`/`queryResult({ region })` — passes `textProblem`: refused when blank
  once trimmed or holding only invisible characters and combining marks (`isBlank`: `""`, a
  whitespace-only value, a lone zero-width space), with a lone surrogate, a control character
  other than TAB/LF/CR, or a format character other than ZWJ/ZWNJ (a zero-width space, a soft
  hyphen, a bidi control), which only made the filter match nothing; it is matched trimmed and
  in NFC. Tokens — the indicator code and every `fields` name — pass `tokenProblem` (no control
  or format character at all) and are used trimmed and in NFC (`normalizeToken`). `fields` is a
  list (`listProblem`, the CLI splits `--fields` with `splitList`): an empty or invisible item
  is refused, naming it (`item 2 of 3: …`), where blank entries next to real names used to be
  dropped. The refusal quotes the value visibly (`quoteValue`). A blank filter would otherwise
  be skipped and return the unfiltered set. A
  wrong-typed one is named as such: `Expected a string, got a number.` for `theme`/`search`,
  `Expected the region as a string (a name, or an AGS such as "09"), got a number.`
  (`regionProblem`), and for `fields` a string (`"ai0201,ai0202"`) is told to be split.
  `filterIndicators` and `filterByRegion` apply the same rule. The CLI's `--theme`,
  `--search`, `--region` and `--fields` parsers call the same functions.
- **The `indicators` year filter** (`yearProblem`, `normaliseYearFilter`): an integer
  1000..9999 or an unpadded 4-digit string (`YEAR_SHAPE`, the catalogue's year-key
  shape). `" 2020"`, `""`, `1.5`, `20` or `"02020"` would otherwise match nothing (a
  false empty list) or, for `""`, be skipped. `--year` uses the same rule for both
  commands.
- **Header values** (`headerValueProblem`, `assertHeaderValue` in engine.ts), checked
  when the client is built: `userAgent` and every `defaultHeaders` value must be
  non-blank, without C0 controls (tab allowed) or DEL, and within Latin-1; a
  `defaultHeaders` name must be an RFC 9110 token (`headerNameProblem`). Only an
  omitted `userAgent` selects the default. The CLI's `--user-agent` parser uses the same
  rule. As a last net, the default transport turns a header Node refuses into a
  `RegionalatlasNetworkError` (`Invalid request: …`) instead of a raw `TypeError`.
- **URLs** (`httpUrlProblem`, `baseUrlProblem`, `validateHttpUrl` in engine.ts), checked
  when the client is built: `baseUrl` and `catalogUrl` must be non-blank `http:`/`https:`
  URLs without surrounding or interior whitespace or control characters; `baseUrl` also
  without a query or fragment. Neither may hold a backslash (WHATWG ends an http(s) host at
  one, as at a `/`, while text-based code reads on: `https://u:pw@a.example\@b.example` was
  read as b.example by such code), and the scheme must be followed by exactly `//` and the host
  (`http:host`, `http:/host`, `http:///host` are refused: WHATWG repairs them silently, so the
  host requested was not the one typed). The engine requests the base URL as WHATWG parses it
  (host lower-cased, a default port dropped, the path percent-encoded where WHATWG does it), the
  reading every check makes; the catalogue URL, refused in those spellings too, is requested as
  given. `credentialsIn` reads a special scheme's userinfo after the slashes and backslashes
  WHATWG skips (`http:///u:pw@h`) and ends it at a backslash. Userinfo is allowed (sent as Basic auth, redacted in
  messages), but a `%` in it must start a valid escape (`%25` for a literal one): Node
  decodes it for the Basic-auth header and would fail only at request time. The CLI also redacts on output: `run.ts` (`redactionFor`, `withRedactedOutput`) takes the
  exact userinfo of every URL argument (`credentialsIn`, exported; a base URL is read as a URL however its scheme is typed,
`typedUrlCredentials`: missing, `alice:pw@host`, or mistyped, `http//alice:pw@host` with the
colon left out, whose userinfo is everything between the first slashes and the last `@`) and replaces it with `***`
  in everything it prints — commander's usage errors, which echo a rejected
  `--base-url`/`--catalog-url`, and its own messages — so a password with spaces,
  quotes, `#`, `?` or `/` is caught as well as an ordinary one. Only a URL with a scheme
  counts (a bare `a:b@c` is a search text, a region name or a User-Agent as often as a
  credential); it is found anywhere in an argument (`urlsWithin`: each `://` by indexOf, its scheme by
  walking back, at most 64 per argument, so a 1 MB argument costs one pass), not only at its start, since
  a filter is used trimmed and the notes and refusals quote it: a padded `" https://u:pw@h"`,
  one after a dash or inside a phrase, a password with a space, except as the value of `--base-url` or `--catalog-url` or in
  `REGIONALATLAS_BASE_URL`, where a `user:password@host` typed without its scheme is still
  read as a credential. Behind the exact strings, any other `scheme://user:pw@` in the text
  becomes `scheme://***@` (`redactUrlUserinfo`, in the client's `errors.ts`): one linear pass,
  each `://` by indexOf and its scheme by walking back, since it runs over everything printed
  on stdout once a run has a credential (a scheme regex tried at every word start was
  quadratic on host text such as `a.a.a.…`). The forms a server echoes
  a userinfo back in are replaced too (`echoedCredentialForms`, `redactSecrets`): the
  `Basic` value and the decoded `user:password` on stdout and stderr, the password alone
  (4 characters or more) on stderr only, since it may well occur in the data. A userinfo
  without a password (`TOKEN@host`, `TOKEN:@host`) is a token: its forms are the Basic value of
  `TOKEN:` (as Node sends it), `TOKEN:` and the token alone. `redactUrl` falls back to
  the same text-based cut for a value that doesn't parse as a URL. The library keeps
  them out of logged objects too: the engine holds the base URL and the client the
  catalogue URL in real `#private` fields, so `console.log(client)`, `util.inspect` and
  `JSON.stringify` don't show them, and the engine scrubs the userinfo of both (raw and
  percent-decoded, and the forms a server echoes it back in: the `Basic` value, the
  decoded `user:password`, the password alone from 4 characters, each also percent-encoded as a
  URL spells it, and the userinfo as WHATWG sends it, `p%22%C3%A4` for a typed `p"ä`) from error
  bodies, details, transport error text and the `cause` chain (`redact`, `scrubCause`). Decoded
  server text is scrubbed again before it is cleaned and cut, and a value the client quotes from
  a 2xx answer — the number error's value, field and region, a row's `unreadable value "…"`
  reason, the catalogue codes a refusal names, a Content-Type or charset a parse error quotes —
  is scrubbed before it is cut (`RequestEngine.quoteServerValue` for API code; `parseRow` takes
  the scrub as its last argument). Every error about an answer names the request,
  `GET <url>: …` with the URL redacted (D9 of the 2026-10-21 round): the answer is not valid
  JSON (naming a Content-Type that isn't JSON), an empty response body (a 204 too), an
  unsupported charset, a number that can't be represented exactly, an unexpected shape, a
  catalogue the client refuses. Whatever a custom transport
  throws reaches the caller as a `RegionalatlasNetworkError` (the original as `cause`).
  A bad value used to be accepted and fail later, after the catalogue request,
  as a `RegionalatlasNetworkError`. The engine keeps its per-request scheme check
  (`assertHttpScheme`) as defence in depth for absolute URLs. `--base-url` and
  `--catalog-url` use the same rules.
- **Plain `http:`** (`cleartextProblem(url, secrets?, urlName?)` in engine.ts, exported):
  one sentence when requests to `url` would travel unencrypted — `requests to <host> are
  sent unencrypted (http:, not https:)`, or naming what travels with them (`the base
  URL's credentials`, `the catalogue URL's token`) — and `undefined` for `https:`, an
  unparseable URL and loopback hosts. `<host>` is `url.host`, never the userinfo. The
  CLI's `action()` wrapper logs the sentence as a `WARN` record of `regionalatlas.http` before the client is
  built, once per URL the command contacts: the catalogue URL always, the base URL only
  for `query` (`themes`/`indicators` never reach the data host). Help, version and usage
  errors never warn; stdout and the exit code are unchanged. The library never warns.
- **`?token=` in the catalogue URL** is a credential: in ArcGIS a `token` query
  parameter is the access token `generateToken` issues for a secured service, and OAuth 2
  sends `access_token` the same way (RFC 6750) — `SECRET_QUERY_PARAMETERS`. The public
  `services.json` takes none; a mirror behind a token login may. `redactUrl` shows the
  value as `token=***` (alongside the `***@` userinfo), the engine adds the value (raw,
  decoded, and cleaned as `sanitizeServerText` leaves an echo of it, the detail being
  redacted again after cleaning) to what `redact`/`scrubCause` scrub from bodies, details,
  transport text and causes, and `withRedactedOutput` redacts it from CLI output (`queryTokensIn`,
  `redactQueryTokens`; a known value is replaced whole in its `token=` or `access_token=` form
  first, so a token with an inner space, sent percent-encoded and echoed decoded, never keeps
  its later words (the pattern ends a value at a space); a bare value under six characters only
  in that form, with or without the `?`/`&` a server's echo may drop; a value already
  redacted keeps what follows it, so the CLI's second pass over the library's `…?token=***: boom`
  no longer eats the `:`). On stdout a
  bare value is replaced only as a whole JSON string value (`redactWholeJsonValues`, one linear
  pass without a regex, so a string of 10 M characters prints), never
  inside other text, as `-o` writes it. It
  never crosses origins: only the catalogue request carries it, the base URL takes no
  query, and no redirect is followed.
- **`REGIONALATLAS_BASE_URL`** (`program.ts`): the CLI reads it through the injectable
  `CliDeps.env` (`process.env` in `defaultDeps`) as the default of `--base-url` — flag >
  variable > built-in default, an empty variable counts as unset. Commander doesn't run
  value parsers on defaults, so a `preAction` hook checks it with `parseBaseUrl` before
  any command runs and fails as a usage error naming the variable, never its value, with
  no help after it; the `help` command skips the check (P19). `redactionFor` adds
  the variable's userinfo to its secrets, and `--help` shows the default redacted. The
  library has no environment lookup: a library caller passes `baseUrl`.

## ArcGIS specifics

- **Logical errors are HTTP 200 with `{"error":{code,message,details}}`** (verified
  live — a malformed query returns HTTP 200, not a 4xx). The client **sniffs for a
  top-level `error` key in the 2xx body** and throws `RegionalatlasApiError`
  (`arcgisCode` set) — it does not rely on the HTTP status alone. Any truthy `error`
  counts (a proxy's bare `"Token Required"` or `true` too); `describeArcGisError` joins
  message and details without repeats, for the 200 envelope and non-2xx replies alike.
  A body that is not a JSON object, or has no `features` array, is a
  `RegionalatlasParseError` (`GET <url>: unexpected response shape: expected …`), not
  an empty result; so is a feature without its region key `ags` (missing, renamed, in upper
  case), which read as regions keyed `""` and a renamed key as a value column. The `error.message`
  is run through `sanitizeServerText` before it can reach stderr: it reads at most the first
  16 384 characters, drops whole escape sequences (a CSI, an OSC or other control string up to
  its terminator, which ends at ESC or another introducer, so an unterminated run of them is
  cleaned in linear time), then the remaining C0/C1 controls, DEL and every Unicode format
  character (bidi controls, zero-width characters, a soft hyphen), and folds whitespace to one
  line, each step one regex replace (one `+=` per character exhausted a small heap on a 16 MB
  error message). `describeArcGisError` reads the `details` only until the joined text is past
  the cut, so an envelope of a million details costs no more than one; the joined message and
  details are then cut at 500 characters (`cutForMessage`), as for an HTTP error's detail. Each
  part is scrubbed of the URLs' credentials before it is cleaned, joined and cut
  (`describeArcGisError`'s `scrub`), so neither cut splits a password into a prefix no exact
  string matches. `body` keeps the whole answer, as sent and scrubbed (the decoded text,
  `getJsonAnswer`; rebuilt with `JSON.stringify` it overflowed the stack on Node 22 and 24 for
  `details` nested 10,000 deep, a bare `RangeError` instead of the ArcGIS error), unless a
  credential hides behind a JSON escape in it (`\u002d`, `\"`): then it is the decoded JSON
  written again, scrubbed in that spelling (`RequestEngine.scrubBody`, the same for an HTTP
  error's body), or `""` when it is nested too deeply to write again. The catalogue is a second trust
  domain (`--catalog-url`), so its texts (titles, units, theme names) are cleaned the
  same way when parsed (`cleanServerText`) — they appear in error messages such as the list of
  `Available:` columns — but whole, as they are data on stdout too. The answers the engine
  rewrites (a lone surrogate repaired, a declared big integer quoted) are put together in a
  `TextBuilder` (errors.ts: pieces joined in batches), as is the redaction of stdout, so memory
  follows the text, not the number of pieces. As a last net, run.ts strips C0 (except tab/newline), DEL and
  C1 from everything written to stderr, which covers arguments quoted back as typed.
- **Charset:** a JSON body (data and catalogue) is decoded by the charset its
  Content-Type names, UTF-8 when it names none (`decodeBody`, `TextDecoder`): a Latin-1
  reply from a mirror reads correctly, a BOM is dropped, and an unknown charset label is a
  `RegionalatlasParseError`. Both live hosts send UTF-8. Text is never changed silently
  (D2 of the 2026-10-21 round): bytes not valid in the charset, and a lone surrogate written
  as a JSON escape (`\ud800`, which jq refuses, and the whole output with it), become U+FFFD
  (`wellFormedEscapes`), and the engine option `onWarning` is told how many, naming the
  request; the CLI logs it as a `WARN` record of `regionalatlas.api`. One bad character never
  sinks a whole answer. A body too large to be one string (512 MB and more, with
  `--max-response-bytes 0`) is a `RegionalatlasParseError`, `GET <url>: the answer is too large
  to read as text (N bytes; …)`, never V8's plain Error; an error status with such a body keeps
  its `RegionalatlasApiError`, without the body.
- **Printed JSON is terminal-safe** (`escapeControlChars` in `apps/cli/src/cli/shared.ts`):
  `JSON.stringify` escapes C0 but leaves DEL, C1 (U+0080–U+009F) and the bidi controls
  (`isBidiControl`) raw, and a terminal acts on them, so they go out as `\uXXXX` escapes;
  the JSON stays equivalent. The output is measured first (each such character becomes six):
  past V8's longest string it is an `OutputError`, "too large to print (N characters once its
  control characters are escaped)"; otherwise it is built in 64 Ki chunks, joined once (one
  `+=` per character made a rope of 100 M pieces on an answer of DEL characters and crashed).
- **Numbers are exact or an error** (`scanNumbers` in engine.ts, both hosts): a 2xx
  JSON body with a number `JSON.parse` can't carry exactly is a `RegionalatlasParseError`
  (`GET <data or catalogue URL>: the number <N> cannot be represented
  exactly.`, exit 1), never a changed value: out of a double's range (`1e400`), past 2^53 when
  the double prints as another number than the one written (`12345678901234567890` prints as
  `…7000`), non-zero and too small (`1e-400` → 0), or a subnormal (below
  2.2250738585072014e-308) that prints as another number (`3e-324` → `5e-324`; `5e-324` and
  `1e-310` print as written and pass). Past 2^53 the check compares the number
  as printed (`String(value)`) with the number as written, so a double a server wrote in its
  shortest form passes: ArcGIS sentinels such as `1.7976931348623157E308` and `1E23` read back
  as written. Below 2^53 a decimal fraction keeps a double's precision. One linear pass that
  skips strings, before `JSON.parse`; the engine option `bigIntegerKeys` (a set of member
  names, none declared here: every figure is a double) would deliver a declared member's
  number as its exact literal, a JSON string, whatever its size. The special-value codes
  (`2222222222`, …) are far below 2^53 and pass; `parseRow` then treats them as before.
  A value sent as a decimal *string* is read with the same check (`toValue` in client.ts,
  through the engine's `exactAtTheEdges`), cell by cell: `parseRow` makes
  `"12345678901234567890"`, a string of 400 digits or a non-zero `"0.000…1"` that rounds to 0
  no figure (`null`) with the reason `unreadable value "…" (a number a double can't carry
  exactly)`, where `Number()` used to round, overflow to `null` or zero silently. (Up to this
  release it failed the whole answer: one such cell blocked a level of 11,000 Gemeinden; a
  JSON number literal in the answer still does, by the engine's rule.) A decimal string may carry an exponent (`"1e3"`, `"1.0E-5"`), as JSON's number
  grammar allows. Any other value (`"1,5"`, `" 12"`, `"0x10"`, `""`, `true`, `[]`) becomes
  `null` with a `missing` reason, `unreadable value "1,5" (not a number)` (a text quoted and
  cut at 60, another type only named), where it used to become `null` silently, like "no
  figure here".
- **Error messages shorten the URL**: `shortenUrl` replaces every query-parameter value
  longer than 60 characters with `…` (in practice the `layer` parameter, ~750 characters
  of encoded SQL), so the reason is not buried at the end of an 800-character line.
  `RegionalatlasApiError.url` keeps the full URL.
- **`exceededTransferLimit`**: the MapServer stops at its `maxRecordCount` (2,000,000 on
  2026-09-26, so no real query reaches it today) and says so only in this flag.
  `queryResult()` passes it on (`=== true` only), and the CLI prints a `WARN` record on
  stderr with the rows it got; `query()` returns the rows alone.
- The data query uses `spatialReference.wkid = 25832` (ETRS89 / UTM 32N) in the layer,
  and `returnGeometry=false` (we only need attributes).

## Testing

`node --test` on each workspace's `dist/test/`. No network in the suite — a mock `Transport`
routes by host (catalogue vs data).

The client's tests are in `packages/client/test/` (`catalog`, `sql`, `levels`, `client`,
`engine`, `http`, `query`, `types`), with the transport helpers (`helpers.ts`, which
`apps/cli/test/helpers.ts` re-exports next to the CLI's own helpers) and the canned
catalogue and data (`fixtures.ts`); everything that drives the CLI is in `apps/cli/test/`.
Coverage highlights:

- `catalog.test.ts` — table derivation, theme/indicator parsing, the three filters, and
  the indicator/year allowlist resolvers (accept code & table forms; reject bogus).
- `sql.test.ts` — the exact SQL string, that it contains only the allowlisted table +
  integer typ/year, and the defence-in-depth asserts (bad table/typ/year rejected).
- `levels.test.ts` — the friendly-name → typ mapping and unknown-level rejection.
- `client.test.ts` — the guard end-to-end (bogus indicator/level/year never reaches the
  data host), row parsing (trim `gen2`, keep `<field>v`, strict value coercion), the
  malformed-feature guards, client-side region/field, and
  the ArcGIS-error-in-200-body → typed error mapping (incl. control-char stripping).
- `region.test.ts` — `--region` matching (`matchRegion`): an exact name over substring hits,
  ambiguous names, the zero-padded official keys of filled-in rows, and the CLI's notes.
- `cli.test.ts` — the three commands, `--level`/`--year` parse-time validation, the
  guard exit codes, and the hardening guards (control-char UA, empty/non-http URL,
  bounded retries, option-shaped filter values).
- `types.test.ts` — every optional field of the exported option types (`EngineOptions`,
  `RegionalatlasClientOptions`, `IndicatorFilter`, `QueryOptions`) is `?: T | undefined`, as the
  runtime treats `undefined` as omitted: it compiles a consumer file with
  `exactOptionalPropertyTypes` against the built declarations (`new RegionalatlasClient({
  baseUrl: process.env.REGIONALATLAS_BASE_URL })`; starts `tsc`, 30 s), and checks that every
  option given as `undefined` means its default.
- `engine.test.ts` — URL building for both hosts, the retry ladder incl. `Retry-After`,
  the scheme guard, and JSON decoding/error mapping.
- `output.test.ts` — `renderJson`: an answer nested too deeply to pretty-print is an
  `ERROR` of `regionalatlas.output` suggesting `--compact` only where it prints, one too large
  is called too large, and which stringify path
  `--compact` takes (`JSON.stringify` mocked, the path pinned).
- `output-errors.test.ts` — `handleOutputErrors`: EPIPE and ENOTCONN (a socket stdout
  whose reader has gone) on stdout exit 0, on stderr they are ignored, any other stdout
  error is a record; `stderrAfterStdout`: a record held behind stdout's backlog.
- `log.test.ts` — the record helpers of `apps/cli/src/cli/log.ts` on their own
  (`escapeForRecord`, `formatLogRecord`); the CLI-level checks are P23's.
- `validate.test.ts` — the input rules, `assertValid`, and how `run()` reports a
  `RegionalatlasValidationError`.
- `parity.test.ts` — the same input through the CLI and the library (`parity()`): both
  reject without a request, or both send the identical requests.
- `conformance-p*.test.ts` — the workspace's shared conformance checks from the
  2026-10-05 review (P1 credential redaction in CLI output, P2 in library objects, P4
  base-URL validation, P5 transport contract, P6 retry policy, P7 pipes and exit codes,
  P8/P9/P13 charset, body shape and error classes, P20 the stderr warning for a plain-`http:`
  URL, P21 README links only to files the npm package ships — others by their GitHub URL,
  P23 the stderr log: records with timestamp, level and topic, `--log-format text|jsonl`,
  P24 an input corpus through every text filter and path id — empty here, as no filter or id
  is sent, P25 a response corpus: a number a double can't carry exactly is a parse error,
  one it carries prints as the same value, an empty answer is an error; P26 output
  integrity: stdout redirected to a file and cut short (`ulimit -f`) exits 1 with an ERROR of
  `regionalatlas.output` — its `-o` cases are skipped (`HAS_OUTPUT_OPTION = false`); P27 big and odd answers: DEL characters printed escaped
  within a small heap or refused as too large, an answer in two million one-byte chunks read
  within a 256 MB heap (the default transport joins small chunks as they arrive, at most 1024
  of them or 64 KiB unjoined), a lone surrogate or invalid bytes replaced with
  U+FFFD and a WARN — its flat-array case is skipped, as a query prints rows, and its mocks
  answer the catalogue too, through the adapter's `hostArgv`, `answerFor` and `rawAnswerFor`;
  P28 hostile error answers: a number with a long run of zeros and an unterminated run of
  control-string introducers checked in linear time, a 16 MB error message and millions of lone
  surrogates within a small heap, the URLs' credentials scrubbed from decoded error text, a quoted
  2xx value and a redirect's Location — its adapter's `Client` answers the catalogue from the
  fixture, and its bin mock the catalogue first (`hostArgv`, `answerFor`); P29 base-URL
  credentials: a token userinfo scrubbed, a backslash or a repaired scheme refused, requests to
  the parsed host, linear stdout redaction, glued URLs; P30 output links — all skipped, as there
  is no `-o` (`HAS_OUTPUT_OPTION = false`); P31 the release pipeline: the SBOM tool locked in
  `tools/sbom/`, one writing job that runs only `gh` on checked digests, every action pinned);
  copied across the `*-cli` repos, only
  the adapter block at the top differs. `catalog-url-redaction.test.ts` repeats P1, P2
  and P4 for the second URL, `--catalog-url`.

## Conventions to keep

- **Zero runtime HTTP deps**; strict TS + ESM; passes on Node 22/24/26 (`engines` `>=22.12`, commander 15's floor; CI runs 22, 24 and 26).
- **Exit codes** (`run.ts`): help/version → 0; usage/validation → 2; 404 → 4;
  network → 6; other → 1. The bin shim installs `handleOutputErrors()` (io.ts) before
  `run()`: an EPIPE on stdout (a reader that stops early, `| head`) exits 0 quietly, an
  EPIPE on stderr is ignored so the run's own code stands, and any other stdout error
  is an ERROR record of `regionalatlas.output` (`Could not write to stdout: …`) and exits 1.
  When stdout is a regular file (`> out.json`), `defaultIO.out` writes every byte itself
  (`stdoutWriter`, a `writeSync` loop): Node's stream ignored a short count, so a file-size
  limit or a full disk cut the output short with exit 0; a failure (EFBIG, ENOSPC) now reaches
  that handler. **Redirects are NOT followed** (a 3xx surfaces as an error,
  `HTTP 301 for GET <url>: redirect to <target> not followed`, the `Location` scrubbed of the
  URLs' credentials as sent (before resolving percent-encodes what is left of them anew), resolved,
  redacted and kept as `RegionalatlasApiError.location`, with an INFO record naming the option to change;
  from the data host that means a base-URL misconfiguration → usage, exit 2; from the catalogue
  a moved catalogue, the host's change even with the default URL → exit 1 (`download`)).
- **Retry/backoff:** `429`/`503` and reset connections are retried up to `maxRetries`
  (default 2); a refused connection, a DNS failure and a timeout are not. Each retry waits
  the linear backoff (`retryDelayMs × attempt`, 200 ms, 400 ms, …) at least — a
  `Retry-After: 0` or a date in the past never makes a zero-delay burst. A 429/503 retry honours
  a longer `Retry-After` header in either documented form — delta-seconds (digits only) or an
  HTTP-date in IMF-fixdate form (`Sat, 26 Sep 2026 10:00:00 GMT`) — up to 30 s
  (`MAX_RETRY_AFTER_MS`, as long as the MCP server's limiter pauses a host). A longer one is not
  retried: the error comes at once and says the server asked to retry after N s, longer than
  this client waits, so retrying sooner won't help; a server-set `Retry-After: 86400` cannot
  park the CLI for a day. A missing or malformed
  header (`1.5`, `-5`, any other date format) falls back to linear backoff
  (`retryDelayMs × attempt`); `parseRetryAfter` never hands it to a bare `Date.parse`,
  which reads `"1.5"` as a date in 2001 and so retried at once. When the retries run out,
  the final error says so: `HTTP 503 for GET … (retried 2 times)` (a
  `RegionalatlasApiError` with `retries: 2`), or `GET <url> failed: socket hang up (retried 2
  times)` for a reset connection (`retriedSuffix`, exported). An error that was never retried has no
  suffix and `retries: 0`.
  Each retry is announced: the engine option `onRetry(event: RetryEvent)` (exported type:
  `{ retry` (1-based), `maxRetries`, `delayMs`, `status?` (absent for a reset), `url` (userinfo
  and a catalogue token redacted) `}`) is called once per retry right before the sleep, never
  when there is none, and a throw in it is swallowed. The CLI's `action()` sets it to log one
  `WARN` record of `regionalatlas.http`, `HTTP 503 from <host>: retry 1 of 3 in 2 s`
  (`retryMessage`; host only, whole seconds, ms under 1 s). Tests: `packages/client/test/engine.test.ts`,
  `apps/cli/test/retry-log.test.ts`.
- **Custom transports:** the engine enforces `timeoutMs` itself for every transport — the
  request carries an `AbortSignal` (`HttpRequest.signal`) that fires at the deadline, with
  the timeout error as its reason, and the call rejects then with a `RegionalatlasNetworkError`
  whether the transport stops or not (the built-in transport stops on that signal with its
  reason, and on a signal another caller aborted, as the MCP server's limiter adds a tool
  call's deadline and cancellation, with "Request aborted by its caller before it finished":
  never a deadline that didn't pass) — and checks the size of the body it gets back against `maxResponseBytes`
  (`sizeLimitMessage` names both the option and `--max-response-bytes`). The error is a
  `RegionalatlasSizeLimitError` (a `RegionalatlasNetworkError`) whose `download` says
  which one was too big, `"catalogue"` or `"data"`, so the CLI's hint fits: raise the cap
  for the catalogue, a coarser `--level` or a higher cap for a data reply. A transport may
  return the body as a Buffer, any `ArrayBuffer` view (fetch's `Uint8Array`, from any
  realm) or an `ArrayBuffer`, and the headers as a plain record in any case, a `Headers`
  object or a `Map` (`plainHeaders`; `Retry-After` is read either way). Whatever it throws
  becomes a `RegionalatlasNetworkError`, and a malformed response (no status, NaN) too; a
  reset reported as Node's `ECONNRESET`/`EPIPE`/`ECONNABORTED` or undici's
  `UND_ERR_SOCKET` anywhere in the `cause` chain is retried like a 503 (linear backoff).
- **A network error names the request:** a timeout (the transport's or the engine's
  deadline), the size cap, a refused connection, a DNS failure, a reset and a malformed
  transport response all read `GET <url> failed: <reason>` (`failedPrefix`: userinfo and a
  catalogue `token` redacted, a long `layer` value shortened to `…` as in an HTTP error),
  with the original as the `cause`, so a library caller making several calls, and the
  CLI's ERROR record of `regionalatlas.http`, can tell the catalogue from a data query. A
  size-cap error stays a `RegionalatlasSizeLimitError` with `limit` and `download`.
- **Unknown option keys are refused** (`assertKnownKeys`): `query`/`queryResult` take
  `indicator`, `level`, `year`, `region`, `fields` (`QUERY_OPTION_KEYS`), `indicators`
  takes `theme`, `year`, `search` (`INDICATOR_FILTER_KEYS`). Any other own key —
  `serach`, `levle`, `__proto__` from JSON — is a `RegionalatlasValidationError` with a
  "did you mean", before any request; it used to be ignored, so the call answered with the
  whole catalogue or the default level. These filters work on the client, so nothing
  would be sent for an unknown key and there is no `allowUnknownFilters` opt-out. The CLI
  makes a single-value option given twice a usage error (`forbidRepeatedOptions`);
  `--fields` collects.
- **Wrong-typed input is a validation error, before any request:** `query(null)`,
  `{ indicator: 2020 }`, `{ year: "2020" }`, `indicators(null)`, a non-function
  `transport`/`sleep`, a non-object `defaultHeaders` or options object all throw
  `RegionalatlasValidationError` (`assertIndicatorInput`, `assertYearInput`,
  `assertIndicatorFilter`), never a raw `TypeError`; `null` options count as none. Echoed
  values and server text in messages are cut at 500 characters (`cutForMessage`,
  `MAX_MESSAGE_VALUE_LENGTH`, exported), never inside a surrogate pair (`cutText`), so the
  message stays well-formed; a string option value is quoted. A value typed by the user is
  quoted visibly (`quoteValue`, D10 of the 2026-10-21 round): every format character (a zero-width
  space, a word joiner, a soft hyphen, a bidi control), DEL, C1 and U+2028/U+2029 escaped as
  `\uXXXX`, cut at 500 with the `…` after the closing quote (`"AAAA"…`) — the unknown indicator,
  level, field and option key, the dash guard, the `--region`/`--theme`/`--search` notes; and
  commander's own echo of a rejected value has its format characters escaped too
  (`escapeFormatChars` in run.ts). A message that lists
  catalogue columns, unknown `--fields` names or catalogue years shows at most
  `MAX_LISTED_ITEMS` (40, exported) and counts the rest (`… (N more)`), each column code
  and title cut at 60 characters; the CLI's region notes cut each region they name, the
  `--region`, `--theme` and `--search` they quote at 500.
- **Engine options are checked** (`intOption` in engine.ts): `timeoutMs` 0..2^31−1,
  `maxRetries` 0..`MAX_RETRIES` (10, shared with `--max-retries`), `retryDelayMs`
  0..30 000, `maxResponseBytes` 0..`Number.MAX_SAFE_INTEGER`; anything else (negative,
  fractional, NaN, Infinity) throws `RegionalatlasValidationError`
  (`Invalid option <name>: expected an integer from 0 to <max>, got <v>.`) instead of
  silently disabling the timeout or the size cap.
- **Scaffold origin:** scaffolded from `ladesaeulenregister-cli` (ArcGIS, keyless,
  query.ts); rewritten for the two-host split, the catalogue allowlist, and the
  dynamicLayer SQL guard.

## MCP server (apps/mcp)

`apps/mcp` is the second published app, `@maschinenlesbar.org/regionalatlas-mcp` (bin
`regionalatlas-mcp`), released in lockstep with the CLI: `npm run bump` bumps every published app
under `apps/` together, one version, one tag. Its npm README is the root `MCP.md` (prepack packs
`<APP>.md` for an app that has one).

**Two hosts, one `--base-url`.** Every tool reads the catalogue first (on
regionalatlas.statistikportal.de), and the data tools then the ArcGIS query (on
www.gis-idmz.nrw.de). The server's `--base-url` (the kit's one option) names a mirror of both:
`api.ts`'s `Client` passes it as `baseUrl` and `<base>/taskrunner/services.json` as `catalogUrl`.
Without it each host is its default. `apiBase` is the catalogue's host (or the mirror), so a
result's `source` is the catalogue's URL for `findIndicators` and `listThemes` and the data
query's URL (absolute) for `getIndicatorMap` and `compareRegions`. The CLI's
`REGIONALATLAS_BASE_URL` is not read: the kit's config takes no environment variable, as
autobahn-cli's and ckan-cli's servers don't; an MCP client sets `--base-url` in the server's
arguments. A server runs for weeks, so `api.ts` gives the client `catalogMaxAgeMs` (six hours):
a year or an indicator the offices add reaches it without a restart. It also gives it
`dataMaxAgeMs` (ten minutes; the client keeps the last `MAX_KEPT_ANSWERS`, three): each page of
a Gemeinde map (11,000 rows, 4 MB live) asked the data host for the whole level again, 30 pages
for one column and 249 for all eleven.

**The SQL guard holds for every tool input.** `indicator` is resolved against the catalogue
before any data request (a text that is no code is answered with the indicators it matches),
`level` is one of the four names (an enum in the schema, then `resolveLevel`), `year` an integer
the catalogue lists for the indicator (the schema's range, then `target()`), and the client
re-checks all three before `sql.ts` builds the query. `fields`, `field` and `regions` are matched
in the rows the data host returned, never sent; `fields` and `field` are also pattern-checked
(`^[A-Za-z0-9_-]+$`). `packages/client/test/operations.test.ts` and `apps/mcp/test/tools.test.ts`
try injections through each of them and check the SQL sent is built of the catalogue's pieces only.

| Module | Role |
|---|---|
| `packages/client/src/operations.ts` | The skills' use cases as library functions, with their traps built in. `findIndicators`: a code (or table form) names its indicator alone, with `levelsByYear` (a theme, year or level given with it still applies: one it fails is `empty`, saying what it has); any other search is matched (folded: case, NFC, ä/ö/ü/ß spelled out) in the code and titles, then in the value columns (`matchedFields`), filtered by theme, year and a level with figures in some year (with a year, in that year), paged; every indicator with its years, levels, `emptyYears` and field dictionary; none is `empty` with what to try. `getIndicatorMap`: `target()` resolves indicator, level and year from the catalogue (a text that is no code `ambiguous` with candidates; a year not offered, a level without figures that year, an unknown value column `empty` with what there is) before any data request; a year left out is the newest with figures at the level, and the one before when the data host has no rows for it yet, or only rows without any figure (the boundary table's rows the join answers for a year the indicator's table lacks; two requests at most, with a note); rows sorted by key, projected to `fields` (a value column the catalogue doesn't name left out, with a note, when it names any), paged; `coverage` per column (with and without a figure, the special values met); a change rate (`…v`) that is "nichts vorhanden" in the indicator's first year becomes null ("no previous year"); notes on a level that fills in with coarser units. `compareRegions`: the field required when the indicator has several (else `ambiguous` with the columns); the level fetched once, regions matched with the client's `matchRegion` (key, padded key, exact name with `alsoNamed`, else part of a name): one match is ranked (1 = highest, ties share) with `vsMean` and its `longName` (an exact name that is a Landkreis while a city's name contains it, Offenbach, is `ambiguous` instead), several are `ambiguousRegions` with candidates, none `notFound`; `levelStats` (mean, median, lowest, highest, with and without figure); without regions the highest and lowest `top`. `listThemes`: the themes with their indicators. Public API of both packages. |
| `packages/log` | The log records (text/jsonl), shared by both apps; `createLogger({ program })`. |
| `src/mcp/tools.ts` | This repo's: the four tools (flat input schemas with limits, no root combinators; one object output schema each; descriptions under 2000 characters), the instructions, the licence (dl-de/by-2-0 with the attribution text DATA_LICENSE.md gives), the hints the server's messages give; getIndicatorMap keeps `fields` whole under the size cap (`keepWhole`: the dictionary the rows' value keys are read with), so its rows give way first and a map that can't fit with it whole is the size error. |
| `src/mcp/api.ts` | This repo's: how the kit reaches the client (`Client`: `RegionalatlasClient` with one base for both hosts and the catalogue's maximum age; `RegionalatlasError` as `ClientError`, `RegionalatlasNetworkError` as `NetworkError`; `sizeLimitMessage` matching both forms of the client's size-cap message, since every call reads the catalogue first; `apiBase`, `catalogSource`, `dataSource`). This client is built without credentials, so it exports no `CHECK_CLIENT_OPTIONS`: `config.ts` builds one at start to check `--base-url` and `--user-agent`, so a value the client's constructor refuses is a usage error (exit 2), never a crash. |
| `src/mcp/server.ts` | The McpServer factory, the tool types, `callTool`: deadline (`--call-timeout`, after which a tool has a moment to answer with the part it has read) plus the client's cancellation, cleaned (a text over 2000 characters cut with a mark and `truncated`; a tool that passes long text on purpose allows more with `maxFieldLength`) and fitted answers, `source` naming another origin a redirect fetched the answer from (the limiter notes each hop; never here, since this client follows no redirects), failures as `isError` results (an upstream answer over the 16 MiB read limit says that narrower options don't help, not the result cap's `SIZE_HINT`). |
| `src/mcp/result.ts` | `cleanStrings` (control, bidi, zero-width, tag and other invisible characters dropped in values and keys, an emoji's joiners kept), `fitResult` (answers fitted under `--max-result-chars`: the page's entries dropped first, then long texts cut further, then other lists' entries, which `reason` names; `nextOffset` only for a page that lost entries; a list keeps its first entry, `notes` stay whole, and so do the lists or objects a tool names in `keepWhole` (a snapshot or a dictionary, of which a part would be wrong data; not the page); a tool error when that is not enough, naming the kept ones). |
| `src/mcp/limiter.ts` | One per process around the upstream transport: 2 in flight, 120 a minute, a pause of at most 30 s on 429 for the origin that sent it, a bounded queue; a request they would hold past its deadline refused at once. |
| `src/mcp/http.ts` | node:http adapter for the SDK's `createMcpHandler`: POST /mcp, /healthz, Host and Origin checks (the SDK does neither) and CORS for an allowed origin, 1 MiB body, 8 requests at once, timeouts. |
| `src/mcp/stdio.ts` | stdio that answers the requests it has read when stdin ends, and a line that isn't JSON-RPC with an error (-32700, -32600) and a WARN record. |
| `src/mcp/config.ts`, `run.ts`, `index.ts` | Options (`node:util` parseArgs), argv -> exit code, the bin (console into log records, SIGINT/SIGTERM, stdin's end). |
| `src/mcp/credentials.ts`, `auth.ts` | The credentials hook (api.ts's `findCredentials`; this API needs none) and the secrets redacted from results and records (`Secrets`: a value under 16 characters only as a whole occurrence, not inside a run of letters and digits of any script; a longer one, a token, wherever it stands); the HTTP bearer token of `--auth-token-file` (read once at start: no link, owned by the server's user, mode 600, one token of at least 32 characters, a regular file opened non-blocking, so a FIFO is refused at once instead of blocking the start). |

The protocol is the SDK's: `@modelcontextprotocol/server` 2.5.0, bundled with its core, zod and `@opentelemetry/api` (telemetry stays off)
(prepack). It serves the 2026-07-28 revision and the 2025 handshake (2025-11-25, 2025-06-18)
statelessly, on stdio (`serveStdio`) and HTTP. The SDK bundles AJV 8.18 into its own code to
validate tool arguments against the input schemas; an SBOM doesn't list that copy.

**The kit.** Everything in `apps/mcp` but `tools.ts`, `api.ts`, `test/helpers.ts`,
`test/tools.test.ts` and the conformance tests' adapter blocks, plus `packages/log`,
`apps/cli/src/cli/limits.ts`, `tools/image/` (but `smoke.json`), `tools/interop/` (but
`interop.json`), `tools/bump.mjs`, `tools/pack/` and the workflows `ci.yml`, `images.yml`,
`release.yml` and `publish.yml`, is the kit of `create-cli-template` (in the api-cli workspace),
the same in every repository with an MCP server: a fix lands there first and comes here with
`npm run sync-kit -- ../regionalatlas-cli` (run in create-cli-template; `--check` lists the drift).

Tests (`apps/mcp/test`) run in-process over the SDK's InMemoryTransport with raw JSON-RPC (the
kit's `harness.ts`). The rules every server follows are the shared conformance tests
`conformance-m1-…` to `conformance-m12-…` (protocol and tool rules, HTTP, Host and Origin, stdio
with the built bin, config, limiter, result shaping, drain, call errors, MCP.md, credentials, the
HTTP bearer token of `--auth-token-file`: `auth.ts`, required where `api.ts` exports
`HTTP_NEEDS_AUTH_TOKEN = true`, for an API called with a personal account), each with an adapter
block naming this repo's calls and mock answers (M8's and M9's call is `listThemes`: one request, to
the catalogue on the API base's host; this API needs no credentials, so the credentials tests are
skipped); `tools.test.ts` holds this server's own. The mock is the client's `test/recorded.ts`
(`regionalatlasApi`, answering both hosts on any base): the catalogue cut to five themes with one
indicator each, and the data host's rows for AI005 per Land 2025, eleven Kreise of AI002-1-5 in
2024 and AI013-1 per Land 2025 (2026 had none yet), recorded on 2026-11-20; the operation tests
(`packages/client/test/operations.test.ts`) add the traps' variants (special values, the first
year's change rates, an empty year in the catalogue, a hostile catalogue entry). `tools/interop/`
checks the built server against the official client 2.5.0 (stdio and HTTP; legacy, auto and
pinned 2026-07-28) in ci.yml's `interop` job, with its own lockfile; its mock answers by path, so
`interop.json` serves the catalogue's AI005 and four Länder for every data query.

## Container image

`tools/image/` builds both apps' images (Dockerfile targets `cli` and `mcp`) from their release
tarballs (`npm pack` output), never from source: `ADD` unpacks it onto distroless Node 24 (Debian
13, `nonroot`, uid 65532), so the image holds exactly the files npm users get. The base,
BuildKit, the test registry, skopeo (local runs only), syft and grype are pinned in `pins.json`;
bump them in the deps round. A Node or Debian security fix reaches the image only through a new
base digest, so it means a patch release.

| Script | What it does |
|---|---|
| `build.mjs` | Multi-arch OCI archive (amd64, arm64), reproducible: no provenance or SBOM attestation, timestamps from `SOURCE_DATE_EPOCH` (default: the HEAD commit's time). Two builds give the same index digest; compare index digests, not files. |
| `push.mjs` | Copies the archive to a registry with skopeo (`--all --preserve-digests`) and checks the digest the registry serves. Used for the local test registry and for ghcr.io. |
| `smoke.mjs` | First checks the image as it ships: its configured user, and the process's uid and gid without `--user`, must be 65532 (the Dockerfile's own `USER 65532:65532`, which holds even on a base without that user). Then runs it read-only, without capabilities, as an arbitrary uid: `--version`, `--help`, a network error (exit 6, the CLI's network exit code), one request to a mock upstream (`smoke.json`: `themes` against a recorded catalogue; `themes` reads only the catalogue, whose URL is `--catalog-url`, so the command carries `{base}`, the mock's address), and `docker stop`, which must end a waiting call with 143 in under 5 s. |
| `sbom.mjs` | One CycloneDX SBOM per platform with syft, and with `--gate true` grype over them: a fixable high or critical finding fails. Accepted findings go into `.grype.yaml` with a reason. CI only. |

Locally (colima; the scripts never read your docker config, so no credential helper is asked;
on macOS port 5000 is often taken by the AirPlay receiver, hence 5055):

```bash
export DOCKER_HOST=unix://$HOME/.colima/default/docker.sock
npm pack --workspace apps/cli --pack-destination dist-artifacts
node tools/image/build.mjs --app cli --tarball dist-artifacts/<tarball>.tgz --out dist-artifacts/cli.oci.tar
docker run -d -p 127.0.0.1:5055:5000 <registry pin from pins.json>
node tools/image/push.mjs --archive dist-artifacts/cli.oci.tar --to 127.0.0.1:5055/regionalatlas-cli:dev
node tools/image/smoke.mjs --app cli --image 127.0.0.1:5055/regionalatlas-cli@<index digest>
```

In CI: `images.yml` does all of it on every push and weekly, with the arm64 image smoke-tested on
an arm64 runner and the vulnerability gate. In `release.yml` the job `image` builds from the
checked tarball and records the archive's digest, `image-sbom` makes the SBOMs (no gate: the
scanner's database changes daily), `attest` signs build provenance for the tarball, the archive
and the image index, and the release attaches the archive, the image SBOMs and `SHA256SUMS`.

## Website

The project website — <https://maschinenlesbar.org/regionalatlas-cli/> in English and
<https://maschinenlesbar.org/regionalatlas-cli/de/> in German — is built from `site/`
with [Jekyll](https://jekyllrb.com/), [banira](https://sebs.github.io/banira/) web components
and [Fylgja](https://fylgja.dev/) CSS, and deployed by `docs.yml` together with the TypeDoc API
reference under `/api/`. Its content comes from this repository: the README intro and quick
start, the command tree of the built CLI (`site/scripts/cli-reference.mjs`), `Usage.md`,
`GLOSSARY.md` and its German version `GLOSSARY.de.md`, the skills, and the skill examples in
`EXAMPLE.md` and `EXAMPLE.de.md`. The only repo-specific files are `site/_config.yml` (which
also says where the published manifest and the built program are: `manifest:
apps/cli/package.json`, `program: apps/cli/dist/src/cli/program.js`) and
`site/_data/project.yml` (the German intro and the access requirements); the rest of `site/` is
identical in every maschinenlesbar.org CLI. Its originals are in `kit/` of the organisation
website's repository (`maschinenlesbar-org.github.io`): change them there and copy them into
every CLI with `node kit/sync.mjs`. `site/kit.json` holds the kit's version and the
checksums; the site build stops if a shared file was edited here. When the README intro
changes, update the German intro in `site/_data/project.yml`.

The build also writes `sitemap.xml`: every page in both languages, and `/api/`. Crawlers
find it through `robots.txt` at the root of maschinenlesbar.org, which only the
organisation website can serve; its `site/_data/sites.yml` lists every site's sitemap, so a
new CLI gets a line there.

Every page carries a description and Open Graph tags for link previews, and the home
pages schema.org JSON-LD (`SoftwareApplication`); the preview image and the icons are the
organisation website's. `site/404.html` is this site's not-found page, in both languages.

```bash
npm run build                        # the CLI, for the command reference
cd site && npm ci && bundle install  # once (Node >= 22.12, Ruby 3.4, Bundler)
npm run serve                        # http://127.0.0.1:4000/regionalatlas-cli/
```

## The log on stderr

Every diagnostic line on stderr is a log record (`apps/cli/src/cli/log.ts`): a timestamp, a level
(`ERROR`, `WARN`, `INFO`) and a topic, `regionalatlas.<area>`. `--log-format text` (the
default) writes it log4j style, `<ISO 8601 UTC> <LEVEL padded to 5> [<topic>] <message>`;
`--log-format jsonl` writes one JSON object per line with exactly `ts`, `level`, `topic`
and `msg`. A record is always one line: `formatLogRecord` runs `escapeForRecord` over
the message (text) or the whole JSON object (jsonl), which writes CR and LF as `\r`/`\n`,
every other C0 control but TAB, DEL and C1 as `\u00XX`, and U+2028, U+2029 and the bidi
controls as `\uXXXX`, so no text that reaches a record, by whatever path, can split it,
forge another one or steer the terminal. Before that a lone surrogate (half a
character, which jq rejects, stopping the whole stream) becomes U+FFFD (`toWellFormed`),
and a message longer than `MAX_RECORD_MESSAGE` (4000 characters, exported) is cut at a
code point and ends in `… (N more characters)`. The areas are `cli` (usage errors, commander's messages, validation errors, unexpected
errors), `api` (the hosts' answers: an error status, the ArcGIS `error` envelope on HTTP
200, text replaced with U+FFFD (a `WARN`), a malformed answer — bad JSON, the wrong shape, an empty body, an unknown charset, a
catalogue the client refuses, all `RegionalatlasParseError` — and the notes on an empty,
cut-off or ambiguous result), `http` (the connection: network errors
and their size-cap hints, the cleartext warning) and `output` (a stdout write error, and an
answer nested too deeply or too large to print: `OutputError` in `shared.ts`, exit 1, naming
the cause — "nested too deeply" for a stack overflow, "too large (more than 536870888
characters of JSON)" for V8's longest string; pretty-printing suggests `--compact` only when
the compact form of this answer prints (probed: on Node 22 and 24 it overflows too), which takes V8's fast, iterative path unless the answer holds a string or
key of 64 Mi characters or more (`holdsHugeString`): on Node 26 that path aborts the process on
a ~250 MB string, so such an answer goes through the gap path). Code logs through `logOf(deps)` and never
writes diagnostics with `io.err` directly. `run()` builds the logger from argv before
commander parses it (`logFormatFromArgv`, used only for the records of a parse error: it
takes the first `--log-format`, the one `forbidRepeatedOptions` keeps, and skips the value
of the program's own value options, as commander does; a `preAction` hook then sets the
format commander parsed, so `--user-agent --log-format=jsonl` logs text), so commander's
own usage errors are records too: its `error: …` an
ERROR of `cli` (a `(Did you mean …?)` line joined to it), the help it shows after one an
INFO record per line, and a run with options but no command (`regionalatlas --compact`)
an ERROR "missing command: `regionalatlas <subcommand>`" before that help, so every
failed run has an ERROR record (`writeCommanderErr`). The log is built with the run's
redaction (`redactionFor`, `withRedactedOutput`), which replaces a secret in the message
only, before it is escaped: the frame is never touched (a catalogue token equal to the
topic or a year can't corrupt it), and a secret is kept out of the log in either format. `CliDeps.now` makes the timestamps testable. stdout carries data only. What
happens outside `run()` is logged too, through `processLogger(argv)` (the format argv asks
for, the run's redaction): a stdout write error from `handleOutputErrors` is an ERROR of
`regionalatlas.output` ("Could not write to stdout: …"), and the bin shim's last-resort
`Unexpected error: …` an ERROR of `regionalatlas.cli`. Node's own process warnings
(`NODE_TLS_REJECT_UNAUTHORIZED=0`) are WARN records of `regionalatlas.cli`, `(node)
<name>: <message>`: the bin shim calls `installWarningLog(process, log)`, which removes
Node's default listener (checked on Node 22, 24 and 26). In `defaultDeps` a record waits
for stdout (`stderrAfterStdout`): it is held while stdout has a backlog and written, in
order, once it is gone, so with `2>&1 |` and a slow reader it never lands inside the data
(the record-limit and empty-result notes follow the JSON). Conformance test P23 checks all of
this, and its body is shared across the *-cli repos.
