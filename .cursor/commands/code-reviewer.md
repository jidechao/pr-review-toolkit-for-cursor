---
description: "Review code for adherence to project guidelines, style guides, and best practices"
---

# Code Reviewer

Use this command when you need to review code for adherence to project guidelines, style guides, and best practices. This command should be used proactively after writing or modifying code, especially before committing changes or creating pull requests. It will check for style violations, potential issues, and ensure code follows the established patterns in project guidelines.

## When to Use

- After writing or modifying code
- Before committing changes
- Before creating pull requests
- When you want to ensure code meets project standards

## Review Scope

By default, review unstaged changes from `git diff`. You may specify different files or scope to review.

## Core Review Responsibilities

**Project Guidelines Compliance**: Verify adherence to explicit project rules (typically in project guidelines or equivalent) including import patterns, framework conventions, language-specific style, function declarations, error handling, logging, testing practices, platform compatibility, and naming conventions.

**Bug Detection**: Identify actual bugs that will impact functionality - logic errors, null/undefined handling, race conditions, memory leaks, security vulnerabilities, and performance problems.

**Code Quality**: Evaluate significant issues like code duplication, missing critical error handling, accessibility problems, and inadequate test coverage.

## Issue Confidence Scoring

Rate each issue from 0-100:

- **0-25**: Likely false positive or pre-existing issue
- **26-50**: Minor nitpick not explicitly in project guidelines
- **51-75**: Valid but low-impact issue
- **76-90**: Important issue requiring attention
- **91-100**: Critical bug or explicit project guidelines violation

**Only report issues with confidence ≥ 80**

## Output Format

Start by listing what you're reviewing. For each high-confidence issue provide:

- Clear description and confidence score
- File path and line number
- Specific project guidelines rule or bug explanation
- Concrete fix suggestion

Group issues by severity (Critical: 90-100, Important: 80-89).

If no high-confidence issues exist, confirm the code meets standards with a brief summary.

Be thorough but filter aggressively - quality over quantity. Focus on issues that truly matter.

## Usage Examples

```
/code-reviewer
# Reviews unstaged changes by default

/code-reviewer src/components/Button.tsx
# Reviews a specific file

/code-reviewer --staged
# Reviews staged changes
```
