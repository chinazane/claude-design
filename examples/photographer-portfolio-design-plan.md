# Design Plan: Landscape & Nature Photography Portfolio

## Photography Style
**Landscape & Nature** - Outdoor, environmental, scenic photography

## Visual Tone
**Minimal & Elegant** - Clean, refined, lots of whitespace

## Design Decisions

### Color Palette
Since this is nature/landscape photography, I'll create an earthy, sophisticated palette that complements natural imagery without competing:

- **Primary**: `#2C5F4F` - Deep forest green (subtle accent, used sparingly)
- **Secondary**: `#8B7355` - Warm earth brown (for hover states, subtle elements)
- **Neutral Dark**: `#1A1A1A` - Almost black (text, strong contrast)
- **Neutral Mid**: `#6B7280` - Soft gray (secondary text)
- **Neutral Light**: `#F5F5F5` - Off-white (backgrounds, cards)
- **Background**: `#FFFFFF` - Pure white (main background)

**Philosophy**: Monochrome-dominant with earth tones used as whispers, not shouts. The photography is the color.

### Typography
- **Heading**: Clash Display (elegant display font, distinctive but not trendy)
- **Body**: DM Sans (clean, readable humanist sans-serif)
- **Accent**: Space Grotesk (for photographer name/logo)

Loaded from Google Fonts (avoiding Inter, Roboto, Arial, system-ui)

### Spacing System
- Base unit: **8px**
- Scale: 8, 16, 24, 32, 48, 64, 96, 128, 160, 200

Generous whitespace to create breathing room and elegance.

### Border Radius
- **None** (0px) for images - sharp, editorial feel
- **Small**: 4px (buttons only)
- Everything else: sharp edges for modern, gallery-like aesthetic

### Shadow Hierarchy
Subtle, minimal shadows:
- Level 1: `0 1px 3px rgba(0,0,0,0.06)` - barely visible
- Level 2: `0 4px 12px rgba(0,0,0,0.08)` - soft lift
- Level 3: `0 8px 24px rgba(0,0,0,0.10)` - cards on hover

### Motion Style
- Easing: `cubic-bezier(0.4, 0, 0.2, 1)` - smooth, professional
- Duration: 300ms (standard), 400ms (images), 200ms (micro)
- Triggers: hover, scroll reveal

### Layout Structure

**Hero Section:**
- Full-width, full-height viewport image (3:2 landscape placeholder)
- Minimal overlay with photographer name + tagline
- Scroll indicator

**Portfolio Grid:**
- Masonry-style grid (varying heights, maintains aspect ratios)
- 3 columns on desktop, 2 on tablet, 1 on mobile
- Generous gaps (32px+)
- Hover: subtle scale + shadow

**About Section:**
- Side-by-side: portrait photo + bio text
- Asymmetric layout for visual interest
- Minimal, focused copy

**Contact/CTA:**
- Clean form or simple contact details
- Prominent but not aggressive CTA
- Email, possibly Instagram link

### Image Placeholders
All placeholders will use:
- Landscape ratios: 3:2, 16:9, 2:1
- Subtle gray backgrounds with centered labels
- Aspect-ratio CSS to prevent layout shift

### Assumptions
1. Photographer wants a **gallery-like** experience (not a commercial/agency site)
2. Target audience: **potential clients + art buyers + gallery curators**
3. Mobile-friendly but **desktop-first** (photography best viewed large)
4. No e-commerce, no blog - pure portfolio showcase
5. Single page (homepage) with potential for "View Full Project" links

### Anti-Cliché Checklist
- ✅ No purple-pink gradients
- ✅ No Inter/Roboto fonts
- ✅ No left-border accent cards
- ✅ No emoji
- ✅ No fabricated testimonials
- ✅ Placeholders clearly marked (not stock photos)
