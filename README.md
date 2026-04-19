# msm - My Skill Manager

A lightweight CLI to manage AI agent skills with portable configuration.

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/iuunhao/myskills/main/msm | bash
```

## Usage

```bash
# Search for skills
msm search git

# Install a skill
msm add anthropics/skills@docx

# List installed skills
msm list

# Export/import configuration
msm export
msm import

# Update skills
msm update

# Remove a skill
msm remove docx
```

## Configuration

| File | Description |
|------|-------------|
| `skills.json` | Portable skill configuration |
| `~/.config/myskills/config.json` | User config (auto-synced) |
| `~/.agents/.skill-lock.json` | Installed skill metadata |
