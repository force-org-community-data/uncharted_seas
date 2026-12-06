# Using this repo with Force Org

Force Org points at no data source by default. Players add the sources they want.

1. Open Sources in the app's settings.
2. Add the repo address:

```
github.com/force-org-community-data/uncharted_seas
```

3. To pin a version, add a tag or branch:

```
github.com/force-org-community-data/uncharted_seas@v1.0.0
github.com/force-org-community-data/uncharted_seas@my-branch
```

A tag or branch applies to the whole repo. Without a ref the default branch is used. Pin a tag for stable lists; use a branch to try a pull request's changes before it merges.

## Serve your working copy

To try changes before pushing them, serve the repo over HTTP:

```bash
npm run run-local
```

It serves the repo root at `http://localhost:8080`, with CORS allowed and caching off so every reload reads the files fresh. To use another port, set `PORT`:

```bash
PORT=9000 npm run run-local
```

Or pass it through npm: `npm run run-local -- -p 9000`. Without either, the server takes 8080, or the next free port if 8080 is in use; the address it prints is the one to use.

## Load errors

If a file fails to load, the whole source is refused with the error shown; run `npm run validate` locally to find it.

Extensions (`extends`) validate with the CLI but the app ignores them for now, and a source that provides no game is refused.
