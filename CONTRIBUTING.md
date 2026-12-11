# contributing

my github profile readme: `README.md` is what github.com/13c37 shows. it is the only doc; this file holds the rules for changing it.

## git and prs

- work on a branch, open a pr, squash-merge it (title = pr title), then delete the branch. there is no ci, so merge once the diff is checked.
- lasting decisions go into this file in the same pr that makes them.

## writing style: lowercase only

everything written in this repo is lowercase: commit messages, pr titles and bodies, issue and review comments, readmes and other docs, headings, and the github repo description.
- this includes names and acronyms: github, proxmox, ci, pr.
- keep the original case only where changing it would break something: code, identifiers (`twOpenOriginalImage`), file names and paths, commands, env vars, urls, and anything inside `backticks` or code blocks.
- commits: conventional commits, lowercase subject, e.g. `docs: add xtweaks`.

## what the readme shows

- only public repos, and only ones meant to be featured. private repos are never named or linked.
- featured and linked: `xtweaks`, `kicktweaks`. `xembed`, `xsave` and `twOpenOriginalImage` are left out on purpose: xtweaks bundles them and links each one.
- pinned on the profile: `xtweaks`, `kicktweaks`, `twOpenOriginalImage` (its stars and the furyu continuation make it the most found).
- `homelab` is mentioned as plain text only: not linked, not pinned. it stays public but isn't promoted.
- keep it short: one line on who i am, then a "currently" list. no badges, stats widgets or generated content.
- no license file: the repo holds no code.

## keeping it current

check the readme whenever a repo is created, renamed, archived, made public or made private:
1. `gh repo list 13c37 --visibility public` and compare with the readme.
2. every linked repo exists, is public and is still maintained.
3. a new public repo is either added to the readme or deliberately left out (then note it here).
4. pinned repos match the pinned list above. pins are set by hand on github.com/13c37.
