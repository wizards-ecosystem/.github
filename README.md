<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/ecosystem/ecosystem-logo-dark.png">
    <img src="brand/ecosystem/ecosystem-logo.png" alt="The Wizard's Ecosystem" width="420">
  </picture>
</h1>

`.github`, organization defaults.

This repository is **public** and does two jobs.

## 1. The organization profile

[`profile/README.md`](profile/README.md) renders at
[github.com/wizards-ecosystem](https://github.com/wizards-ecosystem) for everyone.

The member-only counterpart lives in the separate **private** `.github-private`
repository, at the same `profile/README.md` path. Organization members see that one;
everyone else sees this one. Keep the public page honest and the private page useful.
They are two different documents, not two versions of one.

## 2. Organization-wide defaults

GitHub falls back to the files here for any repository in the organization that does not
have its own. A repository's own copy always wins.

Project-specific contribution guides, security policies and templates stay in their
own repositories. Check that repository before relying on a default. The effective
policy follows GitHub's [community health file precedence](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file).

The public profile links to current releases rather than duplicating a version
inventory. Keep its capabilities, supported platforms and installation paths aligned
with each project's README and release notes. Only public facts belong there; private
plans, research and the project inventory stay in `.github-private`.

## Also here

[**`BRAND.md`**](BRAND.md) holds the naming model, visual direction, voice, and status
vocabulary. The production artwork, semantic tokens, usage rules, provenance, and pinned
build live in [**`brand/`**](brand/). Together they are the authority; where a repository
disagrees, the repository is out of date.

The local 500 x 500 organization-avatar export is
[`brand/ecosystem/ecosystem-avatar.png`](brand/ecosystem/ecosystem-avatar.png). Creating
the file does not upload it to GitHub; that remains an organization-settings action.
