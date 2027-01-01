<!-- Modified from Impeccable 4.13.24 (github.com/pbakaus/impeccable, Apache 2.0): steps that run the Impeccable program were removed. See ../HERKOMST.md. -->

### Purpose

Review one page or section as a design director and report what to fix. Change nothing until the owner chooses. The chat reply is the deliverable: plain words, every finding, no codes.

### Method

1. Settle which page or section is meant; ask only when it could be several.
2. Read the source and look at the rendered page at phone and desktop size. Say so if you could not see it.
3. Do the design review below, using [critique-rubric.md](critique-rubric.md).
4. Then check the measurable things yourself: contrast, overflow, spacing, alignment, touch targets, image sizes. Finish the design judgment first, so that measurements do not steer it.

### Design review

Evaluate:
- **Design specificity:** Is the composition, interaction, and visual language grounded in this product, or could an unrelated product use it unchanged? Judge this first.
- **Holistic design:** Hierarchy, information architecture, emotional fit, discoverability, composition, typography, color, accessibility, states, copy, and edge cases.
- **Cognitive load:** Consult the Cognitive Load Assessment in [critique-rubric.md](critique-rubric.md) and report checklist failures and decision points with more than four visible options.
- **Emotional journey:** Peak-end rule, emotional valleys, and reassurance at high-stakes moments.
- **Nielsen heuristics:** Consult the Heuristics Scoring Guide in [critique-rubric.md](critique-rubric.md) and score all ten heuristics from 0 to 4, marking any that does not apply as `n/a`.
- **Behavior:** Trace each control's failure path in the scripts (copy, submit, toggle); never judge behavior from a screenshot.
- **Persona red flags:** Select personas using the table in [critique-rubric.md](critique-rubric.md) and walk each through the primary action.

Trace every defect to a location, what is wrong, and the fix.

### Report

Put the blocking and major problems under **Fix first**, annoyances under **Worth fixing**, details under **Polish**. Name people by role ("someone on a phone who gets interrupted"), never by the persona names.

```markdown
## <Page or product name>: design critique

### The short version
<What works, what fails, the biggest opportunity: 3 to 5 sentences.>

### Does it feel made for <product>?
<Does it belong to this product, or could another use it unchanged?>

### What's working
- **<Strength.>** <Why.> (2 to 3)

### Fix first (<count>)
**<Headline: the problem as the visitor meets it.>**
<Why it matters, one or two sentences.>
Fix: <concrete change>.
Where: <file:line, or selector>.

### Worth fixing (<count>)
<Same shape.>

### Polish (<count>)
- **<Headline.>** <Fix, and where.>

### How different visitors fare
- **<Role>** <the exact element or interaction that fails them on the primary action>.

### Design health: <total> of <applicable max>, <rating>
| | Score | What would raise it |
|---|---|---|
| <row name> | <0-4 or n/a> | <headlines of findings whose fixes earn the next point> |

### Worth thinking about
- <2 to 4 provocative questions, including any tonal mismatch.>
```

A group with no findings gets no heading. Be direct and specific: exact elements, user impact, concrete fixes.

Score honestly: 4 is excellent, and most interfaces land at 20 to 32 of 40. Mark a heuristic `n/a` with a one-line reason when it does not apply, and lower the maximum by 4.

End with one question that names the work, with two or three options, and wait for the answer. Fix only what the owner chose.

### Scoring the report

Rating bands by share of the applicable maximum: 90%+ Excellent (polish only), 70%+ Good (solid, weak areas), 50%+ Acceptable (significant work), 30%+ Poor (core experience broken), below 30% Critical (redesign). A P0 or P1 finding caps the word at Acceptable; the score stays.

#### Issue Severity (P0–P3)

P0 blocks task completion; P1 causes significant difficulty or confusion (anything a user would contact support about); P2 is an annoyance with a workaround; P3 is polish with no real user impact.
