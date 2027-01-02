# AI_CONTEXT
type: public sanitized distribution of original GitHub Release Monitor; no private production source.
source: local full Worker is outside repo at `../github-release-monitor-md3.js`; sync only with `../sync_to_repo.py`, never reverse-copy into private source or production.
production: local private `../deploy_ghrm.py` only; this repo's Wrangler/Deploy button is for other deployments.
edit: preserve single-file Worker, D1 binding `DB`, zero runtime dependencies, public cron `*/5 * * * *`, Node `>=22.12.0`.
security: no LOCAL GUARD/private monitor names/real domains/account IDs/API keys/real screenshots; examples use public repos/example.com/fake metrics.
fork_sync: main only, fast-forward only; divergence fails; no force-push, no auto-deploy; source repo skips scheduled job.
test_before_public_push: `node --check index.js`; local full-source backend/UI tests listed in `../AGENTS.md` when relevant; inspect `git diff` and generated screenshots for privacy.
