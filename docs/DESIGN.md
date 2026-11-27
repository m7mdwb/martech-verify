# martech-verify: design

## The gap this exists to fill

Over 170 marketing skills are published for Claude across the three biggest public
collections (46 + 56 + 75, counted in August 2026). Two things are true of nearly all of them:

1. **The free ones give advice, and the ones that touch real data need a vendor account.**
   Schema references, naming conventions, checklists, templates. The moment a skill
   reads your actual numbers it wants an API key, an OAuth grant, or a subscription.
2. **Every audit stays inside one platform's own configuration.** A GTM audit reads the
   GTM container. A GA4 audit reads GA4 settings. Nothing crosses a system boundary.

The second one matters more than it sounds, because the expensive failures in marketing
measurement are invisible from inside a single platform's config:

- A tag-manager trigger whose regex matches too broadly. The container is valid, with
  correct tags, no orphans and clean naming. It fires three to four times more often
  than it should, and the top of the funnel looks healthier than it is for months.
- A phone system reporting 331 call rows against 114 real calls. Same class of bug, and
  no amount of reading the phone system's own settings finds it.
- A cost-per-qualified-lead definition that undercounts. The platform does exactly what it
  was told; the instruction was wrong.

None of those are configuration errors. They are disagreements between what a system
reports and what actually happened, and you only find them by putting two systems'
numbers next to each other.

## What this repo is

Verification skills for marketing and revenue operations that

- **run on exports, not API keys.** A CSV you already have, not a vendor grant.
- **cross system boundaries** where the interesting failures live.
- **have zero runtime dependencies.** Python standard library only.
- **never print raw personal data**, including in their own reports.

It is not another campaign builder, copywriter or single-platform audit.

## The four skills

### 1. `pii-scan`: personal data leaking into analytics

**Problem.** Sending personal data to Google Analytics violates its terms and Google will
delete a property's data over it. It happens by accident: a form that submits over GET so
the email lands in the query string, a page path carrying a customer name, a tag-manager
variable that captures a whole form field. Nobody audits for it, because checking means
reading thousands of URLs.

**In:** any export containing URLs, page paths or event parameters. A GA4 exploration
export, a BigQuery export, a server access log, or a plain list of URLs.

**Out:** every leak found, grouped by parameter and by kind, with counts, redacted
samples, a severity, and the remediation for that kind.

**Refuses to:** print an unredacted value, guess at national ID formats it cannot verify,
or call a finding confirmed when only the parameter *name* looked suspicious.

### 2. `utm-lint`: campaign tagging that drifted

**Problem.** Every collection ships UTM *advice*. None of them look at the 4,000 tagged
URLs you actually have and tell you which ones broke the taxonomy.

**In:** a URL corpus, and optionally `--site` with your own domain.

**Out:** case drift, near-duplicate campaign names, mediums no default channel recognises,
missing source or medium, duplicate and empty parameters, internal self-referral,
auto-tagging conflicts and emails in campaign parameters, with a suggested value where
one exists. The canonical form is inferred from the most common spelling in the corpus.

### 3. `conversion-reconcile`: the flagship

**Problem.** The platform says 400 conversions. The CRM says 260. Everyone argues about
attribution windows and nobody finds the bug.

**In:** a platform export and a CRM export, with a shared id (auto-detected or `--key`).

**Out:** the divergence, and the *shape* of that divergence matched against a ranked list
of named causes:

| Shape | Likely cause |
|---|---|
| both sides mostly strangers | the join key is wrong |
| the same id repeated on the platform side | duplicate events |
| unmatched rows pile onto one path or event | a trigger matching too broadly |
| flat 2x or more across every dimension | duplicate stream or second container |
| consistent one-day offset | timezone or attribution-window mismatch |
| stable ratio that changes on one date | a tag or consent change shipped |
| CRM rows the platform never saw | consent gating, ad blockers, offline conversions |

A gap over 5% that fits none of these is still reported, as a gap with no named cause.

### 4. `routing-simulate`: lead routing before it costs you a quarter

**Problem.** Routing rules are written once, edited by four people, and never tested. Dead
ends and overlapping conditions are found when a salesperson notices they got nothing.

**In:** a rules file and a CSV of leads.

**Out:** where each lead lands, which rules never fire, which leads match nothing, which
rules sit behind a broader one, and the distribution across owners.

**The rules format is the hard part.** It has to be expressive enough to be worth using
and simple enough to need no manual. It is JSON with one condition string per rule:
comparisons joined by `and` and `or`, `and` binding tighter, no nesting, no parentheses,
eleven operators. The repo has no dependencies, so YAML was never available, and a parser
for a nested grammar would have been more code than the simulator. A rule that needs
parentheses cannot be expressed, and in practice nobody on a revenue team can read one.

**Reporting was harder than matching.** A catch-all below the specific rules loses most of
its matches to them, and flagging that would make every correctly ordered routing file
look broken. So the tool records each rule's actual match set and reports a rule above
another only when its set is a strict superset: broader above narrower is the ordering bug.

## Shared code

A skill has to work when someone copies one folder into `.claude/skills/`, so no skill can
import from outside its own folder, and a package install would break "no dependencies".
`lib/_shared.py` is the source of truth and `tools/sync_shared.py` vendors a copy into each
skill's `scripts/` directory. `tests/test_shared_sync.py` fails if a copy drifts. The
duplication is deliberate.

It holds what all four tools need: a loader for real-world CSV, TSV, JSON Lines and plain
lists (encodings, BOMs, ragged rows, binary files rejected), column picking, URL splitting,
value redaction and text wrapping. `tools/make_fixtures.py` generates the conversion
fixtures separately, deterministically.

## Conventions

- Python 3.10+, standard library only. No install step.
- Exit 0 means no reportable findings, 1 means findings, 2 means the input could not
  support a trustworthy result. Exit 2 is never a clean verdict.
- Every skill ships a fixture with known planted defects, and a test that asserts it finds
  exactly those.
- No skill transmits data anywhere. Everything runs locally on a file you point at.
