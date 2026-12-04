# book-ci

Builds and publishes an [AvailaBooks](https://availabooks.com) book from its GitHub repository, so an author never needs pandoc, wrangler or a Cloudflare account on their own computer.

- A push to the book's `manuscript` branch publishes it to `availabooks.com/<slug>/`. `availabooks publish` does this: it merges the author's draft, pushes, and waits for the run.
- A push to a `stage-<name>` branch stages an unlisted preview at `stage-<name>.book-<slug>.pages.dev`. `availabooks stage` pushes the author's draft there and waits for the URL.
- A production run also publishes the book's interview practice pages (`interviews/*.md`) to EPIC, as `availabooks publish` does.
- The run's last job reports the result to the AvailaBooks app, which is how the author tools learn the URL without a GitHub sign-in of their own. When the build fails, the report says why (check errors first, up to 30 lines), so the author's AI or CLI can fix it without opening the run.
- The run uses the GitHub Actions minutes of whoever owns the book's repository. It's free for public repositories.

## Using it in a book

1. Add `.github/workflows/publish.yml` to the book (or run `availabooks ci setup`):

   ```yaml
   name: Publish
   on:
     push:
       branches: [manuscript, "stage-*"]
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

Ordinary draft saves don't trigger a run, so they use no build minutes.

The repository's `config.json` must have an `appSlug`. A book that isn't listed on availabooks.com yet publishes to `book-<slug>.pages.dev` until a superuser lists it once.

## How it stays safe

The book's own content only ever runs in the `build` job, which holds no credential:

| Job | Can see | Does |
|---|---|---|
| `build` | the book (read-only), no tokens | Runs `availabooks ci-build`: `check`, then the same build the author tools use, with pinned pandoc and pandoc-crossref, all checksummed. Also renders the interviews to HTML and writes a report of problems |
| `deploy` | the built site and rendered interviews, a GitHub OIDC token | Asks the AvailaBooks app for a 10-minute Cloudflare token, uploads with wrangler, refreshes the listing. On production, asks the app for a 15-minute EPIC grant and sends each interview to EPIC |
| `report` | the build's report (only if it failed), a GitHub OIDC token | Tells the app whether the run deployed (and where) or failed (and why), for the author tools waiting on it |

The deploy and report jobs treat what the build produced as data: files to upload or send, never code to run.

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
