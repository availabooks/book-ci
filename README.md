# book-ci

Builds and publishes an [AvailaBooks](https://availabooks.com) book from its GitHub repository, so an author never needs pandoc, wrangler or a Cloudflare account on their own computer.

- A push to the book's `manuscript` branch publishes it to `availabooks.com/<slug>/`.
- Running the workflow on any other branch (from the Actions tab, or `gh workflow run publish.yml --ref <branch>`) stages an unlisted preview at `<branch>.book-<slug>.pages.dev`.
- The run uses the GitHub Actions minutes of whoever owns the book's repository. It's free for public repositories.

## Using it in a book

1. Add `.github/workflows/publish.yml` to the book (or run `availabooks ci setup`):

   ```yaml
   name: Publish
   on:
     push:
       branches: [manuscript]
     workflow_dispatch:
   concurrency:
     group: publish-${{ github.ref }}
     cancel-in-progress: true
   permissions:
     contents: read
     id-token: write
   jobs:
     publish:
       uses: availabooks/book-ci/.github/workflows/publish.yml@v1
   ```

2. A book owner links the repository to the book: `availabooks ci link` (it defaults to the book's GitHub origin), or `availabooks ci link owner/repo`.
3. Push to `manuscript`. The run's summary shows the URL.

To stage every draft automatically, add `"draft-*"` to `branches`. Each push then uses build minutes.

The repository's `config.json` must have an `appSlug`. A book that isn't listed on availabooks.com yet publishes to `book-<slug>.pages.dev` until a superuser lists it once.

## How it stays safe

The workflow has two jobs, so the book's own content never runs where a credential exists:

| Job | Can see | Does |
|---|---|---|
| `build` | the book (read-only), no tokens | Runs `availabooks ci-build`: `check`, then the same build the author tools use, with pinned pandoc and pandoc-crossref, all checksummed |
| `deploy` | the built site, a GitHub OIDC token | Asks the AvailaBooks app for a 10-minute Cloudflare token, uploads with wrangler, refreshes the listing |

The app (`POST /api/ci/books/:slug/deploy-token` in `availabooks/app`) checks the run's OIDC token before answering:

- It was issued by GitHub for `https://app.availabooks.com`.
- The job is **this** workflow file, from `main` or a `vN` tag. A copy of the workflow in another repository gets nothing.
- It ran on a GitHub-hosted runner, not a self-hosted one.
- The repository is the one linked to the book, and has the same numeric id as on the first run. A deleted and re-created repository with the same name is refused.
- It was triggered by `push` or `workflow_dispatch` on a branch: `manuscript` goes to production, any other branch except `main` to a preview.

The app decides the Pages project (`book-<slug>`) itself; nothing in the book's `config.json` can point a deploy elsewhere. The deploy job also removes `_worker.js`, `functions/` and `_routes.json`, so a book can only ever be static files.

Caveat: Cloudflare can't scope a Pages token to one project, so the token the deploy job gets could write any Pages project on the account. Only code in this repository ever holds it. Keeping non-book Pages projects on a separate Cloudflare account limits that further.

## Releasing

- **CLI:** in `availabooks/book-tools`, `cd author/cli && npm run bundle`. Attach `dist/availabooks.cjs` to a new `cli-<version>` release here, then update `CLI_URL` and `CLI_SHA256` (`shasum -a 256 availabooks.cjs`) in the workflow.
- **pandoc:** update `PANDOC_*` and `CROSSREF_*` together. pandoc-crossref must be the release built for that exact pandoc.
- **Workflow:** merge to `main`, then move the `v1` tag (`git tag -f v1 && git push -f origin v1`). Book repos pin `@v1`. Breaking changes get `v2`.

The app accepts runs from `main` and any `vN` tag, so only people who can push to this repository can change what publishes books.
