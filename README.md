# Alby QA Claude Skills

Claude skills for software testing.

## feature-test-cases

Tests a released feature with Claude in Chrome. It writes the test cases, runs them, verifies the results and drafts the bug report.

### What you need

- Requirement document
- Developer's context document (what changed, affected areas, roles, known limits)
- Test URL, roles, test accounts and test data
- Hours available

### How it works

1. **Collect inputs** and list open questions.
2. **Write cases** with priorities (P1 to P3). You review and approve them.
3. **Run and verify** each case in Chrome.
4. **Hand over** the failed, manual, blocked and passed cases.
5. **Report** bugs you have confirmed.
6. **Retest** after fixes.

### Safety rules

- Runs only in the test environment you name
- You sign in; Claude never types passwords
- No real messages or payments
- Nothing is marked Pass unless observed

## Installation

For Claude Code:

```bash
git clone https://github.com/albyjacobmartin/alby-qa-claude-skills.git ~/.claude/skills/feature-test-cases
```

## Usage

Ask Claude to test a feature and share both documents.
