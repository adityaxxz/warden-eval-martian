# Warden eval fork

A fork of the upstream project, used only to evaluate Warden (an agent that fixes breaking
changes in major dependency upgrades). The default branch `eval-base` is upstream at
`dfae74cf1162ff9aeb812d568bcdb62e65ad597c`, the commit before the maintainer upgraded `@notionhq/client`. Renovate proposes that upgrade;
Warden's fixes go to `warden/*` branches and are scored against the project's own build and
tests. No pull requests are opened here (`.warden/policy.yaml`). The upstream project and its
licence are unchanged; see the original repository for the real history.
