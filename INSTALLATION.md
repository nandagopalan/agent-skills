# Installation Guide

This guide covers how to install and maintain agent skills in your VS Code environment.

## Quick Install (5 minutes)

### macOS

```bash
# Clone the repository
git clone <repository-url> ~/Projects/agent-skills
cd ~/Projects/agent-skills

# Copy skills to VS Code
cp -r skills/* \
  ~/Library/Application\ Support/Code/User/prompts/skills/

# Reload VS Code
# Press Cmd+R or use Command Palette > "Reload Window"
```

### Linux

```bash
# Clone the repository
git clone <repository-url> ~/projects/agent-skills
cd ~/projects/agent-skills

# Copy skills to VS Code
cp -r skills/* \
  ~/.config/Code/User/prompts/skills/

# Reload VS Code
```

### Windows (PowerShell)

```powershell
# Clone the repository
git clone <repository-url> ~\Projects\agent-skills
cd ~\Projects\agent-skills

# Copy skills to VS Code
Copy-Item -Recurse skills\* `
  "$env:APPDATA\Code\User\prompts\skills\"

# Reload VS Code
```

## Automatic Updates (Recommended for Teams)

### Using Git Symlink

This method keeps your skills automatically synced with the repository:

**macOS/Linux:**
```bash
# Clone repository
git clone <repository-url> ~/projects/agent-skills
cd ~/projects/agent-skills

# Create symlink (backup existing skills first!)
ln -sf "$(pwd)/skills" \
  ~/Library/Application\ Support/Code/User/prompts/skills/agent-skills

# Pull latest updates
git pull origin main
```

**Windows (PowerShell as Admin):**
```powershell
# Clone repository
git clone <repository-url> C:\Users\YourName\Projects\agent-skills
cd C:\Users\YourName\Projects\agent-skills

# Create symlink
New-Item -ItemType SymbolicLink `
  -Path "$env:APPDATA\Code\User\prompts\skills\agent-skills" `
  -Value "$(Get-Location)\skills" -Force

# Pull latest updates
git pull origin main
```

**Benefits:**
- ✅ One command to update all skills: `git pull`
- ✅ Skills always stay in sync
- ✅ Easy for team deployment
- ✅ No duplicate files

### Using Git Submodule (For Projects)

Add skills to your project as a submodule:

```bash
# In your project root
git submodule add <repository-url> .agent-skills

# Link to VS Code (optional, for local development)
ln -sf "$(pwd)/.agent-skills/skills" \
  ~/Library/Application\ Support/Code/User/prompts/skills/project-skills
```

## Updating Skills

### Manual Update

```bash
# If using copy method
cp -r ~/projects/agent-skills/skills/* \
  ~/Library/Application\ Support/Code/User/prompts/skills/

# If using symlink, just pull
cd ~/projects/agent-skills
git pull origin main
```

### Automatic Updates (Settings Sync)

VS Code can sync your settings across devices:

1. Turn on Settings Sync
2. Your skills will sync automatically
3. No manual copying needed

## Troubleshooting Installation

### Skills Don't Appear After Installation

1. **Verify directory exists:**
   ```bash
   ls ~/Library/Application\ Support/Code/User/prompts/skills/
   ```

2. **Reload VS Code:**
   - macOS: `Cmd+R`
   - Linux/Windows: `Ctrl+Shift+P` > "Reload Window"

3. **Check VS Code version:**
   - Skills require VS Code 1.85+
   - Update if needed

### Individual Skills Not Loading

1. **Verify skill structure:**
   ```bash
   ls <skill-directory>/
   # Should contain: SKILL.md, scripts/, templates/, references/
   ```

2. **Check SKILL.md frontmatter:**
   ```yaml
   ---
   name: skill-name
   description: 'Description here'
   ---
   ```
   - Must have valid YAML
   - Must have closing `---`

3. **Check for syntax errors:**
   - Open `SKILL.md` in VS Code
   - Look for red squiggles (YAML errors)

### Symlink Not Working

**macOS/Linux:**
```bash
# Remove old symlink
rm ~/Library/Application\ Support/Code/User/prompts/skills/agent-skills

# Recreate with absolute path
ln -s /absolute/path/to/skills \
  ~/Library/Application\ Support/Code/User/prompts/skills/agent-skills
```

**Windows:**
```powershell
# Remove old symlink
Remove-Item "$env:APPDATA\Code\User\prompts\skills\agent-skills"

# Recreate with absolute path
New-Item -ItemType SymbolicLink `
  -Path "$env:APPDATA\Code\User\prompts\skills\agent-skills" `
  -Value "C:\Absolute\Path\To\Skills"
```

## Installation Locations

VS Code checks these locations for skills (in order):

1. **User-level** (recommended for personal use):
   - macOS: `~/Library/Application Support/Code/User/prompts/skills/`
   - Linux: `~/.config/Code/User/prompts/skills/`
   - Windows: `%APPDATA%\Code\User\prompts\skills\`

2. **Workspace-level** (for team collaboration):
   - `.github/skills/` in your repository
   - Can be committed and shared with team

3. **Settings Sync** (if enabled):
   - Skills sync across all your devices
   - Automatic updates

## Team Deployment

### Option 1: Shared Repository (Recommended)

```bash
# In your team's shared repo
git submodule add <agent-skills-url> .agent-skills

# Team members clone and link:
git clone <your-repo>
git submodule update --init
ln -sf "$(pwd)/.agent-skills/skills" \
  ~/Library/Application\ Support/Code/User/prompts/skills/team-skills
```

### Option 2: Repository Skills

Add skills directly to your project's `.github/skills/` directory:

```bash
# In your project
mkdir -p .github/skills
cp -r ~/projects/agent-skills/skills/* .github/skills/

# Commit and share
git add .github/skills/
git commit -m "feat: add agent skills"
```

Team members automatically get skills when they clone.

### Option 3: Automated Deployment

Use GitHub Actions to auto-update team skills:

```yaml
name: Update Agent Skills
on:
  schedule:
    - cron: '0 */6 * * *'  # Every 6 hours

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Update submodule
        run: |
          git submodule update --remote --merge
          git add .agent-skills
          git commit -m "chore: update agent skills" || true
          git push origin main
```

## Uninstalling

### Manual Copy Installation

```bash
# Remove individual skills
rm -rf ~/Library/Application\ Support/Code/User/prompts/skills/<skill-name>

# Or remove all
rm -rf ~/Library/Application\ Support/Code/User/prompts/skills/*
```

### Symlink Installation

```bash
# Remove symlink
rm ~/Library/Application\ Support/Code/User/prompts/skills/agent-skills

# Remove repository (optional)
rm -rf ~/projects/agent-skills
```

## Support

- **Installation issues**: Open an issue
- **Skill not working**: Check skill-specific documentation
- **Need help**: See [README.md](./README.md) or discussion forum
