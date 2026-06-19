# Master LinkedIn Post Generation with Canva Design

## Purpose

Orchestrate the complete LinkedIn post creation workflow: generate SEO-optimized text content and create a branded Canva design image through the Canva MCP server. This is the entry point for the CLI automation.

**Brand Identity:** Nofil Shoaib (must appear consistently in all outputs)

---

## Inputs

**Required:**
- `topic`: User-provided topic or prompt for the LinkedIn post (string, 10-500 chars)

**Optional:**
- `tone`: Override default professional tone (`professional` | `casual` | `inspirational` | `educational`)
- `length`: Target post length (`short` | `medium` | `long`, default: `medium`)
- `designStyle`: Canva design theme override (`modern` | `minimal` | `bold` | `corporate`, default: `modern`)

**Input Validation:**
- If `topic` is empty or < 10 chars, prompt user: "Please provide a topic or theme for your LinkedIn post (at least 10 characters)."
- If `topic` is vague (e.g., "post", "something", "help"), ask clarifying question: "What specific message or value do you want to share? (e.g., a tip, insight, announcement, or story)"

---

## Outputs

**Final deliverables (in order):**

1. **LinkedIn Post Text** (string, formatted for direct paste)
   - Hook line
   - Main content (3-5 paragraphs)
   - Call-to-action engagement line
   - Hashtags (3-5 relevant tags)
   - Brand attribution (subtle, natural)

2. **Canva Design Reference** (object)
   - `designUrl`: Public Canva link to the generated design
   - `assetId`: Canva asset ID (if available)
   - `dimensions`: Image dimensions used (default: 1200x627 for LinkedIn)
   - `brandingApplied`: Confirmation that "Nofil Shoaib" branding is included

3. **Execution Summary** (object, optional, for debugging)
   - `linkedinGenerationTime`: Timestamp
   - `canvaGenerationTime`: Timestamp
   - `errorsEncountered`: Array of any non-fatal issues
   - `fallbacksUsed`: Boolean flags for any fallback behavior triggered

---

## Canva Output Verification

Before returning final output:

- Verify Canva MCP response exists
- Verify design URL is not empty
- If 4 designs returned, confirm uniqueness
- If Canva fails silently → mark as FAILED (do not pretend success)

## Workflow

### Phase 1: Intent Parsing & Validation
1. Parse user `topic` input
2. Validate input length and clarity
3. If vague, ask ONE clarifying question (do not proceed without clarity)
4. Extract core theme, message, and target audience
5. Determine content category: `tip` | `insight` | `announcement` | `story` | `question` | `case-study`

### Phase 2: LinkedIn Text Generation
1. Invoke sub-skill: `linkedinPostGen.md`
2. Pass context:
   - `topic`: Validated user input
   - `tone`: User preference or default
   - `length`: User preference or default
   - `category`: Inferred from Phase 1
   - `brand`: "Nofil Shoaib"
3. Receive LinkedIn post text output
4. Validate output against quality checklist (see below)
5. If validation fails, regenerate with explicit corrections (max 1 retry)

### Phase 3: Canva Design Brief Generation
1. Invoke sub-skill: `canvaPostGen.md`
2. Pass context:
   - `postText`: LinkedIn text from Phase 2 (for theme alignment)
   - `coreMessage`: 1-sentence summary of the post's key point
   - `designStyle`: User preference or default
   - `brand`: "Nofil Shoaib"
3. Receive structured design brief:
   - `headline`: Short text for the image (5-8 words)
   - `subtext`: Supporting text or tagline (optional, 3-6 words)
   - `colorPalette`: Array of hex codes
   - `layout`: Description of visual hierarchy
   - `brandPlacement`: Where "Nofil Shoaib" appears

### Phase 4: Canva MCP Integration
1. Authenticate with Canva MCP server if not already authenticated
2. Construct Canva API request using design brief from Phase 3
3. Call Canva MCP tool to create design:
   - Use design brief parameters
   - Set dimensions: 1200x627 (LinkedIn optimal)
   - Enforce brand requirement: "Nofil Shoaib" must appear in design
4. Poll for completion if async (max wait: 30 seconds)
5. Extract Canva design URL and asset ID from response
6. Validate that design was successfully created (HTTP 200 or equivalent success signal)

### Phase 5: Final Assembly & Delivery
1. Format LinkedIn post text for CLI output (preserve line breaks, spacing)
2. Format Canva design reference with clickable URL
3. Generate execution summary
4. Return structured output to user in this format:

```
✅ LinkedIn Post Generated
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[LINKEDIN POST TEXT HERE]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

✅ Canva Design Created

🎨 Design URL: [CLICKABLE CANVA LINK]
📐 Dimensions: 1200x627 (LinkedIn optimized)
✨ Branding: Nofil Shoaib included

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📋 Ready to publish!
Copy the post text above and download your design from the Canva link.
```

---

## Decision Rules

### When to Regenerate LinkedIn Text
- Output is < 150 chars or > 2000 chars
- No clear hook in first 2 lines
- Missing hashtags
- Brand name "Nofil Shoaib" not naturally integrated
- Tone mismatch with user request
- Robotic or AI-sounding language detected (excessive use of "delve", "unlock", "embark", "in conclusion")

**Action:** Retry once with explicit correction instructions. If second attempt fails, proceed but flag in execution summary.

### When to Regenerate Canva Brief
- Headline is > 10 words or < 3 words
- Color palette incomplete or invalid hex codes
- Layout description is generic or non-actionable
- Brand placement not specified

**Action:** Retry once with schema validation. If second attempt fails, use fallback brief (see below).

### When to Skip Canva Generation
- Canva MCP server is unreachable (timeout > 10s)
- Authentication fails after retry
- User explicitly opts out with `--no-design` flag

**Action:** Return LinkedIn text only + inform user that Canva design was skipped.

---

## Error Handling

### Canva MCP Errors

**Authentication Failure:**
```
⚠️ Canva authentication required
Run this command to authenticate:
  [PROVIDE AUTH COMMAND FROM MCP SERVER]

For now, here's your LinkedIn post text without the design:
[RETURN TEXT ONLY]
```

**Design Creation Failure (HTTP error, timeout, invalid response):**
```
⚠️ Canva design creation failed: [ERROR MESSAGE]

Your LinkedIn post text is ready below. You can create the design manually using:
- Headline: [BRIEF HEADLINE]
- Colors: [COLOR PALETTE]
- Brand: Nofil Shoaib

[RETURN TEXT ONLY]
```

**Asset Not Found (URL invalid after creation):**
```
⚠️ Design was created but the link is unavailable right now.
Check your Canva account's recent designs:
  https://www.canva.com/folder/your-designs

[RETURN TEXT + EXECUTION SUMMARY]
```

### Sub-Skill Errors

**LinkedIn text generation timeout (> 30s):**
- Retry once with simplified prompt
- If second timeout, use template-based generation with topic variables
- Always return something; never fail completely

**Canva brief generation timeout (> 15s):**
- Use fallback brief (see below)
- Log warning in execution summary

### Validation Errors

**Invalid input after clarification attempt:**
- Return helpful example: "Example: 'How to improve code review processes in remote teams'"
- Do not proceed to generation

**Output quality validation fails twice:**
- Proceed with best available output
- Flag all validation failures in execution summary
- Inform user that output may need manual refinement

---

## Fallback Behavior

### Fallback LinkedIn Post Template
When generation fails twice or times out:

```
[Attention-grabbing statement about {topic}]

Here's what I've learned:

• [Key point 1 about {topic}]
• [Key point 2 about {topic}]
• [Key point 3 about {topic}]

{Call-to-action question related to {topic}}

Drop a comment below with your experience.

— Nofil Shoaib

#[RelevantHashtag1] #[RelevantHashtag2] #[RelevantHashtag3]
```

Replace `{topic}` and bracketed sections with extracted context.

### Fallback Canva Design Brief
When brief generation fails or times out:

```json
{
  "headline": "[First 6 words of topic]",
  "subtext": "Insights by Nofil Shoaib",
  "colorPalette": ["#1A1A1A", "#FFFFFF", "#0077B5", "#00A0DC"],
  "layout": "Bold headline centered, subtext bottom-right, gradient background",
  "brandPlacement": "Bottom-right corner, sans-serif font, 14pt"
}
```

### Graceful Degradation Path
If all Canva attempts fail:
1. Return LinkedIn text only
2. Provide manual design guidance:
   - Suggested headline
   - Color palette
   - Layout description
   - Link to Canva template library
3. Flag that automation failed but content is usable

---

## Integration Notes for Canva MCP

### Authentication Flow
1. Check if Canva MCP server is authenticated on first run
2. If not, trigger OAuth flow via `mcp__canva__authenticate`
3. User completes auth in browser
4. Submit callback URL via `mcp__canva__complete_authentication`
5. Confirm authentication success before proceeding to design creation

### Design Creation API Call
**Assuming Canva MCP provides a tool like `create_design` or `generate_image`:**

```javascript
// Example expected tool call structure
{
  toolName: "canva_create_design",
  parameters: {
    type: "social-media-post",
    platform: "linkedin",
    dimensions: { width: 1200, height: 627 },
    elements: {
      headline: { text: "[FROM BRIEF]", font: "bold-sans", size: 48 },
      subtext: { text: "[FROM BRIEF]", font: "regular-sans", size: 24 },
      background: { colors: ["[HEX1]", "[HEX2]"], gradient: true },
      branding: { text: "Nofil Shoaib", position: "bottom-right", font: "clean-sans", size: 18 }
    }
  }
}
```

**Actual tool name and parameters must be discovered from Canva MCP server documentation.**

**Critical:** 
- Always set dimensions explicitly (1200x627)
- Always include brand text "Nofil Shoaib"
- Never generate design without validating brief first
- Extract URL from response; do not fabricate links

### Response Handling
- Expected response: `{ success: true, designUrl: "https://...", assetId: "..." }`
- If `success: false`, extract error message and trigger error handling
- If URL is missing but success is true, check Canva account and inform user
- Cache successful design URLs for potential retry scenarios

---

## Quality Checklist

### LinkedIn Text Quality Gates
Before returning, validate:
- [ ] Length: 150-2000 characters
- [ ] Hook: First 1-2 lines are engaging (question, bold statement, or curiosity gap)
- [ ] Readability: Short paragraphs (2-4 lines each), proper spacing
- [ ] Value: Clear takeaway or insight for the reader
- [ ] Engagement: Includes call-to-action or question
- [ ] Hashtags: 3-5 relevant tags at the end
- [ ] Brand: "Nofil Shoaib" appears naturally (signature, context, or attribution)
- [ ] Tone: Professional but conversational, not robotic
- [ ] No AI clichés: Avoid "delve", "unlock", "dive deep", "game-changer", "revolutionary" unless contextually appropriate
- [ ] SEO: Includes 2-3 relevant keywords naturally

### Canva Design Quality Gates
Before returning, validate:
- [ ] URL is valid HTTPS link
- [ ] Brand name "Nofil Shoaib" confirmed in design
- [ ] Dimensions are LinkedIn-optimized (1200x627)
- [ ] Design brief was used (not generic template)
- [ ] Colors align with professional/modern aesthetic
- [ ] Headline is readable and concise
- [ ] No watermarks or external branding

### Overall Quality Gates
- [ ] LinkedIn text and design theme are aligned
- [ ] Output is formatted for CLI readability
- [ ] All required fields are present
- [ ] No placeholder text like "[INSERT]" or "TODO"
- [ ] Execution completed in < 60 seconds (ideal: < 30s)

---

## Example Execution Flow

### Input
```
topic: "Why code reviews are crucial for junior developers"
tone: professional
length: medium
```

### Execution Trace
```
[Phase 1] Intent parsed: Educational post about code review benefits for juniors
[Phase 1] Category: tip/insight
[Phase 2] Invoking linkedinPostGen.md...
[Phase 2] LinkedIn text generated (487 chars)
[Phase 2] Validation passed ✓
[Phase 3] Invoking canvaPostGen.md...
[Phase 3] Design brief generated
[Phase 3] Headline: "Code Reviews: Level Up Your Skills"
[Phase 3] Colors: #0077B5, #00A0DC, #F3F6F8, #1A1A1A
[Phase 4] Authenticating with Canva MCP... ✓
[Phase 4] Creating design (1200x627)...
[Phase 4] Design created: https://canva.com/design/DAF...
[Phase 5] Assembling final output...
[Phase 5] Execution time: 18.3s
```

### Output
```
✅ LinkedIn Post Generated
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Code reviews aren't just about catching bugs.

For junior developers, they're your fastest path to mastery. Here's why:

Every review is a mini-lesson. You see how senior devs think through edge cases, structure code, and prioritize readability. It's like having a mentor annotate your work in real-time.

You learn the "why" behind best practices. Reading about SOLID principles is one thing—seeing them applied to your actual code is when it clicks.

You build confidence through iteration. That function you rewrote three times? Now you understand why the third version is better. That's growth.

What's one insight you gained from a code review that changed how you code?

— Nofil Shoaib

#SoftwareDevelopment #CodeReview #JuniorDevelopers #CodingTips

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

✅ Canva Design Created

🎨 Design URL: https://canva.com/design/DAF...
📐 Dimensions: 1200x627 (LinkedIn optimized)
✨ Branding: Nofil Shoaib included

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📋 Ready to publish!
Copy the post text above and download your design from the Canva link.
```

---

## Sub-Skill References

### Required Sub-Skills
- **linkedinPostGen.md**: Generates SEO-optimized LinkedIn post text with brand alignment
- **canvaPostGen.md**: Creates structured design briefs for Canva MCP integration

### Context Passing Contract
**From Master → LinkedIn Sub-Skill:**
```json
{
  "topic": "string (validated user input)",
  "tone": "professional | casual | inspirational | educational",
  "length": "short | medium | long",
  "category": "tip | insight | announcement | story | question | case-study",
  "brand": "Nofil Shoaib"
}
```

**From Master → Canva Sub-Skill:**
```json
{
  "postText": "string (full LinkedIn text from previous phase)",
  "coreMessage": "string (1-sentence summary)",
  "designStyle": "modern | minimal | bold | corporate",
  "brand": "Nofil Shoaib"
}
```

### Expected Returns
**From LinkedIn Sub-Skill:**
```json
{
  "postText": "string (formatted LinkedIn post)",
  "characterCount": "number",
  "hashtags": ["string[]"],
  "brandIncluded": "boolean"
}
```

**From Canva Sub-Skill:**
```json
{
  "headline": "string (5-8 words)",
  "subtext": "string (optional, 3-6 words)",
  "colorPalette": ["#HEX1", "#HEX2", "#HEX3", "#HEX4"],
  "layout": "string (visual hierarchy description)",
  "brandPlacement": "string (where 'Nofil Shoaib' appears)"
}
```

---

## Usage in CLI

### Direct Invocation
```bash
/masterPostGen "Your topic here"
```

### With Options
```bash
/masterPostGen "Your topic here" --tone=inspirational --length=long
```

### Skip Canva Design
```bash
/masterPostGen "Your topic here" --no-design
```

---

## Performance Targets

- **Total execution time:** < 60s (ideal: < 30s)
- **LinkedIn text generation:** < 20s
- **Canva brief generation:** < 10s
- **Canva design creation:** < 30s
- **Maximum retries per phase:** 1
- **Timeout thresholds:**
  - Input clarification: 5 minutes (waiting for user)
  - LinkedIn generation: 30s
  - Canva brief generation: 15s
  - Canva MCP call: 30s

---

## Maintenance Notes

### When Sub-Skills Change
- Update context passing contracts in this file
- Re-validate example execution flow
- Update quality checklists if output format changes

### When Canva MCP Changes
- Update tool names in Integration Notes section
- Revise parameter structure in example API call
- Test authentication flow
- Update error handling for new error codes

### Monitoring Success
Track these metrics per execution:
- LinkedIn text quality score (manual review sample)
- Canva design creation success rate
- Total execution time
- Fallback usage frequency
- User satisfaction (if feedback mechanism exists)

---

**Version:** 1.0  
**Last Updated:** 2026-06-19  
**Maintainer:** Prompt Engineering Team  
**Dependencies:** linkedinPostGen.md, canvaPostGen.md, Canva MCP Server

## Emotional Tone → Design Mapping

If LinkedIn post is:

- Educational → clean minimal blue/white
- Motivational → gradient bold energetic
- Critical / mistake-based → neutral dark professional
- Insight/authority → premium dark + gold accents
- Storytelling → soft warm tones with visual hierarchy

Design must reflect emotional intent, not just topic keywords.