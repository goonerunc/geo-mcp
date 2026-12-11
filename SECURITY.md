# Security

## The distribution reality

This is Node. If you ship the source to a customer's machine, they can read it.
Bundling, minifying and obfuscating raise the effort, not the secrecy, and any of
them can be reversed in an afternoon.

**Only a hosted deployment keeps code private.** The split that works:

| Keep private | Can be public |
|---|---|
| the citation index (the data) | the client that talks to it |
| ranking and diagnosis rules | the tool schemas |
| pricing and quota logic | the MCP transport |

If the code itself is the product, it has to run on your server.

## What is protected today

| Check | State |
|---|---|
| No hardcoded credentials in source | pass |
| Dependency audit (`npm audit --omit=dev`) | 0 vulnerabilities |
| Dependency licences | MIT, ISC, BSD, Apache-2.0 only. No GPL or AGPL |
| `files` field limits the published package | code and README only, no tests |
| Error messages carry no stack traces | pass |

## Outbound request guard

Every URL here arrives from a model or a page, so it is untrusted input.

### What was actually broken

| Attack | Result before the fix |
|---|---|
| `file:///C:/Windows/win.ini` | **read the file, 92 bytes returned** |
| `http://localtest.me:9222/` (resolves to 127.0.0.1) | **allowed** |
| `http://127.0.0.1.nip.io/` / `sslip.io` | **allowed** |
| 2,000,000-character answer | **stored, no cap** |

A string check cannot catch the middle two: those hostnames are public and resolve
to loopback. So the guard now resolves every host and inspects all of its addresses,
re-running the full check on each redirect hop.

### Blocked now

`file:`, `data:`, `gopher:`, private and loopback ranges, CGNAT, link-local, cloud
metadata hostnames, `*.local`, `*.internal`, credentials in the URL, hostnames
resolving to any private address, responses over 5 MB, answers over 200k
characters, more than 40 citations per answer, more than 5 redirect hops.
curl never follows a redirect itself.

### Index poisoning

The gap list is the sellable output, so faking it is the attack. Before the fix, one
question re-reported 50 times produced a "gap" citing a domain 50 times:

```
{ domain: "attacker.example", citedIn: 50, questionsLost: 1 }
```

Fixed three ways:

| Fix | Effect |
|---|---|
| `MAX_RUNS_PER_ENGINE = 5` | a question cannot accumulate runs |
| `MAX_RETRIEVALS_PER_ENGINE = 10` | same for retrieval traces |
| gaps require `minQuestions` distinct questions | re-reporting one question no longer qualifies |

`evidence` also ranks by distinct questions rather than raw counts, for the same
reason.

### Address encodings

`::ffff:127.0.0.1`, `[ff02::1]`, `224.0.0.1`, `198.18.0.1`, `2130706433` and
`0x7f000001` all reached restricted space while looking like ordinary hosts. Every
range now blocked, including IPv4-mapped IPv6 and decimal/hex IPv4.

### Ownership and atomicity

| Flaw | Effect before | Fix |
|---|---|---|
| No question ownership check | any caller wrote into another brand's question set | question must belong to the brand |
| No brand existence check | orphan questions for unknown brands | rejected |
| Non-transactional write | a `null` citation inserted the answer and half the citations, then threw | one transaction, links validated first |
| Unvalidated retrieval input | `file://`, `javascript:`, 1,203 URLs, 100k-char query all stored | scheme check, 40 URLs, 500 chars |

### Browser surface

| Flaw | Effect before | Fix |
|---|---|---|
| Tab matched by substring | `attacker.example/?next=chatgpt.com` counted as a ChatGPT tab | exact hostname match |
| Any CDP endpoint accepted | browser tools could be pointed at a remote host | loopback only |

### Integrity of the verification gate

`skipVerification` was exposed as a public tool argument, so a caller could mark
invented citations as verified and produce `grounded: true`. Removed from the
schema; verification cannot be disabled by a caller.

Verified by `node scripts/security.mjs` — 28 checks, all passing.

## Closed since the first audit

**DNS rebinding.** The hostname is resolved once, every address is checked, and the
socket is opened to that exact IP through Node's `lookup` hook. A second lookup never
happens, so a hostile resolver cannot answer differently between check and connect.
curl is pinned with `--resolve` for the same reason.

**Index poisoning.** Runs and retrievals are capped per owner, and `gaps` now
requires `minOwners` distinct reporters. One participant can no longer manufacture a
signal by re-reporting a question.

**Encryption at rest.** Answer bodies and search queries are AES-256-GCM encrypted
before they reach disk. Domains, counts and classifications stay readable because
they are what the analysis needs and a domain is a public fact.

```
marker written to an answer: "UNIQUE-PLAINTEXT-MARKER-..."
grep of the .db file:        absent
decrypt on read:             byte-identical
```

Key: `GEO_MCP_KEY`, or a 32-byte key generated at `~/.geo-mcp/key` with 0600
permissions. Losing that file loses the encrypted text, by design.

## Known gaps

- **No protection against a malicious page's content.** Fetched HTML is parsed as
  text and never executed.
- **No rate limiting inside the tool.** If hosted, that belongs at the edge.
- **Per-owner weighting is only as good as the owner id.** A caller that invents new
  ids can bypass `minOwners`. Real accounts fix this.
- **The key file sits next to the database.** Someone with access to both can read
  everything. That needs an OS keychain or a passphrase.
- **`capture_answer` drives a real browser**, so it inherits that browser's sessions.
