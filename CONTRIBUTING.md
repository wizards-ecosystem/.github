# Contributing

**This is the organization-wide default.** A repository with its own `CONTRIBUTING.md`
overrides it. Wizzy, Bedrock, Lyre, Brush, and Pick each have one, and theirs governs.

## Before you write code

**Read the project's status and its decision records.** Where a project keeps decision
records, an accepted decision outranks its README. A change that contradicts one needs a
new decision record before it needs a pull request.

**Check the project's scope.** The tools here are kept small on purpose. A fix or a
simplification is welcome without asking. Open an issue before you write a new feature.

## The standards that apply everywhere

- **Claims name their evidence.** If a change makes a project guarantee something, the
  change says how that is known. Wording never outruns what is retained.
- **Status words mean one thing.** *Experimental*, *working*, *maintained*, *specified*,
  *shelved*. See [BRAND.md](BRAND.md).
- **Conformance corpora are checked both ways.** Where a project pins its specification
  with a corpus, the checker fails when spec and corpus disagree in *either* direction.
  Update both.
- Match the surrounding code: its naming, its comment density, its idiom.
- Match the surrounding prose too. [BRAND.md](BRAND.md) has the voice rules, and they
  apply to READMEs, error messages, and commit messages alike.

## Naming

Product names and their written forms are fixed in [BRAND.md](BRAND.md). In short: every
project except Wizards Helm is **The Wizard's ___** in full on first mention and the bare
word afterwards, Wizzy is the language that The Wizard's Ink produces, and `wizards-*` is
a repository namespace that never appears as a display name.

## Pull requests

Contributors work through pull requests. Public repositories require review and their
applicable application checks. The owner may commit directly to `main` through the
administrator exception; repository validation, licenses, and attribution still apply.
Documentation and artwork changes need relevant file and visual checks, without tests
that freeze banner filenames, palette values, punctuation, or decorative layout.

Say what changed and why, name the decision record or issue it serves, and state what you
ran to check it. If a status word or a guarantee changed, say so explicitly. Those are the
edits that need the most scrutiny.
