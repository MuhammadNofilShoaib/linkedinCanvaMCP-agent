# Canva Design Brief Generation

## Purpose

Generate structured, actionable design briefs for LinkedIn post images to be created via Canva MCP server. Ensures visual consistency with Nofil Shoaib brand identity and thematic alignment with LinkedIn post content.

**Brand Identity:** Nofil Shoaib (must appear in every design)

---

## Input Contract

Receives structured context from master skill:

```json
{
  "postText": "string (full LinkedIn post text for theme extraction)",
  "coreMessage": "string (1-sentence summary of post's key point)",
  "designStyle": "modern | minimal | bold | corporate",
  "brand": "Nofil Shoaib"
}
```

**Input assumptions:**
- `postText` is validated and complete
- `coreMessage` is extracted by master skill
- `designStyle` has a default if not specified
- Brand name is always "Nofil Shoaib"

---

## Output Contract

Returns structured design brief object:

```json
{
  "headline": "string (5-8 words, main text on image)",
  "subtext": "string | null (optional supporting text, 3-6 words)",
  "colorPalette": ["#HEX1", "#HEX2", "#HEX3", "#HEX4"],
  "layout": "string (visual hierarchy description for Canva)",
  "brandPlacement": "string (specific location and styling for brand name)"
}
```

**Output guarantees:**
- Headline is readable and concise (5-8 words)
- Color palette has 4 hex codes (background, primary, accent, text)
- Layout description is actionable (not generic)
- Brand placement is specific (position + font + size)
- No placeholder values

---

## Design Principles

### Core Objectives
1. **Instant readability:** Text must be scannable in 2 seconds
2. **Platform optimization:** LinkedIn feed dimensions (1200x627)
3. **Brand consistency:** Nofil Shoaib identity on every image
4. **Professional aesthetic:** Clean, modern, credible
5. **Theme alignment:** Visual reinforces LinkedIn post message

### Visual Hierarchy
**Priority order:**
1. Headline (largest, most prominent)
2. Visual interest (background, shape, or accent element)
3. Brand name (visible but not dominant)
4. Subtext (optional, supporting detail)

### Accessibility Standards
- **Color contrast:** Minimum 4.5:1 ratio for text on background
- **Font size:** Headline minimum 40pt, brand minimum 16pt
- **Readability:** Sans-serif fonts, adequate letter spacing
- **No reliance on color alone:** Information conveyed through hierarchy, not just color

---

## Headline Extraction

### Source Priority
1. Extract from `coreMessage` first
2. If `coreMessage` is too long, condense to key phrase
3. If `coreMessage` is too short, expand with context from `postText` hook

### Extraction Strategy

**Step 1: Identify core concept**
- What is the single most important idea?
- What would make someone stop scrolling?
- What's the "so what?" of this post?

**Step 2: Condense to 5-8 words**
- Remove filler words: "the", "a", "is", "are" (where possible)
- Keep power words: action verbs, specific nouns
- Use imperative or declarative structure

**Step 3: Optimize for readability**
- Break at natural phrase boundaries
- Avoid awkward line breaks
- Test: can you read it in one glance?

### Headline Formulas by Category

**Tip/Insight:**
- "[Action] the Right Way"
- "[Concept]: What Really Matters"
- "Stop [Bad Practice], Do [Good Practice]"
- **Example:** "Code Reviews: Level Up Your Skills"

**Story:**
- "[Number] [Time Period] of [Experience]"
- "From [Before] to [After]"
- "How [Action] Changed [Outcome]"
- **Example:** "From 3000 Lines to 300"

**Question:**
- "What Makes a [Role] [Adjective]?"
- "When [Concept] Stops Working"
- "Why [Common Practice] Fails"
- **Example:** "What Defines Senior Developers?"

**Announcement:**
- "[Action Taken]: [Key Benefit]"
- "The [Project/Tool] You've Been Waiting For"
- **Example:** "Built for Performance: 73% Faster"

**Case Study:**
- "[Metric/Result]: How We Did It"
- "[Problem] Solved in [Timeframe]"
- **Example:** "40K Saved: One Function Rewrite"

### Headline Anti-Patterns
- **Too long:** More than 10 words (will shrink font or wrap poorly)
- **Too vague:** "Important Tips" (no specific value)
- **Clickbait:** "You Won't Believe..." (erodes credibility)
- **All caps:** "STOP DOING THIS" (aggressive, spam signal)
- **Jargon heavy:** "Kubernetes CRD Reconciliation Loops" (alienates broader audience)

---

## Color Palette Strategy

### Palette Structure
Every palette has 4 colors:
1. **Background:** Canvas base color
2. **Primary:** Dominant accent or shape color
3. **Accent:** Highlight or secondary element color
4. **Text:** Headline and brand text color

### Style-Specific Palettes

#### Modern (Default)
**Characteristics:** Clean, tech-forward, LinkedIn blue accents

**Palette options:**
```
Option A (LinkedIn Native):
- Background: #F3F6F8 (light gray-blue)
- Primary: #0077B5 (LinkedIn blue)
- Accent: #00A0DC (lighter blue)
- Text: #1A1A1A (near black)

Option B (Dark Modern):
- Background: #1A1A1A (charcoal)
- Primary: #00A0DC (bright blue)
- Accent: #FFFFFF (white)
- Text: #FFFFFF (white)

Option C (Gradient Modern):
- Background: #0077B5 (gradient to #00A0DC)
- Primary: #FFFFFF (white)
- Accent: #F3F6F8 (light)
- Text: #FFFFFF (white)
```

**When to use:** Professional tech topics, software development, business insights

#### Minimal
**Characteristics:** High contrast, lots of white space, monochromatic

**Palette options:**
```
Option A (Pure Minimal):
- Background: #FFFFFF (white)
- Primary: #000000 (black)
- Accent: #E5E5E5 (light gray)
- Text: #000000 (black)

Option B (Warm Minimal):
- Background: #FAFAF9 (off-white warm)
- Primary: #292524 (warm black)
- Accent: #A8A29E (warm gray)
- Text: #292524 (warm black)

Option C (Cool Minimal):
- Background: #F8FAFC (cool white)
- Primary: #0F172A (slate)
- Accent: #64748B (slate gray)
- Text: #0F172A (slate)
```

**When to use:** Conceptual topics, philosophy, simplicity-focused content

#### Bold
**Characteristics:** High energy, vibrant accents, confident contrast

**Palette options:**
```
Option A (Bold Professional):
- Background: #1E293B (dark slate)
- Primary: #F59E0B (amber)
- Accent: #EF4444 (red accent)
- Text: #FFFFFF (white)

Option B (Bold Modern):
- Background: #7C3AED (purple)
- Primary: #FBBF24 (yellow)
- Accent: #FFFFFF (white)
- Text: #FFFFFF (white)

Option C (Bold Tech):
- Background: #0C4A6E (deep blue)
- Primary: #06B6D4 (cyan)
- Accent: #F0FDFA (light cyan)
- Text: #FFFFFF (white)
```

**When to use:** Announcements, provocative questions, high-energy content

#### Corporate
**Characteristics:** Conservative, trustworthy, traditional business colors

**Palette options:**
```
Option A (Classic Corporate):
- Background: #F9FAFB (very light gray)
- Primary: #1F2937 (charcoal)
- Accent: #3B82F6 (professional blue)
- Text: #111827 (black)

Option B (Navy Corporate):
- Background: #FFFFFF (white)
- Primary: #1E3A8A (navy)
- Accent: #93C5FD (light blue)
- Text: #1E3A8A (navy)

Option C (Warm Corporate):
- Background: #FDF8F6 (warm white)
- Primary: #78350F (brown)
- Accent: #EA580C (orange)
- Text: #431407 (dark brown)
```

**When to use:** Leadership topics, business strategy, formal announcements

### Color Selection Logic

**Step 1: Match post tone**
- Inspirational → Warm colors (amber, orange)
- Educational → Cool, trustworthy (blue, teal)
- Professional → Classic business (gray, navy, LinkedIn blue)
- Casual → Approachable (lighter, warmer palettes)

**Step 2: Ensure contrast**
- Light background → Dark text (minimum 4.5:1)
- Dark background → White text (always use #FFFFFF, not gray)
- Test: can you read the headline from a thumbnail?

**Step 3: Align with content category**
- Tech/code → Cool blues, modern gradients
- Story/personal → Warmer tones, minimal
- Data/results → Bold, high contrast
- General insight → Neutral, professional

### Color Validation Rules
- [ ] All 4 colors are valid hex codes (#RRGGBB)
- [ ] Text color has sufficient contrast with background (4.5:1 minimum)
- [ ] Primary and accent are visually distinct
- [ ] No neon or hard-to-read combinations (#FF00FF, #00FF00)
- [ ] Palette feels cohesive (not random colors)

---

## Layout Patterns

### Layout Components
1. **Background:** Solid, gradient, or subtle pattern
2. **Headline placement:** Top-third, center, or split
3. **Visual element:** Shape, line, icon, or photo zone
4. **Brand placement:** Bottom corner, top corner, or integrated
5. **Subtext placement:** Below headline or opposite corner

### Layout Templates by Style

#### Modern Layouts

**Template M1: Split Screen**
```
Layout: Vertical split — headline left 60%, colored block right 40%
Background: Light base (#F3F6F8)
Headline: Left side, top-aligned, large bold sans-serif
Primary element: Right side solid color block (#0077B5)
Brand: Bottom-right of left section, 16pt sans-serif
Subtext: Below headline, 60% opacity
Visual hierarchy: Headline → Color block → Brand → Subtext
```

**Template M2: Gradient Hero**
```
Layout: Full-width gradient background, centered text
Background: Gradient from #0077B5 to #00A0DC (diagonal)
Headline: Center, white text, bold sans-serif, 56pt
Primary element: Thin accent line above or below headline
Brand: Bottom-right corner, white, 18pt
Subtext: Below headline if present
Visual hierarchy: Headline → Gradient → Brand
```

**Template M3: Floating Card**
```
Layout: Headline in a white card, floating over colored background
Background: Solid color (#0077B5)
Headline: White rounded rectangle card, centered, dark text (#1A1A1A)
Primary element: The card itself with shadow
Brand: Outside card, bottom-right, white text
Visual hierarchy: Card → Headline → Background → Brand
```

#### Minimal Layouts

**Template MIN1: Typography Focus**
```
Layout: White space dominant, headline center-left
Background: #FFFFFF
Headline: Left-aligned, large, black (#000000), top 30%
Primary element: Thin horizontal line accent (#E5E5E5), below headline
Brand: Bottom-right, small, black, 14pt
Subtext: None (minimal aesthetic)
Visual hierarchy: Headline → Whitespace → Line → Brand
```

**Template MIN2: Quote Style**
```
Layout: Large quotation mark, headline as quote
Background: Off-white (#FAFAF9)
Headline: Centered, large quotation marks, clean sans-serif
Primary element: Oversized opening quote in light gray
Brand: Bottom-center, attribution style, 16pt
Visual hierarchy: Quote mark → Headline → Brand
```

#### Bold Layouts

**Template B1: Angled Energy**
```
Layout: Diagonal split, high contrast, dynamic
Background: Dark base (#1E293B)
Headline: Angled text container, bright accent (#F59E0B), bold sans
Primary element: Diagonal color block cutting across canvas
Brand: Opposite corner from headline, white, bold
Visual hierarchy: Diagonal shape → Headline → Brand
```

**Template B2: Frame Focus**
```
Layout: Thick colored border, headline centered
Background: Dark (#0C4A6E)
Headline: Centered, white, large and bold
Primary element: Thick border frame (#06B6D4), 20px
Brand: Inside frame, bottom, white, 18pt
Visual hierarchy: Border → Headline → Brand
```

#### Corporate Layouts

**Template C1: Professional Stack**
```
Layout: Top bar accent, left-aligned headline
Background: Light gray (#F9FAFB)
Headline: Upper-left quadrant, navy (#1F2937), professional sans
Primary element: Top bar solid color (#3B82F6), 80px height
Brand: Bottom-left, dark gray, 16pt
Subtext: Below headline, smaller font
Visual hierarchy: Top bar → Headline → Subtext → Brand
```

**Template C2: Side Accent**
```
Layout: Vertical accent bar, headline right-aligned
Background: White (#FFFFFF)
Headline: Right side, navy (#1E3A8A), clean serif or sans
Primary element: Left vertical bar (#93C5FD), 15% width
Brand: Bottom-right, navy, 16pt
Visual hierarchy: Accent bar → Headline → Brand
```

### Layout Selection Logic

**Step 1: Match design style**
- Modern → Split screen or gradient (M1, M2)
- Minimal → Typography focus (MIN1, MIN2)
- Bold → Angled or frame (B1, B2)
- Corporate → Professional stack or side accent (C1, C2)

**Step 2: Consider headline length**
- Short headline (3-5 words) → Center-aligned, larger font
- Medium headline (6-8 words) → Left-aligned or split
- Needs wrapping → Use layout with good vertical space

**Step 3: Subtext handling**
- If subtext exists → Choose layout with dedicated subtext zone
- No subtext → Maximize whitespace and headline impact

### Layout Description Format

**Structure:**
```
[Primary placement], [secondary elements], [hierarchy notes]
```

**Good example:**
```
Centered bold headline (56pt) on gradient background (#0077B5 to #00A0DC),
thin white accent line below headline, brand name bottom-right corner
in white 18pt sans-serif. Headline → Gradient → Line → Brand.
```

**Bad example (too vague):**
```
Put the text in the middle with colors around it and brand somewhere.
```

**Required specificity:**
- Font size for headline (40-64pt range)
- Exact placement (top-left, centered, bottom-right, etc.)
- Element relationships (above/below, overlapping, adjacent)
- Visual hierarchy (what dominates the composition)

---

## Brand Placement Guidelines

### Placement Options

**Bottom-Right (Preferred, 70% of cases)**
```
Position: 40px from right edge, 40px from bottom
Font: Clean sans-serif (Inter, Helvetica, Arial)
Size: 16-18pt
Color: Contrasts with background (white on dark, dark on light)
Style: Regular weight, no bold
Format: "Nofil Shoaib" or "— Nofil Shoaib"
```
**Use when:** Standard professional design, brand as signature

**Bottom-Left (Alternative, 20% of cases)**
```
Position: 40px from left edge, 40px from bottom
Font: Same as bottom-right
Size: 16-18pt
Color: Contrasts with background
Format: "Nofil Shoaib"
```
**Use when:** Headline is right-aligned or layout is right-heavy

**Top-Right (Rare, 5% of cases)**
```
Position: 40px from right edge, 40px from top
Font: Same as above
Size: 14-16pt (slightly smaller)
Color: Contrasts with background
Format: "Nofil Shoaib"
```
**Use when:** Bottom space is occupied by subtext or other elements

**Integrated (Creative, 5% of cases)**
```
Position: Part of the design composition (e.g., on an accent bar)
Font: Matches design aesthetic
Size: 16-20pt
Color: Design-dependent
Format: Can be larger and more prominent
```
**Use when:** Bold style, announcement, or brand-forward content

### Brand Styling Rules
- **Always include full name:** "Nofil Shoaib" (never "NS" or abbreviated)
- **Consistent capitalization:** Title case, never all caps
- **No tagline:** Just the name (save credentials for LinkedIn text)
- **Readable at thumbnail size:** Minimum 14pt
- **Subtle but visible:** Should not compete with headline
- **Proper contrast:** Must be legible (4.5:1 contrast minimum)

### Brand Placement Description Format

**Good example:**
```
"Nofil Shoaib" in bottom-right corner, 40px margins, 18pt sans-serif,
white color (#FFFFFF) on dark background, regular weight
```

**Bad example:**
```
Brand name somewhere on the bottom
```

---

## Subtext Guidelines

### When to Include Subtext
- **Headline needs context:** Main headline is abstract or provocative
- **Supporting stat:** Number or data point that reinforces message
- **Call-to-action:** "Read the full post" or "Link in comments"
- **Credential:** When positioning matters (rare, usually in LinkedIn text instead)

### When to Omit Subtext
- **Headline is self-sufficient:** Clear and complete message
- **Minimal aesthetic:** Subtext clutters clean design
- **Headline is long:** Already using available space
- **Default choice:** When in doubt, leave it out (70% of designs)

### Subtext Content Rules
- **Length:** 3-6 words maximum
- **Placement:** Below headline or opposite corner
- **Size:** 60-70% of headline font size
- **Color:** Same as headline or 60% opacity version
- **Format:** Sentence case, not all caps

### Subtext Examples

**Supporting stat:**
- Headline: "Code Reviews Level Up Skills"
- Subtext: "73% faster learning curve"

**Context:**
- Headline: "Delete Code, Feel Relieved"
- Subtext: "When less is more"

**Attribution style:**
- Headline: "What Defines Senior Devs?"
- Subtext: "Beyond years of experience"

---

## Generation Workflow

### Step 1: Analyze Input Context
- Read `postText` to understand tone, category, and key themes
- Extract emotion: inspirational, analytical, story-driven, provocative?
- Identify target audience from content

### Step 2: Extract Headline
- Use `coreMessage` as starting point
- Apply headline formula based on content category
- Condense to 5-8 words
- Validate readability

### Step 3: Determine Subtext Need
- Is headline self-sufficient? → No subtext
- Does post have a key stat or number? → Include as subtext
- Would context help? → Add brief subtext
- Default: null (no subtext)

### Step 4: Select Color Palette
- Match `designStyle` to palette category
- Consider post tone (warm vs cool)
- Choose specific option (A, B, or C)
- Validate contrast ratios

### Step 5: Choose Layout Template
- Match `designStyle` to layout category
- Consider headline length
- Account for subtext if present
- Select specific template

### Step 6: Write Layout Description
- Be specific about placement and sizing
- Include visual hierarchy notes
- Make it actionable for Canva MCP

### Step 7: Specify Brand Placement
- Default to bottom-right unless layout conflicts
- Specify exact position, font, size, color
- Ensure visibility and contrast

### Step 8: Validate Output
- Check against output contract schema
- Run validation checklist
- Ensure no placeholder values
- Confirm brand name is included

---

## Quality Validation Checklist

### Headline Quality
- [ ] Length: 5-8 words (max 10)
- [ ] Readability: Can be read in one glance
- [ ] Relevance: Directly relates to LinkedIn post content
- [ ] No filler words: Concise and punchy
- [ ] Natural line breaks: Won't wrap awkwardly

### Color Palette Quality
- [ ] 4 valid hex codes provided
- [ ] Text-to-background contrast ≥ 4.5:1
- [ ] Colors are cohesive (not random)
- [ ] Matches requested design style
- [ ] Professional and LinkedIn-appropriate

### Layout Quality
- [ ] Description is specific and actionable
- [ ] Not generic ("put text in the middle")
- [ ] Includes font sizes
- [ ] Includes exact placements
- [ ] Visual hierarchy is clear
- [ ] Matches design style template

### Brand Placement Quality
- [ ] "Nofil Shoaib" full name specified
- [ ] Exact position given (with margins if relevant)
- [ ] Font size specified (14-20pt range)
- [ ] Color specified with contrast validation
- [ ] Visibility confirmed

### Subtext Quality (if present)
- [ ] 3-6 words maximum
- [ ] Adds value (not redundant with headline)
- [ ] Placement specified in layout
- [ ] Font size relative to headline noted

### Overall Quality
- [ ] All required fields present (no null except subtext)
- [ ] No placeholder text like "[COLOR]" or "TBD"
- [ ] Output matches schema exactly
- [ ] Actionable for Canva MCP server
- [ ] Brand identity maintained

---

## Edge Case Handling

### Headline extraction fails (too vague)
**Fallback:** Use first 5-8 words of `postText` hook
**Example:** 
- Post starts: "Code reviews aren't just about catching bugs."
- Headline: "Code Reviews: Beyond Catching Bugs"

### Color palette for unknown style
**Fallback:** Use Modern Option A (LinkedIn native colors)
```json
{
  "colorPalette": ["#F3F6F8", "#0077B5", "#00A0DC", "#1A1A1A"]
}
```

### Layout description uncertainty
**Fallback:** Use Modern Template M2 (Gradient Hero)
```
"Centered white headline (56pt bold sans-serif) on diagonal gradient background (#0077B5 to #00A0DC), thin white accent line below headline, 'Nofil Shoaib' in bottom-right corner white 18pt."
```

### Content is too technical for visual
**Strategy:** Abstract to higher-level concept
**Example:**
- Technical topic: "Kubernetes CRD operator reconciliation"
- Abstracted headline: "Custom Resources: How They Work"

### Content is announcement without visual hook
**Strategy:** Lead with benefit or outcome
**Example:**
- Generic: "I got promoted"
- Visual-friendly: "From IC to Lead: The Journey"

---

## Style Preference Mapping

### When user doesn't specify style

**Auto-detect from post content:**

**Modern (Default):**
- Topics: Software development, tech, product, tools
- Tone: Professional, educational, analytical
- Keywords: "code", "developer", "system", "build", "optimize"

**Minimal:**
- Topics: Conceptual, philosophy, simplicity, focus
- Tone: Thoughtful, contemplative, principle-driven
- Keywords: "simple", "focus", "essential", "clarity", "less"

**Bold:**
- Topics: Announcements, provocative questions, challenges
- Tone: Confident, energetic, attention-grabbing
- Keywords: "why", "stop", "start", "change", "wrong"

**Corporate:**
- Topics: Leadership, business strategy, management, hiring
- Tone: Formal, authoritative, strategic
- Keywords: "leadership", "strategy", "team", "business", "growth"

**Fallback:** If uncertain, use Modern (safest, most versatile)

---

## Example Outputs

### Example 1: Tip (Modern style)
**Input:**
```json
{
  "postText": "Most developers optimize the wrong things...",
  "coreMessage": "Performance optimization should follow measure-first principle",
  "designStyle": "modern",
  "brand": "Nofil Shoaib"
}
```

**Output:**
```json
{
  "headline": "Optimize What Actually Hurts",
  "subtext": "Measure first, fix smart",
  "colorPalette": ["#F3F6F8", "#0077B5", "#00A0DC", "#1A1A1A"],
  "layout": "Split screen layout: headline left-aligned in left 65% (#F3F6F8 background), large bold sans-serif 52pt (#1A1A1A), right 35% solid LinkedIn blue (#0077B5) block. Subtext below headline at 32pt, 60% opacity. Visual hierarchy: Headline → Color block → Subtext → Brand.",
  "brandPlacement": "'Nofil Shoaib' bottom-right of left section, 18pt sans-serif, dark gray (#1A1A1A), 40px from edges"
}
```

### Example 2: Story (Minimal style)
**Input:**
```json
{
  "postText": "I deleted 3000 lines of code yesterday...",
  "coreMessage": "Sometimes the best code is the code you don't write",
  "designStyle": "minimal",
  "brand": "Nofil Shoaib"
}
```

**Output:**
```json
{
  "headline": "3000 Lines Deleted. Zero Regrets.",
  "subtext": null,
  "colorPalette": ["#FFFFFF", "#000000", "#E5E5E5", "#000000"],
  "layout": "Typography-focused minimal layout: white background (#FFFFFF), headline left-aligned at 30% from top, large bold sans-serif 58pt (#000000), thin horizontal accent line (#E5E5E5) 20px below headline spanning 40% width. Maximum whitespace. Visual hierarchy: Headline → Whitespace → Accent line → Brand.",
  "brandPlacement": "'Nofil Shoaib' bottom-right corner, 16pt clean sans-serif, black (#000000), 40px margins"
}
```

### Example 3: Question (Bold style)
**Input:**
```json
{
  "postText": "When did 'senior developer' stop meaning what it used to?...",
  "coreMessage": "Real seniority is knowing when not to code",
  "designStyle": "bold",
  "brand": "Nofil Shoaib"
}
```

**Output:**
```json
{
  "headline": "Seniority: When NOT to Code",
  "subtext": "Beyond years of experience",
  "colorPalette": ["#1E293B", "#F59E0B", "#EF4444", "#FFFFFF"],
  "layout": "Angled diagonal split: dark slate background (#1E293B), bright amber (#F59E0B) diagonal block from bottom-left to top-right at 15-degree angle. Headline on amber block, centered, white text (#FFFFFF) bold sans-serif 54pt. Subtext below headline 32pt white. Visual hierarchy: Diagonal shape → Headline → Subtext → Brand.",
  "brandPlacement": "'Nofil Shoaib' top-right corner on dark background, 18pt bold sans-serif, white (#FFFFFF), 40px margins"
}
```

### Example 4: Announcement (Corporate style)
**Input:**
```json
{
  "postText": "After 200 interviews, I noticed a pattern...",
  "coreMessage": "Hiring success comes from asking better questions",
  "designStyle": "corporate",
  "brand": "Nofil Shoaib"
}
```

**Output:**
```json
{
  "headline": "200 Interviews, One Pattern",
  "subtext": "Better questions, better hires",
  "colorPalette": ["#F9FAFB", "#1F2937", "#3B82F6", "#111827"],
  "layout": "Professional stack layout: light gray background (#F9FAFB), solid navy blue (#3B82F6) horizontal bar across top 80px height. Headline below bar, upper-left quadrant, charcoal (#1F2937) bold sans-serif 50pt. Subtext below headline 30pt, same color. Visual hierarchy: Top bar → Headline → Subtext → Brand.",
  "brandPlacement": "'Nofil Shoaib' bottom-left, 16pt professional sans-serif, dark gray (#1F2937), 40px from edges"
}
```

---

## Integration with Master Skill

### Timing
- Called in Phase 3 (after LinkedIn text generation)
- Receives LinkedIn text as input
- Must complete before Canva MCP call in Phase 4

### Error Handling
- If generation times out (>15s), master uses fallback brief
- If validation fails, master retries once with corrections
- If second attempt fails, master proceeds with fallback

### Output Usage
- Brief is passed directly to Canva MCP integration
- Layout description becomes Canva design instructions
- Color palette maps to Canva color settings
- Brand placement enforces "Nofil Shoaib" in every design

---

## Performance Expectations

- **Execution time:** < 15 seconds
- **Retry tolerance:** 1 retry allowed by master skill
- **Validation pass rate:** > 95%
- **Canva MCP compatibility:** 100% (output must be actionable)

---

## Maintenance & Updates

### When to update this skill:
- New design trends emerge on LinkedIn
- Canva MCP server capabilities change
- Brand identity evolution for Nofil Shoaib
- User feedback on design performance
- New layout patterns prove successful

### Version tracking:
- Document changes to layout templates
- Update color palettes as trends shift
- Refine headline extraction strategies
- Log successful design patterns

---

**Version:** 1.0  
**Last Updated:** 2026-06-19  
**Parent Skill:** masterPostGen.md  
**Dependencies:** None
