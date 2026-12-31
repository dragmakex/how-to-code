# How To Code

[How To Code](SKILL.md) is a skill for software design, implementation, and code review.

## Install in Claude Code

Run this in a POSIX shell at the repository root. The symlink keeps the skill and its [handbook](swe-principles/README.md) together.

```sh
(
	skills="${HOME:?}/.claude/skills"
	dest="$skills/how-to-code"
	if [ ! -f SKILL.md ] || [ ! -f swe-principles/README.md ]; then
		printf 'Run this from the How To Code repository root.\n' >&2
		exit 1
	fi
	if [ -e "$dest" ] || [ -L "$dest" ]; then
		printf '%s already exists. Nothing changed.\n' "$dest"
	else
		mkdir -p "$skills" && ln -s "$PWD" "$dest"
	fi
)
```

Keep the checkout in place. Moving it breaks the link.

## Review a change

Restart Claude Code in your project. For a change to a CSV importer, try this prompt:

> Use how-to-code to review my diff. If row 50 fails, which rows stay in the database? Show me a test that catches duplicate rows on retry.

## Use the handbook

For small changes, follow your project's code and docs. For more detail, start with the [field guides](swe-principles/fields/). Use a [stack guide](swe-principles/stacks/) only if it matches your project.

Before handoff, use the [checklist](swe-principles/checklists/) for implementation, review, or release.

## Extend the handbook

Keep `SKILL.md` short. Put detailed guidance in the handbook. Credit new sources in [PROVENANCE.md](swe-principles/PROVENANCE.md). Leave the [Effect and TanStack baseline](swe-principles/stacks/effect-tanstack-baseline/) unchanged.
