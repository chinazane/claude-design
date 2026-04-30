# 📁 Claude Design Skill - Complete Package

**Created:** 2026-04-29  
**Status:** ✅ Production-Ready  
**Version:** V2 (Optimized)

---

## 📦 What's in This Folder

```
ClaudeDesign/
├── 📁 skill/                           # Claude Design Skill V2
│   ├── SKILL.md                        # Main skill instructions
│   ├── README.md                       # User guide
│   ├── OPTIMIZATION_V2.md              # Optimization notes
│   └── references/                     # Reference materials
│       ├── starter-components.md
│       ├── design-principles.md
│       ├── css-patterns.md
│       ├── tool-mappings.md
│       └── verification-checklist.md
│
├── 📁 examples/                        # Example outputs
│   ├── photographer-portfolio-v0.html
│   ├── photographer-portfolio-design-plan.md
│   ├── underwater-datacenter-landing.html
│   └── underwater-datacenter-design-plan.md
│
├── 📁 docs/                            # Documentation
│   ├── CLAUDE_DESIGN_V2_SUMMARY.md
│   ├── V1_VS_V2_COMPARISON.md
│   ├── SKILL_OPTIMIZATION_SUMMARY.md
│   ├── Claude-Design-Sys-Prompt.txt
│   └── COMPLETE.txt
│
└── 📄 README.md                        # This file
```

---

## 🚀 Quick Start

### Installation

```bash
# Install to Claude Code skills directory
cp -r skill ~/.claude/skills/claude-design
```

### Usage

```
"Build a landing page for my startup"
"Create a pitch deck for our sales team"
"Design an animated explainer video"
```

---

## 📚 Documentation Index

### Start Here
1. **[docs/V1_VS_V2_COMPARISON.md](./docs/V1_VS_V2_COMPARISON.md)** - Which version should I use?
2. **[docs/CLAUDE_DESIGN_V2_SUMMARY.md](./docs/CLAUDE_DESIGN_V2_SUMMARY.md)** - Complete V2 guide

### Core Skill Files
- **[skill/SKILL.md](./skill/SKILL.md)** - Main skill instructions
- **[skill/README.md](./skill/README.md)** - User guide
- **[skill/OPTIMIZATION_V2.md](./skill/OPTIMIZATION_V2.md)** - What changed in V2

### Reference Materials
- **[skill/references/starter-components.md](./skill/references/starter-components.md)** - Deck engine, device frames
- **[skill/references/design-principles.md](./skill/references/design-principles.md)** - Anti-cliché rules
- **[skill/references/css-patterns.md](./skill/references/css-patterns.md)** - Grid alignment, responsive patterns
- **[skill/references/tool-mappings.md](./skill/references/tool-mappings.md)** - Claude Design → Claude Code
- **[skill/references/verification-checklist.md](./skill/references/verification-checklist.md)** - Quality checklist

### Examples
- **[examples/underwater-datacenter-landing.html](./examples/underwater-datacenter-landing.html)** - High-stakes fundraising page ($100M raise)
- **[examples/photographer-portfolio-v0.html](./examples/photographer-portfolio-v0.html)** - Minimal, elegant homepage

---

## 🎯 Key Features

✅ **Step 0:** Mandatory brand context extraction  
✅ Separated DESIGN_SYSTEM.md (reusable) from DESIGN_PLAN.md (project-specific)  
✅ "Taste is all you need" philosophy  
✅ Structured variant strategy (safe → ambitious)  
✅ Formalized validation (accessibility, responsive, A/B tests)  
✅ Enhanced export options (HTML, PDF, screenshots, bundles)  
✅ Power user hack: getdesign.md brand copying  
✅ 4 locked-in inputs for great prompts (goal, layout, content, constraints)  
✅ Battle-tested with real projects

---

## 🧪 Example Projects

1. **Photographer Portfolio**
   - Minimal, elegant homepage with grid layout
   - Fixed grid alignment issues (varying aspect-ratios)
   - Real Unsplash images from start

2. **Underwater Datacenter Landing Page**
   - High-stakes fundraising page ($100M raise)
   - Premium polish (deep ocean theme, Space Grotesk + DM Sans)
   - Comprehensive design plan and brand system

**See:** [examples/](./examples/) folder for HTML files and design plans

---

## 📖 Core Philosophy

> "AI generates 10 variations in 10 minutes. You know which one to ship. **Taste is all you need.**"

> "The bar is 'stunning,' not 'functional.' Every pixel is intentional."

**Insight:** Tools got cheap (AI generates fast). Taste got expensive (knowing what ships).

---

## 🔄 Version History

**V2 (2026-04-29) - Current**
- Based on Ruben Hassid's Claude Design article (April 2026)
- Added Step 0: Extract brand context
- Separated design system from design plan
- Formalized variant and validation workflows
- 839-line SKILL.md with comprehensive references
- Battle-tested with photographer portfolio and datacenter landing page

---

## 📊 Project Statistics

- **SKILL.md:** 839 lines
- **Total:** ~4,647 lines across all skill files
- **References:** 5 comprehensive reference files
- **Examples:** 2 complete projects with design plans
- **Documentation:** 5 detailed guides

---

## 🎨 Design Principles

### Avoid AI Clichés
❌ Purple-pink-blue gradients  
❌ Inter/Roboto/Arial fonts everywhere  
❌ Rounded cards with left-border accent  
❌ Fabricated stats or fake testimonials  
❌ Generic gradient buttons

### Use Instead
✅ Brand-specific colors or oklch() palettes  
✅ Distinctive fonts (Space Grotesk, DM Sans, Clash Display)  
✅ Real data or explicit placeholders `[STAT NEEDED]`  
✅ Custom styles matching brand personality  
✅ Every element earns its place

### Placeholder Philosophy
- Missing icon → `▢ Settings` or `[icon]`
- Missing image → Unsplash placeholder OR `[16:9 description]`
- Missing data → `[87% from research - verify]`
- **Placeholder > Fake** (signals "real material needed")

### Appropriate Scale
| Context | Minimum Size |
|---|---|
| Presentations (1920×1080) | ≥ 24px text (aim 32-48px) |
| Mobile mockups | ≥ 44px touch targets |
| Web body text | 18-20px (not 16px) |

---

## 🔧 Technical Details

### Supported Output Types
- Landing pages / marketing pages
- HTML slide decks (1920×1080, 16:9)
- Interactive prototypes (with device frames)
- Animated videos / demos
- Data visualization dashboards

### Tech Stack
- **React + Babel** (inline JSX with CDN scripts)
- **CSS** (oklch() colors, clamp() typography, grid/flex)
- **Chart.js / D3.js** (data visualization)
- **Google Fonts** (avoid Inter/Roboto)

### Browser Support
- Modern browsers (Chrome, Firefox, Safari, Edge)
- Responsive (mobile, tablet, desktop)
- Accessible (WCAG 2.1 AA in V2)

---

## 📞 Support & Issues

### Common Issues
1. **"Grid images misaligned"** → See [skill/references/css-patterns.md](./skill/references/css-patterns.md) for fix
2. **"AskUserQuestion validation error"** → Max 4 questions, 4 options each
3. **"Design looks generic"** → Use Step 0 to extract brand system
4. **"Need V1 vs V2 comparison"** → See [docs/V1_VS_V2_COMPARISON.md](./docs/V1_VS_V2_COMPARISON.md)

### Getting Help
- Read the skill documentation: [skill/SKILL.md](./skill/SKILL.md)
- Check reference files in [skill/references/](./skill/references/)
- Review example outputs in [examples/](./examples/)

---

## 🚀 Next Steps

### If You're New
1. Read the [skill/README.md](./skill/README.md) for an overview
2. Install the skill: `cp -r skill ~/.claude/skills/claude-design`
3. Try it: `"Build a landing page for [your product]"`

### Power Users
1. Check [skill/OPTIMIZATION_V2.md](./skill/OPTIMIZATION_V2.md) for advanced techniques
2. Use Step 0 to extract and reuse design systems
3. Explore the [skill/references/](./skill/references/) folder for patterns and components

---

## 📜 License

MIT License - Free to use, modify, and distribute.

---

## 🙏 Credits

- **Based on:** Claude Design system prompt (Anthropic, 2026)
- **Optimized from:** [Claude Design article by Ruben Hassid](https://ruben.substack.com/p/claude-design) (April 2026)
- **Tested by:** Real-world projects (photographer portfolio, underwater datacenter fundraising page)
- **Reference:** web-design-engineer skill (garden-skills collection)

---

**The bar is "stunning," not "functional."** ✨

**Taste is all you need.** 🎨
