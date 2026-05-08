# Skill Development Best Practices

Guidelines and patterns for creating high-quality, maintainable skills.

## Design Principles

### 1. Single Purpose

Each skill should have one primary goal:

✅ **Good**: "consolidate-dependabot" - consolidates dependency PRs  
❌ **Bad**: "manage-all-github-things" - too broad

### 2. Cross-Platform Support

Skills should work across project types:

✅ **Good**: Skill detects `go.mod`, `package.json`, `Cargo.toml`, etc.  
❌ **Bad**: Only works with Go projects

### 3. Clear Discovery

Skill description enables agent to find it:

✅ **Good**: "Consolidate multiple dependabot PRs. Use when: managing dependencies, reducing PR noise"  
❌ **Bad**: "A helpful skill"

### 4. Graceful Degradation

Skills handle missing tools/environments:

✅ **Good**: Detects if Go installed, skips if not  
❌ **Bad**: Crashes if dependency missing

## Documentation Standards

### SKILL.md Requirements

Every skill must have:

- ✅ Clear name (1-64 chars, lowercase, hyphens)
- ✅ Description with "Use when:" triggers
- ✅ "When to Use" section with scenarios
- ✅ "What This Skill Does" with steps
- ✅ "Prerequisites" (if any)
- ✅ "Procedure" with examples
- ✅ "Troubleshooting" section
- ✅ Links to all reference documents

### Writing Style

**Be specific and actionable:**

✅ `git checkout -b feat/my-feature`  
❌ `make a branch`

✅ `Runs go test ./... to verify functionality`  
❌ `Tests everything`

✅ `To skip tests, use: /skill --skip-tests all`  
❌ `You can skip tests if you want`

### Code Examples

Include full, copy-paste examples:

✅ 
```bash
/consolidate-dependabot all
/consolidate-dependabot 117,120,123
/consolidate-dependabot --skip-tests all
```

❌ 
```
/skill [args]
```

## Script Quality

### Error Handling

Always handle errors:

```bash
set -euo pipefail  # Exit on error, undefined vars, pipe failures

# Check prerequisites
if ! command -v go &> /dev/null; then
    log_error "Go is required but not installed"
    return 1
fi

# Validate input
if [ -z "$PR_NUMBERS" ]; then
    log_error "PR numbers required"
    return 1
fi
```

### User Feedback

Provide clear, colored output:

```bash
log_info "Starting process..."       # Blue ℹ
log_success "Step completed"         # Green ✓
log_warning "Non-critical issue"     # Yellow ⚠
log_error "Critical failure"         # Red ✗
```

### Exit Codes

Use meaningful exit codes:

```bash
return 0   # Success
return 1   # General failure
return 2   # Misconfiguration
return 3   # Missing prerequisites
```

## Project Type Detection

Detect and handle multiple project types:

```bash
detect_project_type() {
    if [ -f "go.mod" ]; then
        PROJECT_TYPE="go"
    elif [ -f "package.json" ]; then
        PROJECT_TYPE="node"
    elif [ -f "Cargo.toml" ]; then
        PROJECT_TYPE="rust"
    elif [ -f "pyproject.toml" ] || [ -f "setup.py" ]; then
        PROJECT_TYPE="python"
    else
        PROJECT_TYPE="unknown"
        log_warning "Unknown project type"
    fi
}
```

## Security Considerations

### Avoid Hardcoding

❌ `HOME_DIR="/Users/nandagopalan"`  
✅ `HOME_DIR="$HOME"`

### No Secrets

❌ Store API keys in scripts  
✅ Use environment variables

### Safe Operations

❌ `rm -rf /`  
✅ `rm -rf "$SAFE_DIR"`

### Path Safety

```bash
# Always quote variables
"$HOME"              # Good
$HOME                # Bad

# Use absolute paths when possible
/absolute/path       # Good
relative/path        # Sometimes necessary

# Validate before deletion
if [ -d "$DIR" ] && [ -n "$DIR" ]; then
    rm -rf "$DIR"
fi
```

## Testing

### Test Scenarios

Include tests for:
- ✅ Happy path (everything works)
- ✅ Missing prerequisites (Go, npm, etc.)
- ✅ Invalid input (wrong PR numbers)
- ✅ Empty input (no results found)
- ✅ Partial success (some steps fail)

### Project Types to Test

Before submitting:
- ✅ Go project
- ✅ Node.js project
- ✅ Rust project  
- ✅ Python project

## Performance

### Optimize for Speed

- Minimize API calls
- Batch operations when possible
- Run checks in parallel if safe
- Cache results when appropriate

### Handle Large Datasets

- Don't load everything into memory
- Process in chunks/batches
- Show progress for long operations
- Allow interruption (Ctrl+C)

## Compatibility

### VS Code Version

Require VS Code 1.85+ (or specify minimum):

```yaml
---
name: my-skill
description: 'Requires VS Code 1.85+'
---
```

### Shell Compatibility

Write bash scripts that work on:
- ✅ macOS
- ✅ Linux
- ✅ Windows (WSL/Git Bash)

## Documentation Organization

### File Hierarchy

```
skill-name/
├── SKILL.md                    # Main (required)
├── QUICKSTART.md               # Optional, 5-min intro
├── references/
│   ├── troubleshooting.md      # Common issues
│   ├── advanced-guide.md       # Power user features
│   └── faq.md                  # Frequently asked
├── scripts/
│   ├── main-script.sh          # Primary automation
│   └── helper.sh               # Helper utilities
└── templates/
    ├── default.md              # Standard template
    └── advanced.md             # Advanced template
```

### Reference Linking

Keep references close and linked:

```markdown
See [troubleshooting guide](./references/troubleshooting.md) for common issues.
For advanced usage, see [advanced guide](./references/advanced-guide.md).
```

## Versioning

### Version in Documentation

If your skill has versions:

```yaml
---
name: my-skill
version: 1.0.0
description: '...'
---
```

### Changelog

Maintain a CHANGELOG in references/:

```markdown
## [1.0.0] - 2026-05-07

### Added
- Initial release
- Feature X
- Feature Y

### Fixed
- Bug A
- Bug B
```

## Common Pitfalls to Avoid

### ❌ DON'T

- Assume tools are installed (check first)
- Use absolute paths
- Hide errors or output
- Document poorly
- Test on one project type only
- Hard code user/organization info
- Forget error messages
- Use cryptic variable names

### ✅ DO

- Check prerequisites with `command -v`
- Use variables like `$HOME`, `$PWD`
- Show clear progress and errors
- Document every feature
- Test cross-platform
- Use environment variables
- Include helpful error messages
- Use descriptive naming

## Examples

See existing skills for reference:

- [consolidate-dependabot](../skills/consolidate-dependabot/) - Complex skill with multiple features

## Getting Feedback

Before submitting a PR:

1. **Self-review**
   - [ ] Skill works on multiple project types
   - [ ] Documentation is clear and complete
   - [ ] Error handling is comprehensive
   - [ ] Scripts are readable and maintainable

2. **Ask for feedback**
   - Open an issue describing your skill
   - Get feedback before investing too much time
   - Iterate based on suggestions

3. **Test thoroughly**
   - Test with real projects
   - Test error scenarios
   - Get feedback from teammates

## Resources

- [SKILL_TEMPLATE.md](../SKILL_TEMPLATE.md) - Full skill template
- [CONTRIBUTING.md](../CONTRIBUTING.md) - Contribution guidelines
- [VS Code Copilot Docs](https://code.visualstudio.com/docs/copilot/) - Official documentation
