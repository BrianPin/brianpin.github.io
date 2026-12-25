# Learning Notes and Docs

Brian Pin's personal blog: <https://brianpin.github.io/>

Built with [Hugo](https://gohugo.io/) 0.138.0 (extended) and the
[Today I Learned](https://github.com/michenriksen/hugo-theme-til) theme v0.6.0, copied into `themes/til`.

## Writing

```sh
npm install                              # once
hugo new posts/my-topic/index.md         # long posts
hugo new notes/my-topic/index.md         # short notes
npm run dev                              # preview, drafts included
```

Put images next to `index.md`. Remove `draft: true` when a page is ready to publish.

| Front matter | Effect |
|---|---|
| `categories: ["java"]` | Groups related pages |
| `summary: "..."` | TL;DR box on the page, and the text shown in lists |
| `math: true` | Renders `$...$` and `$$...$$` |
| `toc: true` | Adds a table of contents |
| `comments: false` | Hides the comment box |

Link pages with `{{< backlink "my-topic" "link text" >}}` to connect them in the content graph.

## Deployment

Pushing to `master` runs `.github/workflows/github-pages.yaml`. The repository's Pages source must be
set to "GitHub Actions".
