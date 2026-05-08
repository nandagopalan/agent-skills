# Skill Template

Use this template to create new skills for the agent-skills repository.

## File Structure

```
skills/<skill-name>/
├── SKILL.md                 # Main documentation
├── QUICKSTART.md            # Optional: 5-minute quick start
├── scripts/                 # Executable scripts
│   └── main-script.sh       # Primary automation script
├── templates/               # Template files
│   ├── template-a.md
│   └── template-b.md
└── references/              # Extended documentation
    ├── guide-1.md
    └── guide-2.md
```

## SKILL.md Template

Copy the content below and customize:

```markdown
---
name: skill-name
description: 'Short description of what the skill does. Use when: specific scenarios where this helps.'
argument-hint: 'optional: describe what arguments the skill accepts'
user-invocable: true
---

# Skill Title

Brief introduction explaining the core value proposition.

## When to Use

Describe the situations where this skill is helpful:
- Problem 1: User has multiple X to manage
- Problem 2: Process is time-consuming
- Problem 3: Easy to get wrong

## What This Skill Does

1. **Step 1**: Brief description
2. **Step 2**: Brief description
3. **Step 3**: Brief description
4. **Step 4**: Brief description

## Prerequisites

- Requirement 1
- Requirement 2
- Requirement 3

## Procedure

### Quick Start

Show how to use the skill with minimal setup:

```bash
/skill-name
# or with arguments:
/skill-name all
/skill-name --skip-something all
```

### Step-by-Step Manual Process

If users might want to do this manually:

1. **First step**
   ```bash
   command here
   ```

2. **Second step**
   ```bash
   another command
   ```

## Configuration

### Environment Variables

```bash
export SKILL_VAR_1=value        # What this does
export SKILL_VAR_2=true         # What this does
```

### Project Detection

The skill automatically detects project types:
- **Go**: looks for `go.mod`
- **Node.js**: looks for `package.json`
- **Rust**: looks for `Cargo.toml`
- **Python**: looks for `pyproject.toml` or `setup.py`

## Output

After running, you'll get:
- ✅ Summary of what was done
- 📊 Relevant metrics or statistics
- 🔗 Links to created resources
- ⚠️ Any warnings or issues

## Examples

### Example 1: Common Use Case

```bash
/skill-name all
```

Output:
```
ℹ Starting skill execution...
✓ Step 1 complete
✓ Step 2 complete
✓ Finished
```

### Example 2: Advanced Usage

```bash
/skill-name --option-1 --option-2 specific-arg
```

## Troubleshooting

### Common Issue 1

**Problem**: Description of the issue

**Solutions**:
1. **Fix Option A**: Steps
2. **Fix Option B**: Steps

### Common Issue 2

**Problem**: Description of the issue

**Solutions**:
1. **Fix Option A**: Steps

See [references/troubleshooting.md](./references/troubleshooting.md) for more.

## Related Resources

- [Reference Guide 1](./references/guide-1.md)
- [Reference Guide 2](./references/guide-2.md)
- [External Documentation](https://example.com)

## Performance Tips

- Tip 1: Explanation
- Tip 2: Explanation

## Advanced Configuration

For power users:

```bash
export DEBUG=true               # Enable verbose output
export SKILL_PARALLEL=4         # Number of parallel jobs
export SKILL_TIMEOUT=300        # Timeout in seconds
```

## Limitations

- Limitation 1: Explanation
- Limitation 2: Explanation

## Roadmap

Future improvements:
- [ ] Feature 1
- [ ] Feature 2
- [ ] Enhancement

## See Also

- [Related Skill 1](../skill-1/)
- [Related Skill 2](../skill-2/)
```

## QUICKSTART.md Template

Create an optional quick start file:

```markdown
# Quick Start

Get up and running in 5 minutes.

## Installation

```bash
# If using manual copy
cp -r skills/skill-name ~/Library/Application\ Support/Code/User/prompts/skills/

# Reload VS Code (Cmd+R on macOS)
```

## Run It

```bash
/skill-name all
```

## What Happens

1. Step 1 description
2. Step 2 description
3. Step 3 description

## Next Steps

- Review the created artifact
- [Full Documentation](./SKILL.md)
- [Troubleshooting Guide](./references/troubleshooting.md)
```

## scripts/main-script.sh Template

Create executable scripts:

```bash
#!/bin/bash

##############################################################################
# Skill Name - Brief description
#
# Usage:
#   ./script-name.sh [OPTIONS] [ARGUMENTS]
#
# Options:
#   -h, --help      Show this help
#   -v, --verbose   Verbose output
#   -d, --dry-run   Show what would be done
#
##############################################################################

set -euo pipefail

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'

# Configuration
VERBOSE=false
DRY_RUN=false

##############################################################################
# Helper Functions
##############################################################################

log_info() {
    echo -e "${BLUE}ℹ${NC} $*"
}

log_success() {
    echo -e "${GREEN}✓${NC} $*"
}

log_error() {
    echo -e "${RED}✗${NC} $*" >&2
    return 1
}

log_verbose() {
    if [ "$VERBOSE" = true ]; then
        echo -e "${BLUE}→${NC} $*"
    fi
}

show_help() {
    grep '^#' "$0" | grep -v '#!/bin/bash' | sed 's/^# //' | sed 's/^##//'
}

##############################################################################
# Main Functions
##############################################################################

main_function() {
    log_info "Starting main function..."
    
    # Your logic here
    
    log_success "Main function complete"
}

##############################################################################
# Main Execution
##############################################################################

main() {
    log_info "Skill: Skill Name"
    
    # Parse arguments
    while [[ $# -gt 0 ]]; do
        case $1 in
            -h|--help)
                show_help
                exit 0
                ;;
            -v|--verbose)
                VERBOSE=true
                shift
                ;;
            -d|--dry-run)
                DRY_RUN=true
                shift
                ;;
            *)
                shift
                ;;
        esac
    done
    
    # Execute skill
    main_function || exit 1
    
    log_success "Skill execution complete!"
}

main "$@"
```

## templates/ Template

Create templates for generated output:

```markdown
# Generated Item

## Information

- Item 1: {{VAR_1}}
- Item 2: {{VAR_2}}

## Details

Description of the generated item and what to do next.

Template variables:
- {{VAR_1}}: Description
- {{VAR_2}}: Description
```

## references/ Template

Create extended documentation:

```markdown
# Reference Guide: Topic

Detailed explanation of topic.

## Section 1

Content and examples.

## Section 2

More content.

## Troubleshooting

Common issues and solutions.
```

## Publishing Your Skill

1. Create full skill following this template
2. Test thoroughly
3. Update main [README.md](./README.md)
4. Create PR
5. Get reviewed
6. Merge and publish

## Questions?

See [CONTRIBUTING.md](./CONTRIBUTING.md) for detailed guidelines.
