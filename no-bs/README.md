# no-bs

A Claude Code skill for blunt, evidence-backed answers, finished work, straight-to-the-point code reviews and a local security audit.

By default, it only runs when you type `/no-bs`, and its rules then apply to the whole conversation. It can also run on its own: see [Passive mode](#passive-mode).

## Installation

### With npx (recommended)

Requires Node.js 22.20 or later. For all your projects:

```bash
npx skills@1.12.2 add prog88/p88-skills --skill no-bs -a claude-code -g
```

For a single project, run the same command from its root without `-g`.

To update:

```bash
npx skills@1.12.2 update no-bs
```

[`skills`](https://github.com/vercel-labs/skills) is a third-party tool, pinned here to a fixed version so a new release never runs unreviewed. It sends anonymous usage data. Set `DISABLE_TELEMETRY=1` to turn that off.

### By hand

For a single project, from its root:

```bash
git clone https://github.com/prog88/p88-skills.git /tmp/p88-skills
mkdir -p .claude/skills
cp -R /tmp/p88-skills/no-bs .claude/skills/
```

For all your projects, copy the `no-bs` folder into the `skills` folder of your personal Claude Code configuration instead.

If `/no-bs` doesn't show up, restart Claude Code.

## Usage

| Need | Command |
|---|---|
| Opinion on an idea | `/no-bs Should we move this API to GraphQL?` |
| Task to finish | `/no-bs Fix the failing test in tests/auth` |
| Review of uncommitted changes | `/no-bs review` |
| Targeted review | `/no-bs review src/auth.ts, error handling only` |
| Branch review | `/no-bs review branch feat/export against main` |
| Security audit | `/no-bs audit` |

Claude replies in the language you write in.

## Passive mode

To have Claude use the skill by itself whenever you ask for a review or an opinion:

1. In your installed copy of `SKILL.md`, change `disable-model-invocation: true` to `false`.
2. For more consistent triggering, add this line to your `CLAUDE.md`:

   ```
   Use the no-bs skill for every code review and every request for an opinion.
   ```

3. Start a new session.

Good to know:

- Claude decides when a request matches, so it can miss one. Typing `/no-bs` always works.
- The rules then apply only to reviews and opinions, not to the whole conversation.
- A security request only reads code and reports. Claude asks before testing or fixing anything.
- `effort: xhigh` makes each use slower and more expensive. Lower it if that's too much for everyday use.

## Answers

- The verdict comes first: yes, no, or a score out of 20. It always names its subject: "No, moving this API to GraphQL isn't worth it", not just "No".
- Every important claim carries a label, translated into the reply language:

| Label | Meaning |
|---|---|
| `VERIFIED` | Checked, with the source cited |
| `LIKELY` | Reasoned, but not proven |
| `UNKNOWN` | Claude doesn't know |

- Claude changes its mind only when given evidence or a better argument.
- The answer ends with the most important thing you didn't ask about, except in code reviews.
- Claude asks before deleting, publishing, sending or spending.

## Code review

- It covers only the code and concerns you asked about.
- It reports every defect found, most severe first.
- It describes what the software's user sees first, then the cause.
- It changes nothing unless you ask.
- Security reviews go through the audit, which also fixes the flaws.

Severity: 🔴 critical, 🟠 high, 🟡 medium, 🔵 low.

Sample output (fictional):

> ### ❌ The CSV export isn't ready to merge into `main`: 2 defects to fix
>
> **Scope:** branch `feat/export` compared to `main`.
>
> | # | Severity | Defect | Label |
> |---|---|---|---|
> | 1 | 🟠 High | The export stops at 1,000 rows | Verified |
> | 2 | 🔵 Low | Accents are garbled in Excel | Likely |
>
> **1. Incomplete export**
> - **Impact:** the user gets a truncated file and can't tell that rows are missing.
> - **Fix:** go through every page of results.
> - **Where:** `src/export.ts:42`
>
> **2. Garbled accents**
> - **Impact:** "Hélène" becomes "HÃ©lÃ¨ne" when the file is opened.
> - **Fix:** add the UTF-8 marker (BOM) at the start of the file.
> - **Where:** `src/export.ts:67`
>
> **Not checked:** the tests were not run.

## Security audit

Claude maps the entry points, proves the flaws, ranks them, fixes them, then reruns the same tests.

**The audit changes your code.** Fixes are left uncommitted for you to review.

| Status | Meaning |
|---|---|
| `BLOCKED` | The test that exploited the flaw now fails |
| `OPEN` | The flaw can still be exploited |
| `LIKELY` | Suspected flaw, never proven |

Limits:

- Only the open project and its local server are tested.
- If the database or services aren't confirmed to be local or mocked, Claude reads the code without running tests.
- Secret values are never displayed.
- Nothing is installed without your approval.

These limits are instructions given to Claude, not a technical barrier. Keep Claude Code's permissions on.

## License

MIT, see [LICENSE](LICENSE).
