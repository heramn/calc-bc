# Deployment

The production site is <https://mrmckean.vercel.app>.

## Hosting

| Setting | Value |
| ------- | ----- |
| Host | [Vercel](https://vercel.com) |
| Project | `mrmckean` |
| Connected repository | [heramn/calc-bc](https://github.com/heramn/calc-bc) |
| Production branch | `main` |
| Production URL | <https://mrmckean.vercel.app> |
| Custom domain | None |

The repository has no `vercel.json`, no `package.json` and no build output directory. Vercel serves the repository root as static files, so `index.html` at the root is served at `/`.

## How releases happen

1. A change is merged or pushed to `main`.
2. Vercel's GitHub integration starts a production deployment automatically.
3. When the deployment finishes, `mrmckean.vercel.app` points to it.

Pull requests and other branches get Vercel preview deployments, depending on the project's Git settings. Use preview deployments to check a change before it reaches `main`.

## Keeping production stable

`index.html` is the whole site, and every push to `main` redeploys it. To keep production predictable:

- Change `index.html` only when a change to the site is explicitly intended, and describe the change in the pull request.
- Documentation and repository changes (Markdown files, `.github/`, `docs/`) do not change how the page behaves. They still trigger a deployment, which serves the same `index.html`.
- After a site change, open the preview deployment and test it with the checklist in [CONTRIBUTING.md](../CONTRIBUTING.md#testing-locally) before merging.

Because the project serves the repository root, other committed files such as `README.md` can also be fetched by URL from the deployment. Do not commit anything that should not be public.

## Rolling back

If a deployment is bad, use **Instant Rollback** in the Vercel dashboard to promote the previous production deployment. Then revert the commit on `main` so the repository matches what is live.

## Things not to commit

- `.vercel/`. The Vercel CLI creates this folder when a directory is linked to a project. It is listed in `.gitignore`.
- Tokens, environment files or other secrets. The site needs none.
