# code-alignment — fgn v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/fgn`
- Branch at generation: main
- HEAD: c6a53fb0afaef2e7c15377ec02f378a96f0e8c8a
- Tracked files: 477
- Tracked docs markdown: 72

## Build manifests (tracked at the commit above)
- `pyproject.toml`

## Top-level layout (tracked file counts)
- `.`: 22
- `.github`: 3
- `ddd`: 27
- `docs`: 130
- `src`: 238
- `templates`: 6
- `tests`: 45
- `web`: 6

## Prior doc waves
- `docs/jira/v26.9.19`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/fgn
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
