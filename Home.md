# Code Foundations

Code Complete-based software engineering skills for Claude Code.

## What do you want to do?

| I want to... | Guide | See it in action |
|--------------|-------|------------------|
| **Fix a bug** | [Debugging Guide](Debugging-a-Bug) | [Picker Focus Bug](Case-Study-Picker-Focus-Bug) |
| **Write new code** | [Writing Guide](Writing-New-Code) | [Window Picker Plan](Case-Study-Window-Picker-Plan) |
| **Review code** | [Reviewing Guide](Reviewing-Code) | [Picker Text Overflow](Case-Study-Picker-Text-Overflow) |
| **Plan a feature** | [Planning Guide](Planning-a-Feature) | [Window Picker Plan](Case-Study-Window-Picker-Plan) |
| **Refactor code** | [Refactoring Guide](Refactoring-Code) | — |

## Quick Start

```
User: Fix this bug - the picker text overflows into the icons

Claude: Let me invoke code-foundations to classify this task.

→ Skill(code-foundations) classifies as DEBUG
→ Skill(cc-developer-character) checks mindset
→ Reads code, forms hypothesis, verifies, fixes
→ Done in 57 seconds
```

## How It Works

```
┌─────────────────┐
│ code-foundations│  ← Always start here
│   (dispatcher)  │
└────────┬────────┘
         │ classifies task
         ▼
┌────────────────────────────────────┐
│  DEBUG → cc-quality-practices      │
│  WRITE → cc-construction-prereqs   │
│  REVIEW → cc-quality-practices     │
│  REFACTOR → cc-refactoring-guidance│
└────────────────────────────────────┘
```

The dispatcher routes to the right skill based on what you're doing. Skills chain to other skills as needed.

## Case Studies

Real sessions showing the skills in action:

| Case Study | Type | Key Insight |
|------------|------|-------------|
| [Picker History Review](Case-Study-Picker-History-Review) ⭐ | REVIEW | Multi-skill chaining found ID collision risk, 4 violations, 3 warnings with fixes |
| [Border Cleanup](Case-Study-Border-Cleanup) | REFACTOR | Post-refactoring CHECKER gates verify McCabe complexity and cohesion |
| [Tab Indicator Removal](Case-Study-Tab-Indicator-Removal) | REFACTOR | Discipline recovery—user intervention triggered honest self-assessment |
| [Picker Text Overflow](Case-Study-Picker-Text-Overflow) | DEBUG | Root cause analysis revealed the codebase already had the pattern—apply it consistently |
| [Picker Focus Bug](Case-Study-Picker-Focus-Bug) | DEBUG | Scientific Debugging: hypothesis → verification → targeted fix |
| [Window Picker Plan](Case-Study-Window-Picker-Plan) | PLAN | Phased plan with checkpoints, risk register, explicit inputs/outputs |

## All Skills

| Skill | Purpose |
|-------|---------|
| **code-foundations** | Master dispatcher - routes to appropriate skill |
| **cc-developer-character** | Mindset check before acting |
| **cc-construction-prerequisites** | Requirements and planning before coding |
| **cc-pseudocode-programming** | Design routines with pseudocode first |
| **cc-quality-practices** | Reviews, testing, debugging |
| **cc-routine-and-class-design** | High-quality interfaces |
| **cc-control-flow-quality** | Clean control structures |
| **cc-data-organization** | Variables, naming, types |
| **cc-defensive-programming** | Error handling, robustness |
| **cc-code-layout-and-style** | Formatting, self-documenting code |
| **cc-refactoring-guidance** | Safe refactoring strategies |
| **cc-integration-practices** | Integration and builds |
| **cc-performance-tuning** | Measure-first optimization |

## Installation

```bash
# Add marketplace
/plugin marketplace add ryanthedev/rtd-claude-inn

# Install plugin
/plugin install code-foundations@rtd
```

## Source

Based on *Code Complete, 2nd Edition* by Steve McConnell.
