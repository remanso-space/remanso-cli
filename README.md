# Remanso CLI

> [!NOTE]
> Remanso CLI is a fork from [Sequoia](https://sequoia.pub) made by [Steve Dylan](https://pds.ls/at://stevedylan.dev)

<!-- ![cover](https://sequoia.pub/og.png) -->

A CLI for publishing [Remanso notes](https://remanso.space) alongside [Standard.site](https://standard.site) documents to the [AT Protocol](https://atproto.com).

> [!NOTE]
> [Visit the docs for more info](https://sequoia.pub)

## Quickstart

Install the CLI

```bash
pnpm i -g remanso-cli
```

Authorize

```bash
remanso auth
```

Initialize in your blog repo

```bash
remanso init
```

Publish your posts

```bash
remanso publish
```

Inject link tags for verification (optional)

```bash
remanso inject
```

[Full documentation](https://sequoia.pub)

## Action

The repo is also a composite action that runs `remanso sync`, `remanso publish`, then commits the updated frontmatter of `*.pub.md` files back.

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0
- uses: remanso-space/remanso-cli@main
  with:
    identifier: ${{ secrets.ATP_IDENTIFIER }}
    app-password: ${{ secrets.ATP_APP_PASSWORD }}
    pds-url: ${{ vars.PDS_URL }}
```

Inputs: `identifier`, `app-password`, `pds-url`, `force`, `commit-back` (default `true`), `push-url` and `working-directory`.

### Running from a pull mirror

On Gitea Actions, the action is at `https://git.apoena.dev/remanso-space/remanso-cli@main`. When the notes repo there is a pull mirror of GitHub, `origin` is read-only, so set `push-url` to the writable remote:

```yaml
    push-url: https://x-access-token:${{ secrets.GH_NOTES_TOKEN }}@github.com/<owner>/notes.git
```

The commit-back then fetches that remote's branch, rebases onto it and pushes there, retrying once if the push is rejected. Its `[skip ci]` message keeps the next mirror sync from starting another run. Without `push-url`, it runs `git push` to `origin`.

## Local Development

Make sure [Bun](https://bun.com) is installed

Clone the git repo and install dependencies

```bash
git clone git@tangled.org:stevedylan.dev/sequoia
cd sequoia
bun install
```

Move into `packages/cli` and build/test

```bash
cd packages/cli
bun dev
```

## License

MIT

## Contact

[ATProto](https://pds.ls/at://stevedylan.dev)
[Email](mailto:contact@stavedylan.dev)
