# ✅ Claude Design Skill V2 - Complete & Optimized

## 📦 What's Saved

**Location:** `./claude-design-skill-v2/`

```
claude-design-skill-v2/
├── SKILL.md                          (839 lines) - Main skill with V2 optimizations
├── README.md                         (295 lines) - User documentation
├── OPTIMIZATION_V2.md                (405 lines) - What changed from V1 → V2
└── references/
    ├── starter-components.md         (1,066 lines) - Code templates
    ├── design-principles.md          (585 lines) - Design rules
    ├── tool-mappings.md              (721 lines) - Tool equivalents
    ├── verification-checklist.md     (373 lines) - Quality checklist
    └── css-patterns.md               (363 lines) - Common CSS solutions

Total: ~4,647 lines
```

---

## 🎯 Major V2 Optimizations

Based on [Ruben Hassid's Claude Design article](https://ruben.substack.com/p/claude-design) (April 2026)

### 1. **Step 0: Extract Brand Context First** (NEW)

**The Game-Changer:**
> "Claude Design is only as good as the design system you give it."

**What it does:**
- Analyzes all brand assets (logos, screenshots, codebase, design docs)
- Creates `DESIGN_SYSTEM.md` with:
  - Color palette (hex codes + usage rules)
  - Typography (families, weights, hierarchy)
  - Spacing system (base unit + scale)
  - Component patterns (buttons, cards, navigation)
  - Tone & voice
  - Missing elements (flagged for user)

**Why it matters:**
- Without design system → generic AI output (looks like every other AI-generated site)
- With design system → indistinguishable from in-house design team

**Example workflow:**
```
User: "Build a landing page for my SaaS"

V1: Jumps to questions → builds generic page
V2: "Do you have brand assets I can analyze first?" 
    → Extracts design system → builds on-brand page
```

---

### 2. **Separated DESIGN_SYSTEM.md from DESIGN_PLAN.md**

**V1:** Mixed brand + project in one `design-plan.md`

**V2:**
- `DESIGN_SYSTEM.md` = Brand-level (reusable across projects)
- `DESIGN_PLAN.md` = Project-specific (this landing page, this deck)

**Impact:** Design system extracted once, reused forever. Massive time savings.

---

### 3. **"Taste is All You Need" Philosophy**

Made explicit throughout the skill:

> "AI generates 10 variations in 10 minutes. You know which one to ship. Taste is the ability to say no to 9 versions and yes to 1."

**Shift in mindset:**
- **V1:** Skill tries to generate the "perfect" output
- **V2:** Skill generates options, user exercises taste to decide

**Why:** Tools got cheap (AI generates fast). Taste got expensive (knowing what to ship).

---

### 4. **Structured Variant Strategy**

**V1:** Generic "provide 3 variants"

**V2:** Clear progression:
- **Variant 1:** Safe & by-the-book (design system compliant)
- **Variant 2:** Moderate experimentation (color shifts, layout changes)
- **Variant 3:** Ambitious & daring (novel interactions, bold visuals)

**Strategy:** Start safe, progressively push boundaries. Show full spectrum.

---

### 5. **4 Locked-In Inputs for Great Prompts**

Every good prompt has:
1. **Goal:** What is this for? (fundraise, sales, demo, onboarding)
2. **Layout:** How structured? (3 tiers, hero + 4 sections, timeline)
3. **Content:** What specific data? (stats, features, testimonials)
4. **Constraints:** What limits? (mobile-first, dark mode, WCAG AA)

**Example:**
```
Create a high-fidelity landing page designed to raise $100M from Israeli VCs 
for "Governmental Underwater Datacenters" — sovereign underwater datacenter 
infrastructure for AI workloads.

Target: Israeli VC firms and government tech investors.
Tone: Premium + strategic + credible (Stripe polish + Anduril defense-tech + 
Israeli pragmatism).
```

All 4 inputs present → high-quality output.

---

### 6. **Formalized Validation Workflow**

**Before export, run these 3 prompts:**
1. "Review for contrast and accessibility. List WCAG 2.1 AA violations with fixes."
2. "Generate desktop (1440px), tablet (768px), mobile (375px) previews."
3. "Suggest 2 A/B test variations of hero section (different messaging angles)."

**Impact:** Catches accessibility issues, responsive breaks, and suggests optimization.

---

### 7. **Power User Hack: getdesign.md**

From article:
> "You can literally copy the DESIGN.md file (brand guidelines) from most brands you know."

**How it works:**
1. User: "Design this like Airbnb"
2. Download Airbnb's DESIGN.md from getdesign.md
3. Apply Airbnb's visual system to user's product
4. Result: Looks like Airbnb designed it

**In V2:** Added as Option 3 in Step 0.

---

### 8. **Enhanced Export Options**

From article's "Advanced Workflow":
- Send to Canva (not available in Claude Code)
- PPTX export
- PDF export (browser Print → Save as PDF)
- Standalone HTML
- Code bundle (zip for handoff)

**V2 adds guidance** on manual export methods in Claude Code.

---

### 9. **Real Images Emphasis Doubled**

**V1:** Emphasized real images in Step 4

**V2:** Double-emphasized + explains WHY

**Why real images matter:**
- Text placeholders (`[16:9 image]`) = ZERO visual feedback
- Real Unsplash images = user can evaluate:
  - Layout balance
  - Visual hierarchy
  - Color interaction with imagery
  - Spacing and density
  - Overall aesthetic

**From testing:** Users can't provide meaningful feedback on text placeholders. They need to SEE the design.

---

### 10. **Slide Decks as Primary Use Case**

**V1:** Mentioned slide decks briefly

**V2:** Full section with:
- Fixed 1920×1080 canvas (16:9)
- Auto-scale to viewport with `transform: scale()`
- Keyboard navigation (←→, Space, Home/End)
- Persist current slide in localStorage
- Speaker notes capability
- Large type requirements (≥32px body, ≥64px headlines)

**From article:** Slide decks are a top 3 use case (landing pages, decks, prototypes).

---

## 📊 Impact Summary

| Aspect | V1 | V2 | Impact |
|---|---|---|---|
| **Design system** | Optional | Mandatory Step 0 | ✅ On-brand, not generic |
| **Real images** | Emphasized | Double-emphasized | ✅ Better feedback |
| **Variants** | Generic "3 variants" | Safe → Ambitious | ✅ Clear progression |
| **Taste** | Implicit | Explicit philosophy | ✅ User owns decision |
| **Validation** | Manual checklist | 3-prompt workflow | ✅ Accessibility + responsive |
| **Export** | Basic | Full suite | ✅ Production-ready |
| **Workflow** | 6 steps | 7 steps (Step 0 added) | ✅ System-first approach |

---

## 🧪 Battle-Tested With

### Test 1: Photographer Portfolio (V1)
- Discovered: AskUserQuestion limits (4Q, 4O)
- Discovered: Grid alignment issues (varying aspect-ratios)
- Discovered: Real images > text placeholders

### Test 2: Underwater Datacenter Landing Page (V1)
- Applied: Real Unsplash images from start
- Applied: Design plan before coding
- Applied: Premium polish (deep ocean colors, Space Grotesk + DM Sans)

### Optimization Source: Ruben's Article (V2)
- Analyzed: Real-world Claude Design workflow
- Extracted: Design system extraction patterns
- Identified: Taste philosophy + variant strategy
- Added: Validation workflow + export options

---

## 🚀 Ready to Use

**Installation:**
```bash
# Option 1: Install to Claude Code skills
cp -r claude-design-skill-v2 ~/.claude/skills/claude-design

# Option 2: Use directly from current folder
# (Claude Code will discover it automatically)
```

**Usage:**
```
"Build a landing page for my startup"
"Create a pitch deck for our sales team" 
"Design an animated explainer video"
"Turn this screenshot into an interactive prototype"
```

---

## 📋 Quick Reference

### V2 Workflow (7 Steps)

0. **Extract Brand Context** → `DESIGN_SYSTEM.md` (fonts, colors, spacing, tone)
1. **Understand Needs** → Ask 4 questions (goal, layout, content, constraints)
2. **Design Plan** → `DESIGN_PLAN.md` (project-specific decisions)
3. **Build v0** → Structure + real Unsplash images → Get approval
4. **Full Build** → Complete states, interactions, responsive, accessibility
5. **Variants** → 3+ variations (safe → moderate → ambitious)
6. **Validate** → Accessibility, responsive, A/B tests
7. **Export** → HTML, PDF, screenshots, bundle

### Design Principles (V2)

**Avoid AI Clichés:**
- ❌ Purple-pink gradients, ❌ Inter/Roboto everywhere, ❌ Fake stats
- ✅ Brand colors / oklch(), ✅ Distinctive fonts, ✅ Real data / placeholders

**Appropriate Scale:**
- Presentations: ≥24px text (aim for 32-48px)
- Mobile: ≥44px touch targets
- Web: 18-20px body text (not 16px)

**Placeholder Philosophy:**
- Missing icon → `▢` or `[icon]`
- Missing image → Unsplash OR `[16:9 description]`
- Missing data → `[STAT NEEDED - verify with finance]`

---

## 🎨 Example Output Quality

**From V1 testing:**
- ✅ Photographer portfolio (minimal, earthy, grid-aligned)
- ✅ Underwater datacenter landing page (premium, sovereign messaging, deep ocean aesthetic)

**V2 improvements would add:**
- ✅ Extracted design system first (reusable)
- ✅ 3 variants (safe professional → vibrant tech → bold underwater video bg)
- ✅ Validation (WCAG contrast, mobile breakpoints, A/B messaging)
- ✅ Export options (standalone HTML, PDF for investors, screenshots for deck)

---

## 📂 File Locations

1. **V2 Skill (this folder):** `./claude-design-skill-v2/`
2. **V1 Skill (previous):** `./claude-design-skill/`
3. **Active Skill (if installed):** `~/.claude/skills/claude-design/`

**Recommendation:** Replace V1 with V2 if you installed V1 previously.

---

## 💡 Key Insights

### 1. Design System is Everything
Without system → looks like AI  
With system → looks like your brand

### 2. Taste Cannot Be Automated
AI generates options fast. You decide what ships.

### 3. Real Images > Placeholders
Text = no feedback. Images = full evaluation.

### 4. Tools Got Cheap, Taste Got Expensive
This skill democratizes execution. Taste remains human.

---

## 🔄 Changelog

**V2 (2026-04-29) - Based on Ruben's Article**
- Added Step 0: Extract brand context first
- Separated DESIGN_SYSTEM.md from DESIGN_PLAN.md
- Made "taste philosophy" explicit throughout
- Structured variant strategy (safe → ambitious)
- Formalized validation workflow (3 prompts)
- Enhanced export options (PDF, screenshots, bundles)
- Double-emphasized real images in v0
- Added slide deck as primary use case
- Added getdesign.md power user hack
- Added "4 locked-in inputs" for great prompts

**V1 (2024-04-29) - Initial Release**
- Complete Claude Design workflow (6 steps)
- AskUserQuestion limits documented (4Q, 4O)
- Real images in v0 emphasized
- CSS patterns reference (grid alignment)
- 4 reference files (components, principles, tools, verification)
- Battle-tested with photographer portfolio

---

**The skill is production-ready and optimized based on real-world Claude Design usage!** 🎉

**The bar is "stunning," not "functional."** ✨
