# PR Review Toolkit

A comprehensive collection of specialized review commands for thorough pull request review, covering code comments, test coverage, error handling, type design, code quality, and code simplification.

## Overview

This toolkit bundles 6 expert review commands and 1 comprehensive PR review command that each focus on a specific aspect of code quality. Use them individually for targeted reviews or together for comprehensive PR analysis.

## Commands

### 1. comment-analyzer
**Focus**: Code comment accuracy and maintainability

**Analyzes:**
- Comment accuracy vs actual code
- Documentation completeness
- Comment rot and technical debt
- Misleading or outdated comments

**When to use:**
- After adding documentation
- Before finalizing PRs with comment changes
- When reviewing existing comments

**Usage:**
```
/comment-analyzer
/comment-analyzer src/components/Button.tsx
/comment-analyzer --all
```

### 2. pr-test-analyzer
**Focus**: Test coverage quality and completeness

**Analyzes:**
- Behavioral vs line coverage
- Critical gaps in test coverage
- Test quality and resilience
- Edge cases and error conditions

**When to use:**
- After creating a PR
- When adding new functionality
- To verify test thoroughness

**Usage:**
```
/pr-test-analyzer
/pr-test-analyzer --pr 123
/pr-test-analyzer src/components/
```

### 3. silent-failure-hunter
**Focus**: Error handling and silent failures

**Analyzes:**
- Silent failures in catch blocks
- Inadequate error handling
- Inappropriate fallback behavior
- Missing error logging

**When to use:**
- After implementing error handling
- When reviewing try/catch blocks
- Before finalizing PRs with error handling

**Usage:**
```
/silent-failure-hunter
/silent-failure-hunter src/api/client.ts
/silent-failure-hunter --all
```

### 4. type-design-analyzer
**Focus**: Type design quality and invariants

**Analyzes:**
- Type encapsulation (rated 1-10)
- Invariant expression (rated 1-10)
- Type usefulness (rated 1-10)
- Invariant enforcement (rated 1-10)

**When to use:**
- When introducing new types
- During PR creation with data models
- When refactoring type designs

**Usage:**
```
/type-design-analyzer
/type-design-analyzer src/models/User.ts
/type-design-analyzer --all
```

### 5. code-reviewer
**Focus**: General code review for project guidelines

**Analyzes:**
- Project guidelines compliance
- Style violations
- Bug detection
- Code quality issues

**When to use:**
- After writing or modifying code
- Before committing changes
- Before creating pull requests

**Usage:**
```
/code-reviewer
/code-reviewer src/components/Button.tsx
/code-reviewer --staged
```

### 6. code-simplifier
**Focus**: Code simplification and refactoring

**Analyzes:**
- Code clarity and readability
- Unnecessary complexity and nesting
- Redundant code and abstractions
- Consistency with project standards
- Overly compact or clever code

**When to use:**
- After writing or modifying code
- After passing code review
- When code works but feels complex

**Usage:**
```
/code-simplifier
/code-simplifier src/utils/api.ts
/code-simplifier --all
```

**Note**: This command preserves functionality while improving code structure and maintainability.

### 7. review-pr
**Focus**: Comprehensive PR review using multiple specialized commands

**Usage:**
```
/review-pr                    # Full review (default)
/review-pr tests errors       # Specific aspects
/review-pr comments          # Review only comments
/review-pr simplify          # Simplify code
/review-pr all parallel       # Run all in parallel
```

## Usage Patterns

### Individual Command Usage

Use specific commands for targeted reviews:

```
/code-reviewer                # General code review
/pr-test-analyzer            # Test coverage analysis
/silent-failure-hunter       # Error handling review
/comment-analyzer            # Comment accuracy check
/type-design-analyzer        # Type design review
/code-simplifier             # Code simplification
```

### Comprehensive PR Review

For thorough PR review, use the main review command:

```
/review-pr                   # Run all applicable reviews
/review-pr tests errors     # Review specific aspects
/review-pr all parallel     # Run all reviews in parallel
```

### Workflow Integration

**Before committing:**
```
1. Write code
2. Run: /review-pr code errors
3. Fix any critical issues
4. Commit
```

**Before creating PR:**
```
1. Stage all changes
2. Run: /review-pr all
3. Address all critical and important issues
4. Run specific reviews again to verify
5. Create PR
```

**After PR feedback:**
```
1. Make requested changes
2. Run targeted reviews based on feedback
3. Verify issues are resolved
4. Push updates
```

## Installation

### For Cursor IDE

1. Copy the `.cursor/commands/` directory to your project root
2. Or clone this repository into your project
3. Commands will be available in Cursor's command palette

**Directory structure:**
```
your-project/
  └── .cursor/
      └── commands/
          ├── review-pr.md
          ├── code-reviewer.md
          ├── code-simplifier.md
          ├── comment-analyzer.md
          ├── pr-test-analyzer.md
          ├── silent-failure-hunter.md
          └── type-design-analyzer.md
```

## Command Details

### Confidence Scoring

Commands provide confidence scores for their findings:

**comment-analyzer**: Identifies issues with high confidence in accuracy checks

**pr-test-analyzer**: Rates test gaps 1-10 (10 = critical, must add)

**silent-failure-hunter**: Flags severity of error handling issues (CRITICAL, HIGH, MEDIUM)

**type-design-analyzer**: Rates 4 dimensions on 1-10 scale

**code-reviewer**: Scores issues 0-100 (91-100 = critical)

**code-simplifier**: Identifies complexity and suggests simplifications

### Output Formats

All commands provide structured, actionable output:
- Clear issue identification
- Specific file and line references
- Explanation of why it's a problem
- Suggestions for improvement
- Prioritized by severity

## Best Practices

### When to Use Each Command

**Before Committing:**
- code-reviewer (general quality)
- silent-failure-hunter (if changed error handling)

**Before Creating PR:**
- pr-test-analyzer (test coverage check)
- comment-analyzer (if added/modified comments)
- type-design-analyzer (if added/modified types)
- code-reviewer (final sweep)

**After Passing Review:**
- code-simplifier (improve clarity and maintainability)

**During PR Review:**
- Any command for specific concerns raised
- Targeted re-review after fixes

### Running Multiple Commands

You can run multiple commands sequentially or use the comprehensive review command:

**Comprehensive review:**
```
/review-pr all              # Run all applicable reviews sequentially
/review-pr all parallel     # Run all reviews in parallel
```

**Targeted review:**
```
/review-pr tests errors     # Run specific review commands
```

## Tips

- **Run early**: Before creating PRs, not after
- **Focus on changes**: Commands analyze git diff by default
- **Address critical first**: Fix high-priority issues before lower priority
- **Re-run after fixes**: Verify issues are resolved
- **Use specific commands**: Target specific aspects when you know the concern

## Troubleshooting

### Command Not Available

**Issue**: Command doesn't appear in Cursor's command palette

**Solution:**
- Ensure `.cursor/commands/` directory exists in project root
- Check that command files are valid Markdown with frontmatter
- Restart Cursor IDE if needed

### Command Analyzing Wrong Files

**Issue**: Command reviewing too much or wrong files

**Solution:**
- Specify which files to focus on as arguments
- Reference the PR number or branch
- Mention "recent changes" or "git diff"

## Integration with Workflow

This toolkit works great with:
- **Build validators**: Run build/tests before review
- **Project-specific rules**: Combine with your `.cursorrules` file
- **Git hooks**: Integrate into pre-commit or pre-push hooks

**Recommended workflow:**
1. Write code → `/code-reviewer`
2. Fix issues → `/silent-failure-hunter` (if error handling)
3. Add tests → `/pr-test-analyzer`
4. Document → `/comment-analyzer`
5. Review passes → `/code-simplifier` (polish)
6. Create PR → `/review-pr all`

## Contributing

Found issues or have suggestions? These commands are maintained in:
- Project commands: `.cursor/commands/` in your project
- You can customize commands by editing the Markdown files

## License

MIT

## Author

Daisy (daisy@anthropic.com)

---

**Quick Start**: Use `/review-pr` for comprehensive review or individual commands for targeted analysis!
