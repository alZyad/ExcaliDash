# zdraw

`zdraw` = the latest upstream [ExcaliDash](https://github.com/ZimengXiong/ExcaliDash) release + a few patch commits on top. Deployed to https://zdraw.duckdns.org.

## Patch commits

One atomic commit per patch, on top of the upstream release tag:

1. `fix(editor)`: stop trackpad pan freeze and page bounce
2. `perf(dashboard)`: stale-while-revalidate list and raster thumbnails (`frontend/public/zcache.js`)
3. `ci`: the `zdraw` workflow
4. `e2e`: Playwright uses the installed Google Chrome locally
5. `docs`: this file

Change a patch: amend its commit, then `git push --force-with-lease origin zdraw`.

## Auto-update

`.github/workflows/zdraw.yml`, daily at 04:17 UTC:

- New upstream release → patches rebased onto it → force-push `zdraw` → build check.
- Conflict or failed build → `[zdraw-bot]` issue → a Claude job fixes it and pushes. Stops after 2 open bot issues.
- Run it now: `gh workflow run zdraw -R alZyad/ExcaliDash`.

## Deploy

The VPS pulls from this repo; nothing pushes to it.

| Trigger | When | Deploys |
| ------- | ---- | ------- |
| Schedule | 1st, 11th, 21st at 05:17 UTC | latest `zdraw`, if it changed |
| `deploy-*` tag | within ~5 min, plus ~3 min build | the tagged commit |

```bash
t=deploy-$(date +%F-%H%M)
git tag "$t" <commit> && git push origin "$t"
```

- Use a new tag name each time: a name already seen is ignored.
- Several new tags at once: only the highest (`sort -V`) deploys.
- Build or health check fails: the previous version stays live.
- The next scheduled run moves back to the latest `zdraw`.
- Tag pushes don't trigger the workflow.
- Logs on the VPS: `~/excalidash/deploy.log`.
