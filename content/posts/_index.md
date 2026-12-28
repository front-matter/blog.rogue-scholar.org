---
title: Posts
# The home page lists the posts, so this section has no page of its own.
build:
  render: never
# Defaults for all posts; a post can override them. All posts cite from one
# bibliography: the Zotero library, exported with `make bibliography`.
cascade:
  - target:
      kind: page
    params:
      bibliography: bibliography/zotero.json
      csl: apa
      reference-section-title: References
      # Keep single posts out of the mobile menu.
      sidebar:
        exclude: true
---
