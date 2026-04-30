# Claude Design Skill: V1 vs V2 Comparison

## Quick Decision Guide

**Use V1 if:**
- You want a simpler, more streamlined workflow
- You don't have existing brand assets to extract
- You're prototyping quickly without brand consistency requirements

**Use V2 if:**
- You have brand assets (logos, design docs, existing sites)
- You want maximum brand consistency across projects
- You're working on high-stakes deliverables (fundraising decks, marketing pages)
- You want structured variant exploration (safe → ambitious)

---

## Key Differences Summary

| Aspect | V1 | V2 |
|--------|----|----|
| **Workflow Steps** | 6 steps | **7 steps (added Step 0)** |
| **Design System** | Optional, mixed with project | **Mandatory Step 0, separate file** |
| **Variants** | Generic mention | **Structured: safe → ambitious** |
| **Validation** | Manual checklist | **Formalized 3-prompt workflow** |
| **Philosophy** | "Stunning, not functional" | **"Taste is all you need"** |
| **Best For** | Quick prototypes | **Professional deliverables** |

---

## Complete Comparison

See full details below or jump to:
- [Workflow Comparison](#workflow-comparison)
- [Feature Table](#feature-comparison-table)
- [Example Scenario](#example-scenario-building-a-landing-page)
- [When to Use Each](#when-each-version-shines)
- [Migration Guide](#migration-path-v1--v2)

---

## Workflow Comparison

### V1 Workflow (6 Steps)
1. Understand User Needs → Ask questions
2. Gather Design Context → Read assets
3. Create Design Plan → design-plan.md (brand + project mixed)
4. Build v0 → Real images, get approval
5. Full Build → Complete implementation
6. Verification & Delivery → Manual checks

### V2 Workflow (7 Steps)
0. **Extract Brand Context FIRST** → DESIGN_SYSTEM.md (NEW)
1. Understand User Needs → 4 locked-in inputs
2. Create Design Plan → DESIGN_PLAN.md (project-specific only)
3. Build v0 → Real images, get approval
4. Full Build → Complete implementation
5. **Iteration & Variants** → 3+ variations (NEW)
6. **Validation** → 3-prompt workflow (FORMALIZED)
7. Export & Delivery → Multiple formats

---

## Feature Comparison Table

| Feature | V1 | V2 | Impact |
|---------|----|----|--------|
| Design System Extraction | Optional | **Mandatory Step 0** | Brand consistency |
| System vs Plan | Mixed | **Separated files** | Reusability |
| Real Images | Emphasized | **Double-emphasized** | Better feedback |
| Variants | Generic | **Structured progression** | Clear options |
| Taste Philosophy | Implicit | **Explicit** | User decides |
| Validation | Manual | **3-prompt workflow** | Quality assurance |
| Slide Decks | Brief mention | **Primary use case** | Feature parity |
| Total Lines | 3,680 | **4,647 (+26%)** | More comprehensive |

---

## Example Scenario: Building a Landing Page

### V1 Approach
**Input:** "Build a landing page for my SaaS"

**Process:**
1. Ask 4 questions
2. Create design-plan.md (make up colors/fonts)
3. Build v0
4. Build final
5. Deliver

**Output:** One polished page, generic design system

**Time:** 1-2 hours

---

### V2 Approach
**Input:** "Build a landing page for my SaaS" + existing site URL

**Process:**
0. Extract brand from existing site → DESIGN_SYSTEM.md
1. Ask 4 questions (goal, layout, content, constraints)
2. Create DESIGN_PLAN.md (references DESIGN_SYSTEM.md)
3. Build v0
4. Build final
5. Generate 3 variants (safe → vibrant → bold)
6. Validate (accessibility, responsive, A/B tests)
7. Export (HTML, PDF, screenshots)

**Output:** Three variants, reusable design system, validated

**Time:** 2-3 hours (but system reusable for future projects)

---

## When Each Version Shines

### V1 Best For:
✅ Quick prototypes  
✅ Single deliverables  
✅ Personal projects  
✅ No brand assets available  
✅ Learning the workflow

### V2 Best For:
✅ Professional deliverables  
✅ Multi-project portfolios  
✅ Fundraising materials  
✅ Brand consistency critical  
✅ Variant exploration needed  
✅ Have existing brand assets

---

## Migration Path: V1 → V2

### Keep V1 if:
- Doing one-off prototypes
- Speed > brand consistency
- No brand assets to extract

### Upgrade to V2 if:
- Working on enterprise projects
- Have brand assets (logo, site, docs)
- Need variant options
- Want validated outputs

**Migration:** Copy V2 SKILL.md to `~/.claude/skills/claude-design/`

---

## Recommendation

**For most users: V2**

Why:
- Design system extraction saves hours on future projects
- Brand-rooted designs > generic AI output
- Validation built-in
- Variant generation gives options
- Only slightly slower, but much higher quality

**Trade-off:** 1 extra step (Step 0), but creates reusable asset

---

**The bar is "stunning," not "functional."** ✨**
- You have brand assets (logos, design docs, existing sites)
- You want maximum brand consistency across projects
- You're working on high-stakes deliverables (fundraising decks, marketing pages)
- You want structured variant exploration (safe → ambitious)

---

## Workflow Comparison

### V1 Workflow (6 Steps)
```
1. Understand User Needs
   └─ Ask up to 4 questions (if needed)

2. Gather Design Context
   └─ Read brand assets if provided

3. Create Design Plan (design-plan.md)
   └─ Mix brand + project decisions

4. Build v0 with Real Images
   └─ Get early approval

5. Full Build
   └─ Complete states, interactions

6. Verification & Delivery
   └─ Manual checklist, open in browser
```

### V2 Workflow (7 Steps)
```
0. Extract Brand Context FIRST (NEW)
   ├─ Analyze all brand assets
   ├─ Create DESIGN_SYSTEM.md (reusable)
   └─ Get user approval

1. Understand User Needs
   └─ Ask 4 questions (goal, layout, content, constraints)

2. Create Design Plan (DESIGN_PLAN.md)
   └─ Project-specific only (references DESIGN_SYSTEM.md)

3. Build v0 with Real Images
   └─ Get early approval

4. Full Build
   └─ Complete states, interactions

5. Iteration & Variants (NEW)
   ├─ Variant 1: Safe & by-the-book
   ├─ Variant 2: Moderate experimentation
   └─ Variant 3: Ambitious & daring

6. Validation (FORMALIZED)
   ├─ Accessibility check (WCAG 2.1 AA)
   ├─ Responsive previews (desktop/tablet/mobile)
   └─ A/B test suggestions

7. Export & Delivery
   └─ Multiple formats (HTML, PDF, screenshots, bundle)
```

---

## Feature Comparison

| Feature | V1 | V2 |
|---------|----|----|
| **Design System Extraction** | Optional, ad-hoc | **Mandatory Step 0** |
| **Design System File** | Mixed in design-plan.md | **Separate DESIGN_SYSTEM.md** |
| **Design Plan File** | design-plan.md (brand + project) | **DESIGN_PLAN.md (project only)** |
| **Real Images in v0** | Emphasized | **Double-emphasized + why** |
| **Variant Strategy** | Generic "3 variants" | **Structured: safe → ambitious** |
| **Taste Philosophy** | Implicit | **Explicit throughout** |
| **Validation** | Manual checklist | **3-prompt workflow** |
| **Export Options** | Basic (open in browser) | **Full suite (PDF, screenshots, bundle)** |
| **Slide Decks** | Brief mention | **Full primary use case** |
| **Power User Hacks** | None | **getdesign.md brand copying** |
| **Great Prompt Template** | Not defined | **4 locked-in inputs (goal, layout, content, constraints)** |

---

## Philosophy Comparison

### V1 Philosophy
> "The bar is 'stunning,' not 'functional.' Every pixel is intentional."

**Focus:** Create high-quality design artifacts using HTML.

**Approach:** Follow 6-step workflow to build polished outputs.

---

### V2 Philosophy
> "AI generates 10 variations in 10 minutes. You know which one to ship. **Taste is all you need.**"

**Focus:** Create system-rooted design options for user to choose from.

**Approach:** Extract design system first, generate variants, user exercises taste.

**Key Insight:** Tools got cheap (AI generates fast). Taste got expensive (knowing what ships).

---

## Example: Building a Landing Page

### V1 Approach
```
User: "Build a landing page for my SaaS product"