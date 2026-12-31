# Eloquent Aardvark

A blog built with Jekyll and the Minima theme for GitHub Pages.

## Local preview

Install Ruby and Bundler, then run:

```sh
bundle install
bundle exec jekyll serve
```

Open the address printed by Jekyll (normally <http://127.0.0.1:4000/>).

## Writing and publishing

Add Markdown posts to `_posts/` using the filename
`YYYY-MM-DD-title.md` and front matter such as:

```yaml
---
layout: post
title: "Post title"
date: 2026-12-31 00:00:00 +0000
---
```

Push changes to the publishing branch and configure GitHub Pages in the
repository settings to deploy from that branch's root. The site is intended
for <https://eloquent-aardvark.github.io/>.

## License

Unless otherwise noted, prose is licensed under
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).
Code, including code snippets in posts, is licensed under the [MIT License](LICENSE).
Third-party material remains subject to its own license.
