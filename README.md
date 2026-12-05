# Solid Apps

Source for <https://kezipe.github.io>, built with [Hugo](https://gohugo.io).

## Local preview

```sh
brew install hugo
hugo server        # http://localhost:1313, rebuilds on save; add -D to include drafts
```

## Writing a post

```sh
hugo new content posts/2026/my-post-title.md
```

The filename becomes the URL slug, and the `date` in front matter sets the
`/YYYY/MM/DD/` part of the URL, so keep the date once a post is published.
Remove `draft: true` to publish.

Front matter options:

- `math: true` loads MathJax. Use `\( … \)` for inline math and `$$ … $$` on
  their own lines for display math.
- `{{< gist ID >}}` embeds a GitHub gist.

## Deployment

Pushing to `main` runs `.github/workflows/deploy.yml`, which builds the site
with the Hugo version pinned there and publishes it to GitHub Pages. Update
`HUGO_VERSION` in that file when you upgrade Hugo locally.
