# Case Study: Picker Text Overflow Fix

**Type:** DEBUG
**Skill:** code-foundations
**Time:** 57 seconds

## The Problem

Long text in the picker was overflowing into the icon area.

## Before & After

| Before | After |
|--------|-------|
| ![Before](https://raw.githubusercontent.com/ryanthedev/code-foundations/main/docs/picker-overflow-before.png) | ![After](https://raw.githubusercontent.com/ryanthedev/code-foundations/main/docs/picker-overflow-after.png) |

---

## How Code-Foundations Guided This Fix

### 1. Task Classification

The skill immediately classified this as a **DEBUG** task. This framing matters - it signals "find the root cause" rather than "make it work somehow."

### 2. Root Cause Analysis (Not Symptom Chasing)

Instead of jumping to a fix, the skill examined the draw implementation and produced a comparative analysis:

| Element  | Current              | Problem                         |
|----------|----------------------|---------------------------------|
| Title    | `.draw(at:)`         | No width constraint - overflows |
| Subtitle | `.draw(at:)`         | No width constraint - overflows |
| Preview  | `.draw(in:)` with rect | ✓ Already correct              |

**Key insight:** The codebase already had the correct solution for preview text. The bug wasn't "how do we truncate text?" but "why aren't title/subtitle using the same pattern as preview?"

### 3. Surgical Fix

With the root cause clear, the fix was minimal:
- Apply the existing `.draw(in:)` pattern to title and subtitle
- Add a 12pt margin for visual breathing room

---

## What Could Have Gone Wrong

| Without Skill | With Skill |
|---------------|------------|
| Hacked a width check (`if text.count > 50`) | Found existing pattern |
| Missed preview was already correct | Comparative analysis revealed it |
| Over-engineered a truncation utility | Used existing `NSParagraphStyle.byTruncatingTail` |
| Only fixed title, forgot subtitle | Systematic check caught both |

---

## The Methodology

```
Classify Task → Read Relevant Code → Identify Pattern/Root Cause → Apply Minimal Fix → Verify Build
```

The structured approach wasn't slower - it was faster because it avoided false starts and rework.

---

## Full Session Transcript

```
> When the picker has long text, it runs over the icons. can we please make the
> text cut off before it hits the icon? Maybe even a small margin before then.

Skill(code-foundations:code-foundations)
  Successfully loaded skill

Task Classification: DEBUG - fixing text overflow bug.

Let me examine the current draw implementation to identify the root cause.

Read(grid-server/Sources/GridPicker/main.swift)
  Read 50 lines

Root Cause Identified:
┌──────────┬──────────────────────┬─────────────────────────────────┐
│ Element  │       Current        │             Problem             │
├──────────┼──────────────────────┼─────────────────────────────────┤
│ Title    │ .draw(at:)           │ No width constraint - overflows │
├──────────┼──────────────────────┼─────────────────────────────────┤
│ Subtitle │ .draw(at:)           │ No width constraint - overflows │
├──────────┼──────────────────────┼─────────────────────────────────┤
│ Preview  │ .draw(in:) with rect │ ✓ Correctly constrained         │
└──────────┴──────────────────────┴─────────────────────────────────┘

Fix: Use .draw(in:) with truncation for title and subtitle, plus add margin.

[... code changes ...]

Build successful.

Fix Summary
┌─────────────────────┬─────────────────────────────────────────────────────────────┐
│       Change        │                         Description                         │
├─────────────────────┼─────────────────────────────────────────────────────────────┤
│ Icon margin         │ Added 12pt gap between text and icon                        │
├─────────────────────┼─────────────────────────────────────────────────────────────┤
│ Title truncation    │ Changed from .draw(at:) to .draw(in:) with byTruncatingTail │
├─────────────────────┼─────────────────────────────────────────────────────────────┤
│ Subtitle truncation │ Changed from .draw(at:) to .draw(in:) with byTruncatingTail │
├─────────────────────┼─────────────────────────────────────────────────────────────┤
│ Preview             │ Already correct (no change needed)                          │
└─────────────────────┴─────────────────────────────────────────────────────────────┘

Brewed for 57s
```

---

## Key Takeaways

1. **Task classification matters** - DEBUG means "find root cause", not "make it work"
2. **Comparative analysis** - The table revealed the pattern inconsistency
3. **Minimal fix** - Applied existing pattern, didn't reinvent
4. **57 seconds** - Structured approach was fast, not slow
