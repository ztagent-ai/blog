# ZTAgent.ai Agent Security Blog

The site uses Markdown and GitHub Pages. It serves static articles, an Atom feed and a sitemap. The website, product, accounts and daily news run separately.

## Publish a post

1. [Create a file in the posts folder](https://github.com/ztagent-ai/blog/new/main/docs/_posts). Name it `YYYY-MM-DD-short-title.md`. Keep the date in the filename and header the same. The last part of the filename becomes the article URL.
2. Use the template below. Choose **Preview** in GitHub to check basic formatting. The site adds the title and byline.
3. Commit to a new branch and open a pull request. Review the rendered text, sources and links, then merge to `main`. Check the deployment under **Actions**. The index, feed and sitemap update together.

```markdown
---
title: "Check permissions before a tool call"
date: "2026-12-17"
category: "Engineering"
author: "ZTAgent.ai"
summary: "A checklist for reviewing the permissions an agent needs."
---

Start with the action the agent intends to take.

## Check the request

- Identify the caller.
- Match the requested action to the allowed scope.
```

Put images in `docs/assets/` and link them with `![Short description]({{ '/assets/example.png' | relative_url }})`. Use full HTTPS links for external sources. Link to a post with `[Article title]({% post_url 2026-09-20-agentic-safety-enforceable-boundaries %})`.

**All committed files and branches are public.** Keep private drafts, personal data, keys and internal material outside the repository. A future date hides a post from the site until the next build on or after that date. A date alone does not schedule a build.

## Optional local preview

With Ruby 3.3 and Bundler installed, run these commands from the repository root.

```sh
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve --safe --source docs --config docs/_config.yml,local.yml --host 127.0.0.1 --port 3356
```

Open [the local preview](http://127.0.0.1:3356/). The hosted site builds from `main` in `/docs`. Revert a merged change in GitHub to roll it back.
