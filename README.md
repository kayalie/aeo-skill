# AEO skill for Claude

Do AEO yourself. One skill that runs the whole loop: it asks how you want to run it, builds a prompt panel from what your buyers actually ask, queries ChatGPT, Claude, Gemini and Perplexity, measures mentions, citations, recommendations and share of voice against every competitor, finds out why others get cited, then writes the fixes and reruns the same questions to show what changed.

## Use it

Paste into Claude Code:

```
Hey Claude, install the skill from https://github.com/kayalie/aeo-skill and run it for my product.
```

Or install it yourself:

```bash
/plugin marketplace add kayalie/aeo-skill
/plugin install aeo@aeo-skill
```

```bash
npx skills add kayalie/aeo-skill
```

```bash
git clone https://github.com/kayalie/aeo-skill && cp -r aeo-skill/skills/aeo ~/.claude/skills/
```

On claude.ai: zip the `skills/aeo` folder and upload it under Settings → Capabilities → Skills.

## What it asks first

Brand and domains, mode (`quick` 30 prompts · `standard` 100 × 3 runs · `deep` 300 × 3 runs · `rerun`), engines (checks which API keys you have), markets, personas and budgets, known competitors, question sources (sales calls, support tickets, Search Console), modules (technical, third-party, devtool agent test, traffic) and how far it may go (`report`, `draft`, `ship` as PRs). Saved to `aeo/config.json`, so the next run is one question.

## What it does

1. **Panel:** real buyer wording, every prompt type (best X, X vs Y, alternatives, pricing, problem, how-to), jargon vs plain language, split by persona, country and use case. Branded prompts kept out of the discovery score.
2. **Run:** every prompt on every engine with web search and the right country, repeated to smooth out randomness. Spot-check against the consumer apps, because the API is not the app.
3. **Score:** mention, citation and recommendation rate separately, position, share of voice, newly discovered competitors, questions where nobody gets recommended, every cited domain, wrong prices or invented features in branded answers.
4. **Diagnose:** why the top cited pages win, which listicles, Reddit threads, videos, G2, Capterra and GitHub pages feed the answers, AI crawler blocks in robots.txt and Cloudflare, content that needs JavaScript, server logs, canonicals.
5. **Fix:** top 10 gaps ranked by customer value, owned fixes as files or PRs, correction requests and author pitches as drafts (it never sends anything).
6. **Devtools (optional):** do coding agents recommend your SDK, can they install it from your docs alone, which outdated examples do they copy.
7. **Rerun:** same panel, diff of every metric.

## Requirements

Python 3.9+ (stdlib only) and at least one of `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY`, `PERPLEXITY_API_KEY`. A `quick` run costs around a dollar in API usage.

```bash
python3 skills/aeo/scripts/aeo.py selftest
```

MIT licensed. Made by [Enes Kayali](https://x.com/enes_kyds).
