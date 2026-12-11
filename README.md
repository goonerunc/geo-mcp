[![npm](https://img.shields.io/npm/v/geo-mcp?style=flat-square)](https://www.npmjs.com/package/geo-mcp)
[![license](https://img.shields.io/badge/license-MIT-3b82f6?style=flat-square)](LICENSE)
[![node](https://img.shields.io/badge/node-%3E%3D22-339933?style=flat-square)](https://nodejs.org)
[![security](https://img.shields.io/badge/security-33%20checks%20passing-47c98d?style=flat-square)](SECURITY.md)

# geo-mcp

Tells you which websites AI trusts for your category, and which of them have never
heard of you.

**The contract:** a human sends the prompt. This server only reads the answer that
lands. It never types, clicks or navigates.

## Install

```bash
npx geo-mcp          # from anywhere, no clone
```

Or from a checkout:

```bash
npm install
node scripts/launch.mjs     # clean browser, dedicated profile, CDP on 9222
```

Sign in to ChatGPT in that window once. Ask a question. Leave the tab open.

Register the server with your agent:

```json
{ "mcpServers": { "geo": { "command": "node", "args": ["<path>/geo-mcp/src/server.mjs"] } } }
```

## Three ways in, weakest to strongest evidence

| Path | Evidence | Can be faked? | Friction |
|---|---|---|---|
| `report_answer` | the answer text plus URLs the model *claims* it used | yes: models invent sources | none |
| `report_retrieval` | the agent *says* its search returned these URLs | **yes: it is self-reported too** | none |
| `capture_answer` | the rendered page, read directly | no | one send per question |

**Retrieval beats citation, but neither is proof.** Both are self-reported by the
same agent, so a dishonest agent can lie about either. What retrieval gives you is a
*second, structured* claim: a list of what the search returned and which pages were
opened, which is harder to fabricate plausibly and easier to compare across runs.

`evidence` reports `returned` versus `opened`, and `opened` is the stronger signal: a
page the agent read beats one that merely appeared in results. The only layer that
cannot be self-reported is `capture_answer`, because it reads the page itself.

The gap is still that agents read pages they do not cite, so citation is inferred
from retrieval. It is inference, not truth, and the tool says so.

**`report_answer` is the default.** It needs no browser, runs unattended, and scales
with however many questions your agent can answer. Its weakness is that agents
invent sources, so every URL is fetched before it counts.

```
verified 2 | rejected 1 (https://fake-source-that-does-not-exist-12345.dev/page)
ungrounded answer -> stored as unverified, not counted as a source measurement
```

`capture_answer` stays for the two surfaces with no API and no honest route:
the ChatGPT consumer app and Google AI Overviews.

## The loop

```
1  site_profile { url }                     what is this product
2  brand_save { name, domain }              register it
3  questions_validate { candidates }         you propose, Google confirms
4  questions_save { brandId, cluster, ... }  freeze the set
5  human sends question in the browser
6  capture_answer { brandId, question, engine }   reads the answer
7  report { brandId }                        mentions vs citations, with n
8  gaps { brandId }                          who wins what you lose
9  compare_pages { theirsUrl, oursUrl }      coverage diff
10 diagnose { brandId }                      listing / content / authority
```

Step 5 is the only manual one, and it is manual on purpose: automating a logged-in
consumer session breaks that provider's terms.

## Tools

| Tool | Purpose |
|---|---|
| `browser_status` | is the browser reachable, which tabs are open |
| `read_answer` | last assistant answer + every link, unparsed |
| `site_profile` | crawl a site: title, headings, vocabulary |
| `brand_save` | name, domain, aliases |
| `questions_validate` | proves a question is real via autocomplete |
| `questions_save` | stores the frozen question set |
| `report_answer` | stores an answer your agent produced, verifying every URL |
| `capture_answer` | reads the browser tab, stores the answer and its citations |
| `report` | per cluster: mentions, own-site citations, top domains |
| `gaps` | domains that win questions you lose |
| `compare_pages` | what the cited page has that yours lacks |
| `diagnose` | verdicts with the fix, including "cannot fix on your site" |

## Rules the code enforces

- **Mentions and citations are separate.** A mention without a citation is a
  name-drop. Merging them hides the finding.
- **Every rate carries its denominator.** `k of n`, never a bare percentage.
- **No answer means unknown, not zero.**
- **Questions are never edited.** Comparisons across sweeps depend on the set.
- **Raw answers are kept forever.** Metrics can be recomputed; deleted text cannot.
- **Questions must survive autocomplete.** A question nobody types is not a target.

## Verified state

| Piece | State |
|---|---|
| CDP attach, read rendered text + links | works (Edge 158, 5,658 chars / 11 links) |
| MCP over stdio, 11 tools | works |
| site_profile against a live site | works |
| questions_validate against Google | works (confirmed 3, rejected 3) |
| report / gaps / diagnose on seeded data | works |
| compare_pages on live pages | works (found 4 JSON-LD and 6.7k words missing) |
| Selector fallback (no match → largest link-bearing block) | works: 8,420 chars, 4 links, `fallback-links` |
| Spread and stability across runs | works: range 0 → 0.5 on seeded runs |
| Full client e2e: 9 tool calls over stdio | works, 3/3 questions confirmed, all calls returned real data |
| `report_answer`: real URL accepted, invented URL rejected | works (2 verified, 1 rejected) |
| ChatGPT/Gemini/Claude selectors | **unverified, needs a signed-in session** |

## Question confirmation, and its honest weakness

Google only completes from the start of a query, so one prefix is not enough:
"can you have too many skills in claude" is reached from "too many skills". The
validator tries up to four prefixes and reports `matchQuality`:

| matchQuality | means |
|---|---|
| `exact` | the phrase is a suggestion verbatim |
| `contains` | Google completes something longer, so the phrase is typed |
| `contained` | only a shorter form is typed. Usable, weaker evidence |

Prefer `exact` and `contains`. Treat `contained` as a hint, not a target.

## Known limits

- Extraction prefers per-engine selectors, then falls back to the largest
  link-bearing block. The fallback keeps you measuring when a DOM change lands,
  but it can pick the wrong block on a page with several long sections; the
  `matchedBy` field tells you which path ran.
- Spread needs at least two runs. With one run, `report` says so instead of
  pretending the number is stable.
- `diagnose` compares at most a few pages and needs the network for each.
