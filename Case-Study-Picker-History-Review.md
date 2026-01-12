# Case Study: Picker History Plan Review

**Type:** REVIEW
**Skills:** code-foundations → cc-quality-practices → cc-routine-and-class-design
**Time:** 1m 49s
**Ranking:** #1 - Most comprehensive example

## Why This Case Study Matters

This is the most comprehensive example of code-foundations in action because it demonstrates:

1. **Multi-skill chaining** - The dispatcher invokes TWO specialized skills
2. **Deep checklist analysis** - 320 lines of checklists systematically applied
3. **Real architectural issue found** - Stable ID collision risk that would have caused bugs
4. **Quantified output** - Violations and warnings with exact locations
5. **Actionable recommendations** - Specific type changes, renamed methods, enumerated test cases

---

## The Flow

```
User: "please do a code-foundations code review on this plan"

→ code-foundations classifies as REVIEW
→ Invokes cc-quality-practices (CHECKER mode)
→ Reads 320 lines of checklists
→ Invokes cc-routine-and-class-design (CHECKER mode)
→ Produces structured analysis with violations/warnings
```

---

## Critical Issue Found: Stable ID Collision

The plan's normalization algorithm:
```
lowercase, first 40 chars, alphanumeric + hyphens only
```

**Problem:** Two different windows could produce identical stable IDs:
- `com.apple.Safari:github-anthropics-claude-code-repo`
- `com.apple.Safari:github-anthropics-claude-code-docs`

Both normalize to same 40-char prefix → **collision**.

This would have caused **real bugs in production** if not caught during review.

---

## Structured Output

### Quality Assurance Checklist

| Item | Status | Evidence |
|------|--------|----------|
| Test cases per requirement? | VIOLATION | "Unit test with mock PickerItems" is vague |
| Dirty tests (5:1 ratio)? | VIOLATION | Zero dirty tests specified |
| Boundary tests? | VIOLATION | Not mentioned |
| Multiple error-detection techniques? | WARNING | Only unit tests, no code review step |

### Routine & Class Design Checklist

| Item | Status | Evidence |
|------|--------|----------|
| Parameter count ≤ 7? | PASS | All functions have ≤3 params |
| Routine name describes what it does? | WARNING | RecordPick does more than name implies |
| Functional cohesion? | WARNING | RecordPick does TWO things |
| Implementation details hidden? | PASS | Internal map not exposed |

### Data-Flow Anomaly Check

| Pattern | Location | Issue |
|---------|----------|-------|
| Entered-Used | stableWindowID() | What if tmuxInfo is nil? |
| Defined-Exited | stableWindowID() | Empty title → ID collision risk |
| Entered-Used | sortByHistory() | Previous references window not in current list? |

---

## Summary

| Category | Violations | Warnings |
|----------|------------|----------|
| Quality Assurance | 4 | 3 |
| Routine/Class Design | 0 | 3 |
| Data Flow | 3 anomalies | - |

**Verdict:** Plan needs revision before implementation.

---

## Actionable Fixes Provided

### Type Design
```go
type PickerHistory struct {
    Previous   string            `json:"previous"`
    Frequency  map[string]int    `json:"frequency"`
    LastPicked map[string]int64  `json:"last_picked"` // Unix timestamp for LRU
}

func (h *PickerHistory) RecordSelection(stableID string) // renamed
func (h *PickerHistory) Validate() error                 // new
func (h *PickerHistory) Prune()                          // LRU eviction
```

### Minimum Test Cases
| # | Test Case | Type |
|---|-----------|------|
| 1 | Tmux window → stable ID format correct | Clean |
| 2 | Non-tmux window → stable ID format correct | Clean |
| 3 | Empty title → graceful handling | Dirty |
| 4 | Nil tmuxInfo map → no panic | Dirty |
| 5 | Malformed JSON file → error returned | Dirty |
| 6 | History file doesn't exist → empty history | Dirty |
| 7 | Two similar titles → no ID collision | Boundary |
| 8 | 100+ entries → oldest evicted | Boundary |

---

## Key Takeaways

1. **Multi-skill chaining** - REVIEW tasks benefit from multiple specialized checklist skills
2. **320 lines of checklists** - Systematic coverage finds issues humans miss
3. **Real bugs caught** - ID collision would have caused actual user-facing issues
4. **Quantified output** - 4 violations, 3 warnings gives clear go/no-go signal
5. **Actionable fixes** - Not just "needs work" but specific code and test cases
