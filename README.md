# sk - Agent Skills Manager

A lightweight CLI to manage AI agent skills with portable configuration.

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/iuunhao/myskills/main/sk | bash
```

## Usage

```bash
# Search for skills
sk search git

# Install a skill
sk add anthropics/skills@docx

# List installed skills
sk list

# Export/import configuration
sk export
sk import

# Update skills
sk update

# Remove a skill
sk remove docx
```

## Configuration

| File | Description |
|------|-------------|
| `skills.json` | Portable skill configuration |
| `~/.config/myskills/config.json` | User config (auto-synced) |
| `~/.agents/.skill-lock.json` | Installed skill metadata |
