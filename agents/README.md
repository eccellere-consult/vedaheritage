# Content agents — Scout → Enricher → Verifier

Three cooperating agents keep Discover Kerala growing and accurate. They only ever write **drafts**.
A human (you, twice a week) sets `status: "approved"` and merges. Nothing is published automatically.

```
Scout ──► queue (agents/queue/candidates.json)
            │  highest priority first
            ▼
        Enricher ──► draft entry (src/content/…) + claims list
            │
            ▼
        Verifier ──► per-claim check, sensitivity & folklore review, score
            │         needs_edit? → Enricher revises once with the feedback → Verifier again
            ▼
   Pull request (agents/reports/latest.md = PR body) ──► your review ──► merge
```

## The agents
| Agent | File | Prompt | Job |
|---|---|---|---|
| Scout | `scout.mjs` | `prompts/scout.md` | Web-searches for places/traditions not yet covered; confirms they exist; ranks by priority; de-duplicates against content and the queue. |
| Enricher | `enricher.mjs` | `prompts/enricher.md` | Researches one candidate and writes the full entry (history, folklore, spiritual, travel, etiquette, sources) plus 8–15 key claims, each tied to a source URL. |
| Verifier | `verifier.mjs` | `prompts/verifier.md` | Did not write the entry. Fetches each claim's source itself, rules supported / partial / contradicted / unverifiable, reviews folklore framing and religious sensitivity, scores 0–100. Can also re-verify existing hand-written entries. |

Tune behaviour by editing the prompts. No code change is needed.

## Safeguards enforced in code (not left to the model)
- **Sources must be real.** Any source, official link or claim URL the model did not actually retrieve during research is dropped. Entries need ≥ 2 retrieved sources.
- **Verifier can only tighten.** A "ready for review" verdict is downgraded to "needs edit" if there is a contradicted claim, an unverifiable sensitive claim (dress code, entry rule, safety, money), a blocker issue, an unchecked claim, a score below 80, or fewer than 2 sources.
- **Schema validation.** Every draft must pass `scripts/validate-content.mjs`; invalid drafts are revised once, then discarded. Rejected entries are deleted and logged in the queue.
- **Drafts only.** Agents never set `status: "approved"` and never add images (use the *Fetch licensed images* workflow).
- **Hard budget.** `--budget` / `AGENT_MAX_USD` (default $10) stops the run; the report says so.
- **Independent verification.** Set `VERIFIER_PROVIDER` / `VERIFIER_MODEL` to verify with a different model, ideally a different vendor, than the one that wrote the entry.

## Which AI provider is used by default
**You only need one API key.** The agents pick the cheapest provider that has a key, in this order: **xAI (Grok) → OpenAI → Anthropic**.
The default model for each is listed in `agents/models.json` (edit it there when a provider renames a model; names and prices change, so check each provider's pricing page).
If you add a second key, the Verifier automatically uses a *different* provider from the writer, which makes the fact-check more independent.
To choose a provider, use the **toggle in the admin page** (Run agents tab): a saved default for the scheduled runs, plus an override for a single manual run. The choice is saved in `agents/settings.json` (`provider` for the Scout and Enricher, `verifierProvider` for the Verifier; each is `auto`, `xai`, `openai` or `anthropic`).

Order of precedence for the Scout and Enricher: `<ROLE>_PROVIDER` variable > this run's choice or the `AGENT_PROVIDER` variable > saved default in `agents/settings.json` > automatic. For the Verifier: `VERIFIER_PROVIDER` > its saved choice > automatic, which picks a *different* vendor from the writer when a second key exists, so the fact-checker is not the model marking its own work. A chosen provider with no API key fails immediately with a clear message, before any money is spent.
Cost caution: cheaper models make more mistakes. The Verifier and your approval catch them; judge cost per *approved* entry.

## Choosing providers and models (Anthropic, OpenAI, xAI/Grok)
Each agent can run on a different provider. Set per role, or set `AGENT_PROVIDER` / `AGENT_MODEL` for all:

| Variable | Meaning |
|---|---|
| `SCOUT_PROVIDER`, `SCOUT_MODEL` | provider: `anthropic` (default), `openai`, `xai` |
| `ENRICHER_PROVIDER`, `ENRICHER_MODEL` | model: defaults come from `agents/models.json` |
| `VERIFIER_PROVIDER`, `VERIFIER_MODEL` | if unset, auto-detected (a different vendor from the writer when two keys exist) |
| `OPENAI_API_KEY`, `XAI_API_KEY`, `ANTHROPIC_API_KEY` | keys for the providers you use |
| `OPENAI_PRICE_IN_PER_M`, `OPENAI_PRICE_OUT_PER_M` (same for `XAI_`) | USD per million tokens, used by the spend cap. If unset, a deliberately high estimate ($5 in / $15 out) is used so the cap trips early. |
| `AGENT_BASE_URL` | optional endpoint override for any OpenAI-compatible server that supports the Responses API, web search and JSON-schema output |
| `AGENT_REASONING_EFFORT` | optional, for OpenAI/xAI reasoning models only (`low`/`medium`/`high`) |

OpenAI and xAI run through the OpenAI SDK and the Responses API with the provider's built-in web search. All safeguards above are enforced in code and apply to every provider; only URLs that the provider reports as sources or citations count as "retrieved".

**Recommended mix (cost vs. trust):**
- **Scout** can use a cheap model: its output is only a list of ideas that the Enricher must research again.
- **Enricher** needs a capable model with solid web search; weak models invent more.
- **Verifier** should be a *different vendor* from the Enricher (for example Enricher on Anthropic, Verifier on xAI or OpenAI, or the reverse). Independent models rarely repeat the same mistake. Keep the Verifier at least as strong as the Enricher.

**About "free":** none of these APIs has a dependable free tier for this kind of use. xAI has at times offered monthly credits for organisations that opt into data sharing, and some providers offer limited free allowances, but terms change and I cannot verify them from here. Check each provider's pricing and data terms page. Everything the agents send is public information about places, so data sharing is low-risk here, but do not send private data. Cheaper models mean more "needs edit" and "reject" results from the Verifier and more review work for you; judge cost per *approved entry*, not per call.

**Not yet verified live:** the OpenAI and xAI adapters are tested against a fake local Responses API only (request shapes, citation harvesting, budget cap, routing). xAI's web search and structured-output support, and how well either provider's search opens specific pages for claim checking, need a first live run. Start with `verify` on one slug and read the report.

## Groq for topic discovery (optional)
The weekly fill run has two steps: **topic discovery** (deciding which pages are missing, for example "temples in Wayanad") and **page writing** (one grounded, sourced page per topic). Groq can do the first step: it is cheap and fast.

- **Discovery only, on purpose.** Groq's web search (`browser_search`, on its `gpt-oss` models) returns no source links, and every page must cite retrieved sources. So Groq only proposes topic names; the page writer (your `provider` setting) still researches, writes and sources every page. Groq can never be chosen as the page writer.
- **Switching it on:** add a GitHub secret `GROQ_API_KEY`. That is all; the next fill run uses Groq for discovery, and the run report ends with `topic discovery groq/<model>`.
- **Switching it off:** delete the secret, or set `"discoverProvider": "same"` in `agents/settings.json` (or the repository variable `DISCOVER_PROVIDER` to `same`).
- **Model:** `openai/gpt-oss-120b` by default (`agents/models.json` "groq"); override with the variable `DISCOVER_MODEL`.
- **If Groq fails** (outage, renamed model, rate limit), the page writer finds the topics instead and the run report says so. The spend cap is shared and never retried.
- **Cost:** set `GROQ_PRICE_IN_PER_M` / `GROQ_PRICE_OUT_PER_M` (USD per million tokens, from groq.com/pricing) so the spend estimate is accurate; without them the deliberately high fallback price is used, which overstates Groq's cost.
- **Not yet verified live:** tested against a fake local server only (request shape, key, endpoint, fallback). The first real run is the test: read the report's discovery lines.

## Food and muthassi stories
The `food` category adds two optional blocks to an entry: `recipe` (ingredients, method and tips, written in the agent's own words) and `eat` (where to eat it: tips on what to look for and ask for, plus named places only when a retrieved page confirms they exist). The `muthassi` category carries the retold tale in `folklore.story` and says that versions differ. The validator enforces the shape; the agent gates and prompts enforce the sourcing.

## Photos
After each run the workflow fetches open-licence photos from Wikimedia Commons for drafts that have none (`scripts/fetch-commons-images.mjs --drafts`) and includes them in the pull request, so drafts arrive publishable once a human has checked the photos. If no suitable photo is found the entry stays unpublishable until one is added.

## Running
```bash
npm run agents:test                          # offline self-test, mocked model, no key needed
export ANTHROPIC_API_KEY=sk-ant-...
node agents/run.mjs scout --max 8            # add candidates to the queue
node agents/run.mjs enrich --max 3           # draft + verify the top 3 queued
node agents/run.mjs pipeline --max 3         # scout, then enrich
node agents/run.mjs verify --drafts          # re-verify all draft entries (also the 10 hand-written seeds)
node agents/run.mjs verify --slug varkala-beach,munnar
```
Output: draft JSON in `src/content/…`, `agents/evidence/<slug>.json` (claims, verdicts, consulted URLs), and `agents/reports/latest.md`.

## Scheduled run (GitHub Actions)
`.github/workflows/content-agents.yml` runs Sunday and Wednesday 19:30 UTC (01:00 IST Monday and Thursday) and opens one PR.
Setup once:
1. Repo **Settings → Secrets and variables → Actions → New repository secret**: `ANTHROPIC_API_KEY` (and `OPENAI_API_KEY` / `XAI_API_KEY` if you use them).
2. **Settings → Actions → General → Workflow permissions:** read and write, and tick *Allow GitHub Actions to create and approve pull requests*.
3. Optional variables: `AGENT_MAX_USD`, `CONTENT_BASE_BRANCH`, and the per-role provider/model variables above.
4. Test with **Actions → Content agents → Run workflow** (try `verify` first to check the 10 seed drafts).

## AI Control Tower (optional usage and cost tracking)
Every AI call the agents make can be reported to the Eccellere AI Control Tower (`aiops.eccellere.co.in`) as app `veda_heritage`, module `content_agents`, one task code per agent step (`agent_fill`, `agent_refresh`, `agent_enrich`, `agent_scout`, `agent_verify`, `agent_events`, `agent_coverage`, `agent_discover`). It is **off until you set two values**; with them empty nothing is sent and nothing changes.
- Set `AIOPS_ENDPOINT` (the Control Tower address) and `AIOPS_KEY` (made for this app in the Control Tower) under repo **Settings → Secrets and variables → Actions**. For runs on your own computer, put them in `.env` (see `.env.example`).
- Sent: provider, model, token counts, time taken, success or failure. **Never sent:** prompts, answers, page text, names, or a cost (the Control Tower works that out).
- It cannot break a run: it waits at most 2 seconds, ignores any error, and never changes what an agent returns.
- Code: `agents/lib/aiops-client.mjs` (the client file) and `agents/lib/aiops.mjs` (the hook used by `llm.mjs` and `openai-compat.mjs`). Test: `agents/test/aiops.test.mjs`.
- The live website (a static site) makes no AI calls, so there is nothing to connect there.

## Reviewing an agent PR (about 10 minutes per entry)
1. Read the PR body: score, claim counts, gate reasons, issues, folklore and sensitivity notes.
2. 🟡 *Needs human edit* entries: fix the listed items or delete the file.
3. Open `agents/evidence/<slug>.json` for any claim you doubt and click its source.
4. Run the **Fetch licensed images** workflow for approved entries that need photos.
5. Set `status` to `approved`, merge.

## Cost and limits
Model spend per entry is typically a few dollars at `claude-opus-5-5` rates, dominated by research turns; the report prints an estimate (web-search tool fees are not included).
Agents cannot reach sites that block bots, and some government pages are images or PDFs. Those claims come back "unverifiable" and are held for human checking. Refused requests are logged and skipped. Server-side refusal fallbacks are not enabled.

## Events calendar agent (weekly)
`node agents/run.mjs events` keeps `src/content/events/calendar.json` current for tourists who plan ahead: this week, the rest of this month, and the next 12 months. The Events page (`/events`) shows them under **This week**, **This month** and **The year ahead**, split by the build date. The deploy workflow also rebuilds every Sunday, so the sections roll forward weekly.

Safeguards: every event needs real ISO start and end dates, a place, a plain summary and at least one source URL that was actually retrieved during the run (others are dropped). Past events, impossible dates, events more than 400 days ahead and unsourced events are dropped. `certainty` is `confirmed` only when a retrieved page publishes the date; otherwise `expected` ("usual dates, confirm before travelling"). Events that have ended are removed on the next run.

Schedule: `.github/workflows/events.yml`, Saturdays 19:30 UTC (Sunday 01:00 IST), or on demand from the admin (**Run agents > Update events now**). It opens one pull request (`agents/events-<date>`) that lists every new, changed and removed event with its source links. In the admin it appears under **Review agent work** as an events card; **Merge events calendar** merges it in one step.

## Automatic publishing (owner toggle)
`agents/settings.json` holds `"autoPublish": true|false` (switch it in the admin: Run agents). When true, `scripts/auto-publish.mjs` runs after the photo step and sets `status: "approved"`, `autoPublished: <date>`, `reviewed: false` on drafts that pass `agents/lib/autopublish.mjs` (fact-check ready, no flags, credited photo, 2+ sources, valid fields) and `agents/lib/safety.mjs` (adult and sexual content, child exploitation, illegal or harmful material, adult-site links). Categories in `autoPublishExclude` (default `medical`, `healing`) never auto-publish. The workflow then validates, builds, pushes to `main` and triggers the deploy; if the build or push fails it opens a pull request. The events agent uses the same switch and the same safety check. Offline tests: `agents/test/autopublish.test.mjs`.

The safety check is a keyword and link screen, not a guarantee: it keeps anything it matches as a draft for a person to read. Spot-check the live pages, and keep the owner bar close.

## Photos: Wikimedia Commons, then Openverse
`scripts/fetch-commons-images.mjs` fills each entry to two photos. It tries Wikimedia Commons first. If Commons has too few, `agents/lib/openverse.mjs` asks Openverse (Creative Commons photos, including Flickr) with these guardrails: licences CC0, public-domain mark, BY and BY-SA only (never NC or ND); a named creator (except CC0 and public domain); Openverse's `mature` filter on; JPEG, at least 1200 x 700 and landscape; the photo's own title and tags must name the entry (generic words such as "temple" never count); paintings, maps, logos and illustrations are skipped; the content-safety screen runs on the title, tags, creator and landing page; downloads over 8 MB are refused; and EXIF, XMP, IPTC and comments (GPS and camera data) are stripped before the file is saved. The credit line shows the creator and source, for example "Asha K via flickr", with the licence and the original page link. Turn the second source off with `--no-openverse` or `OPENVERSE=0`. Optional secrets `OPENVERSE_CLIENT_ID` and `OPENVERSE_CLIENT_SECRET` raise Openverse's rate limit. Tests: `agents/test/openverse.test.mjs`.

Relevance is judged from the photo's text, not by looking at the picture, so a wrongly captioned photo can still get through. That is why the live page shows "Editor review pending" until you review it, and why the owner bar lets you edit the photo list or delete the page.
