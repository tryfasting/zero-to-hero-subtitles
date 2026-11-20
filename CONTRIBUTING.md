# Contributing & Error Schema

Use the error codes and report format below when opening an Issue or Pull Request.

## Error Codes

| Code | Category | Meaning | Example |
| :--- | :--- | :--- | :--- |
| `C1` | Misrecognition | Heard word differs from subtitle | `Generatively` → `Generative` |
| `C2` | Code / Term | Wrong identifier, casing, number, or domain term | `FeedForward and embed` → `FeedForward(n_embd)` |
| `C3` | Missing / Extra | Spoken phrase omitted or un-spoken text added | Missing clause / hallucinated line |
| `C4` | Punctuation / Split | Meaning-changing punctuation or broken sentence boundary | `.` vs `?` |
| `S1` | Sync | Subtitle appears or disappears too early or too late | `0.5s early` |
| `L1` | Line / Format | Awkward line break, `> 2` lines, or line too long | Phrase split mid-expression |

## Issue / PR Format

### Single Fix

```markdown
- **File**: `<lecture-folder>/<subtitle-file>.srt`
- **Time / Cue**: `01:25:50` (Cue `#1569`, optional)
- **Code**: `C2`
- **Before**: `And then I call it FeedForward and embed.`
- **After**: `And then I call it FeedForward(n_embd).`
- **Note**: Spoken PyTorch module call.
```

### Batch Fixes (PR / Review Notes)

```markdown
| Time / Cue | Code | Before | After | Note |
| :--- | :--- | :--- | :--- | :--- |
| `01:25:50` | `C2` | `FeedForward and embed.` | `FeedForward(n_embd).` | Spoken code |
```

### Quick One-Line Log (for Watch-Through Notes)

```text
<HH:MM:SS> | <Code> | <Before -> After or note>
```
