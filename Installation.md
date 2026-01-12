# Installation

## Quick Install

```bash
# Add the RTD marketplace
/plugin marketplace add ryanthedev/rtd-claude-inn

# Install code-foundations
/plugin install code-foundations@rtd
```

## Verify Installation

```bash
# Check installed plugins
/plugin list
```

You should see `code-foundations` in the list.

## Update

```bash
# Update to latest version
/plugin update code-foundations@rtd
```

## Using the Skills

Once installed, the skills are available automatically. Just ask Claude to help with code tasks:

```
User: Fix this bug - the picker text overflows

Claude: Let me invoke code-foundations to classify this task.
→ Skill(code-foundations) classifies as DEBUG
→ [systematic debugging follows]
```

Or invoke directly:

```
User: Use code-foundations to review this function
```

## Source

- **Repository:** [github.com/ryanthedev/code-foundations](https://github.com/ryanthedev/code-foundations)
- **Marketplace:** [github.com/ryanthedev/rtd-claude-inn](https://github.com/ryanthedev/rtd-claude-inn)
- **Based on:** *Code Complete, 2nd Edition* by Steve McConnell
