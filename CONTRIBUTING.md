# Contributing to Agent Skills

Thank you for your interest in contributing! This guide will help you create and submit new skills or improve existing ones.

## Before You Start

1. **Check existing skills** - Avoid duplicates by reviewing [skills/](./skills/)
2. **Open an issue** - Discuss your skill idea before investing time
3. **Read best practices** - See [docs/best-practices.md](./docs/best-practices.md)

## Creating a New Skill

### Step 1: Understand Skill Requirements

A skill must:
- Have a clear, single purpose
- Work across multiple project types (Go, Node, Rust, Python, etc.)
- Include comprehensive documentation
- Have error handling and helpful messages
- Include test or demo scenarios

### Step 2: Create Directory Structure

```bash
mkdir -p skills/<skill-name>/{scripts,templates,references}
```

### Step 3: Create SKILL.md

Use [SKILL_TEMPLATE.md](./SKILL_TEMPLATE.md) as a template.

**Required frontmatter:**
```yaml
---
name: skill-name              # 1-64 chars, lowercase, alphanumeric + hyphens
description: 'What and when'  # Max 1024 chars
---
```

**Include:**
- When to use (trigger scenarios)
- Step-by-step procedures
- References to resources (scripts, templates)
- Examples and common use cases

### Step 4: Add Supporting Files

Create files in appropriate subdirectories:

**scripts/** - Executable automation
- Use `.sh` for bash scripts
- Make executable: `chmod +x script.sh`
- Include error handling
- Add progress output for user feedback

**templates/** - Template files
- Keep focused on specific scenarios
- Use template variables like `{{VAR_NAME}}`
- Document all variables in comments

**references/** - Extended documentation
- How-to guides
- Troubleshooting
- Architecture decisions
- Integration examples

### Step 5: Test Your Skill

#### Local Testing

1. Copy skill to local VS Code:
   ```bash
   cp -r skills/<skill-name> \
     "~/Library/Application Support/Code/User/prompts/skills/"
   ```

2. Reload VS Code: `Cmd+R` (macOS) or `Ctrl+Shift+P` > "Reload Window"

3. Verify skill appears: Type `/` in chat

4. Test with arguments:
   ```
   /<skill-name> [arguments]
   ```

#### Multi-Project Testing

Test your skill with different project types:
- ✅ Go project
- ✅ Node.js project
- ✅ Rust project
- ✅ Python project

### Step 6: Documentation

#### README Updates

Update main [README.md](./README.md) with:
- Skill name and purpose
- Use cases
- Quick start example
- Supported project types
- Link to full documentation

#### Inline Documentation

- Add comments to scripts explaining logic
- Document template variables
- Explain error handling strategies
- Provide troubleshooting tips in references/

### Step 7: Create Pull Request

1. **Fork repository** (or create feature branch if you have access)

2. **Commit changes**:
   ```bash
   git add skills/<skill-name>
   git commit -m "feat: add <skill-name> skill

   - Brief description of what it does
   - Use cases where it applies
   - Supported project types
   
   Closes #<issue-number>"
   ```

3. **Push and open PR**:
   ```bash
   git push origin feat/<skill-name>
   ```

4. **PR Description Should Include**:
   - What the skill does
   - Problem it solves
   - Use cases
   - Testing performed
   - Project types tested with

## Code Review Process

Your PR will be reviewed for:

### Functionality
- ✅ Does the skill work as described?
- ✅ Does it handle errors gracefully?
- ✅ Works across multiple project types?

### Documentation
- ✅ Clear description and use cases?
- ✅ Procedure is step-by-step?
- ✅ All references are valid?
- ✅ Frontmatter is correct?

### Code Quality
- ✅ Scripts are readable and maintainable
- ✅ Error messages are helpful
- ✅ No hard-coded paths or secrets
- ✅ Follows shell script best practices

### Completeness
- ✅ SKILL.md written
- ✅ Scripts working
- ✅ References included
- ✅ README updated
- ✅ Multiple project types tested

## Improving Existing Skills

To enhance an existing skill:

1. **Identify improvement**: Bug fix, new feature, better docs, etc.

2. **Create feature branch**:
   ```bash
   git checkout -b feat/improve-<skill-name>-<feature>
   ```

3. **Make changes** and test thoroughly

4. **Update SKILL.md** if behavior changes

5. **Open PR** with clear description of improvements

## Skill Maintenance

As a contributor, you can help maintain skills by:

- Testing with new tool versions
- Reporting bugs with detailed reproduction steps
- Suggesting documentation improvements
- Helping review new skill PRs

## Style Guide

### Script Guidelines

**Bash Scripts:**
- Use `#!/bin/bash`
- Set `set -euo pipefail`
- Provide progress messages to user
- Handle common errors gracefully
- Return meaningful exit codes

```bash
#!/bin/bash
set -euo pipefail

log_info() {
    echo "ℹ $*"
}

log_error() {
    echo "✗ $*" >&2
    return 1
}

# Your script here
```

### Documentation Guidelines

**Writing Style:**
- Use imperative: "Create a branch" not "Creating a branch"
- Be specific: "git checkout -b feat/my-feature" not "make a branch"
- Provide complete examples
- Include expected output

**Formatting:**
- Use markdown
- Code blocks with language: ` ```bash`
- Links: `[text](path)`
- Emphasis: **bold** and *italic*

## Getting Help

- **Questions**: Open a discussion
- **Issues**: Report bugs or request features
- **Examples**: See [skills/consolidate-dependabot/](./skills/consolidate-dependabot/) for reference

## Code of Conduct

- Be respectful and inclusive
- Provide constructive feedback
- Help others learn
- No harassment or discrimination

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

Thank you for contributing! 🎉
