# Agent Skills Repository

Centralized repository for VS Code Copilot agent skills and customizations. Manage, version, and share reusable workflows across all projects.

## Overview

This repository contains a collection of VS Code Copilot agent skills designed to automate common development workflows. Each skill is self-contained and can be used across any project.

## Skills Directory

```
skills/
├── consolidate-dependabot/      # Consolidate multiple dependabot PRs
│   ├── SKILL.md                 # Skill documentation
│   ├── QUICKSTART.md            # Quick start guide
│   ├── scripts/                 # Executable automation scripts
│   ├── templates/               # PR description templates
│   └── references/              # Extended guides and docs
└── [other-skills]/              # Future skills
```

## Available Skills

### consolidate-dependabot

**Purpose**: Consolidate multiple dependabot pull requests into a single managed branch with comprehensive testing.

**Use Cases**:
- Batch dependency updates across multiple packages
- Reduce PR noise by consolidating updates
- Ensure all dependencies are tested together
- Coordinate team review of dependency changes

**Quick Start**:
```bash
/consolidate-dependabot all
# or specify specific PRs:
/consolidate-dependabot 117,120,123
```

**Supports**: Go, Node.js, Rust, Python projects

**Location**: [./skills/consolidate-dependabot/](./skills/consolidate-dependabot/)

## Installation

### For Personal Use

Copy skills to your VS Code user-level directory:

```bash
# Copy all skills
cp -r skills/* \
  "~/.config/Code/User/prompts/skills/"

# Or on macOS:
cp -r skills/* \
  "~/Library/Application Support/Code/User/prompts/skills/"
```

### For Team Use

Add to your team's shared location or clone this repository and add as a git submodule to your projects:

```bash
# In your project root
git submodule add <agent-skills-repo-url> .agent-skills
```

Then link skills to VS Code:

```bash
ln -s "$(pwd)/.agent-skills/skills" \
  "~/Library/Application Support/Code/User/prompts/skills/agent-skills"
```

## Usage

In VS Code chat, type `/` to see all available skills:

```
/consolidate-dependabot
```

Or invoke with specific arguments:

```
/consolidate-dependabot all
/consolidate-dependabot 117,120,123
/consolidate-dependabot --skip-tests --dry-run all
```

## Creating New Skills

To add a new skill to this repository:

1. **Create skill directory**:
   ```bash
   mkdir -p skills/<skill-name>/{scripts,templates,references}
   ```

2. **Create SKILL.md** with frontmatter and documentation:
   ```markdown
   ---
   name: skill-name
   description: 'What the skill does. Use when: specific scenarios'
   ---
   
   # Skill Name
   
   ## When to Use
   ...
   ```

3. **Add supporting files**:
   - `scripts/` - Executable scripts
   - `templates/` - Template files
   - `references/` - Extended documentation

4. **Update this README** with skill information

5. **Create PR** with the new skill

See [SKILL_TEMPLATE.md](./SKILL_TEMPLATE.md) for a detailed template.

## Structure

```
agent-skills/
├── README.md                    # This file
├── CONTRIBUTING.md              # Contribution guidelines
├── LICENSE                      # MIT License
├── SKILL_TEMPLATE.md            # Template for new skills
├── INSTALLATION.md              # Detailed installation instructions
├── skills/
│   ├── consolidate-dependabot/  # Dependency consolidation
│   ├── [future-skill]/          # More skills
│   └── [another-skill]/
└── docs/
    ├── best-practices.md        # Skill development best practices
    ├── project-detection.md     # How skills detect project types
    └── troubleshooting.md       # Common issues and solutions
```

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

### Development Workflow

1. Fork this repository
2. Create a feature branch: `git checkout -b feat/my-skill`
3. Create your skill in `skills/<skill-name>/`
4. Test thoroughly in multiple projects
5. Update documentation
6. Submit a pull request

### Testing Skills Locally

1. Copy skill to local VS Code directory
2. Reload VS Code window (`Cmd+R` on macOS)
3. Type `/` in chat to verify skill appears
4. Test with different project types

## Maintenance

### Updating Skills

When a skill is updated:

1. Update files in `skills/<skill-name>/`
2. Update version info if applicable
3. Test changes locally
4. Document changes in PR description
5. Merge to main

Changes automatically sync to user-level VS Code when the user syncs their settings (VS Code Settings Sync).

### Linking Skills to User Directory

For development, you can symlink the repository skills to your VS Code user directory:

```bash
# macOS
ln -sf "$(pwd)/skills" \
  "~/Library/Application Support/Code/User/prompts/skills/agent-skills"

# Linux
ln -sf "$(pwd)/skills" \
  "~/.config/Code/User/prompts/skills/agent-skills"

# Windows (PowerShell admin)
New-Item -ItemType SymbolicLink \
  -Path "$env:APPDATA\Code\User\prompts\skills\agent-skills" \
  -Value "$(pwd)\skills"
```

## Documentation

- **[QUICKSTART.md](./QUICKSTART.md)** - Get started in 5 minutes
- **[INSTALLATION.md](./INSTALLATION.md)** - Detailed setup instructions
- **[CONTRIBUTING.md](./CONTRIBUTING.md)** - How to contribute skills
- **[docs/best-practices.md](./docs/best-practices.md)** - Skill development best practices

## License

MIT License - See [LICENSE](./LICENSE) for details.

## Support

- **Issues**: Open an issue for bugs or feature requests
- **Discussions**: Use discussions for questions and ideas
- **PR Reviews**: Submit PRs for new skills or improvements

## Roadmap

Skills in development:
- [ ] consolidate-dependabot (✅ Released)
- [ ] automated-changelog-generation (In progress)
- [ ] release-coordinator (Planned)
- [ ] security-audit-automation (Planned)

## Quick Links

- [Consolidate Dependabot Quick Start](./skills/consolidate-dependabot/QUICKSTART.md)
- [Skill Development Template](./SKILL_TEMPLATE.md)
- [Best Practices Guide](./docs/best-practices.md)
- [VS Code Copilot Docs](https://code.visualstudio.com/docs/copilot/)

---

**Last Updated**: May 7, 2026  
**Maintained by**: nandlabs
