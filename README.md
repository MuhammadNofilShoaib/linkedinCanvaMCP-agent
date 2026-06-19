# LinkedIn Post Generator with Canva Design Automation

**Production-ready CLI system for generating branded LinkedIn posts with automated Canva design images.**

**Brand:** Nofil Shoaib

---

## Overview

This system orchestrates the complete LinkedIn post creation workflow:
1. Parses user topic input
2. Generates SEO-optimized LinkedIn text content
3. Creates a structured Canva design brief
4. Calls Canva MCP server to generate branded post image
5. Returns formatted post text + Canva design link

**Total execution time:** < 60 seconds (typical: 20-30s)

---

## System Architecture

```
User Input (Topic)
       ↓
masterPostGen.md (Orchestrator)
       ↓
   ┌───┴───┐
   ↓       ↓
linkedinPostGen.md   canvaPostGen.md
   (Text)              (Design Brief)
   ↓                   ↓
   └───────┬───────────┘
           ↓
   Canva MCP Server
           ↓
   Final Output (Text + Image Link)
```

---

## Files

### Core Skills
- **`masterPostGen.md`** - Master orchestration skill (entry point)
- **`linkedinPostGen.md`** - LinkedIn text generation sub-skill
- **`canvaPostGen.md`** - Canva design brief generation sub-skill

### Supporting Files
- **`README.md`** - This file (usage guide)
- **`postgen.sh`** - CLI wrapper script (optional, for convenience)

---

## Prerequisites

### 1. Claude Code CLI
Ensure Claude Code CLI is installed and authenticated.

### 2. Canva MCP Server
The Canva MCP server must be installed and configured.

**Check if Canva MCP is available:**
```bash
# This will list available MCP servers
# Look for "canva" in the output
```

**Authenticate with Canva (first-time setup):**
```bash
# Start authentication flow
# Claude will provide the auth URL
# Follow browser prompts and paste callback URL back
```

---

## Quick Start

### Basic Usage

```bash
# Invoke the master skill from Claude Code CLI
/masterPostGen "Your topic here"
```

**Example:**
```bash
/masterPostGen "Why code reviews are crucial for junior developers"
```

### With Options

```bash
# Specify tone
/masterPostGen "Your topic" --tone=inspirational

# Specify length
/masterPostGen "Your topic" --length=long

# Specify design style
/masterPostGen "Your topic" --designStyle=bold

# Combine options
/masterPostGen "Your topic" --tone=casual --length=medium --designStyle=minimal
```

### Skip Canva Design

```bash
# Generate text only (no Canva image)
/masterPostGen "Your topic" --no-design
```

---

## Input Parameters

### Required
- **`topic`** (string): The subject or theme for your LinkedIn post
  - Minimum: 10 characters
  - Maximum: 500 characters
  - Should be specific enough to generate meaningful content

### Optional
- **`tone`** (string): Writing tone
  - Options: `professional` (default), `casual`, `inspirational`, `educational`
- **`length`** (string): Post length
  - Options: `short` (150-500 chars), `medium` (500-1000 chars, default), `long` (1000-2000 chars)
- **`designStyle`** (string): Canva design aesthetic
  - Options: `modern` (default), `minimal`, `bold`, `corporate`
- **`--no-design`** (flag): Skip Canva image generation

---

## Output Format

### Successful Execution

```
✅ LinkedIn Post Generated
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[LINKEDIN POST TEXT]
Hook line here...

Main content paragraphs with proper spacing...

Call-to-action question?

— Nofil Shoaib

#Hashtag1 #Hashtag2 #Hashtag3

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

## Example Use Cases

### 1. Tech Tip Post
```bash
/masterPostGen "How to improve code review processes in remote teams" --tone=professional --length=medium
```

**Expected output:**
- LinkedIn text with practical code review tips
- Modern design with tech-focused color palette
- Professional tone suitable for developer audience

### 2. Personal Story
```bash
/masterPostGen "My journey from bootcamp graduate to senior developer" --tone=inspirational --length=long --designStyle=minimal
```

**Expected output:**
- Narrative-driven LinkedIn text with vulnerability
- Minimal design with typography focus
- Inspirational tone that connects emotionally

### 3. Announcement
```bash
/masterPostGen "Launching my new developer productivity tool" --tone=professional --designStyle=bold
```

**Expected output:**
- Announcement-focused text with clear value prop
- Bold, high-energy design
- Professional yet exciting tone

### 4. Quick Insight
```bash
/masterPostGen "The one habit that made me a better developer" --tone=casual --length=short
```

**Expected output:**
- Concise, punchy LinkedIn text
- Quick-read format with clear takeaway
- Conversational, approachable tone

---

## Workflow Details

### Phase 1: Intent Parsing (2-5 seconds)
- Validates input length and clarity
- Extracts core theme and message
- Determines content category (tip, insight, story, question, etc.)

**User prompt if vague:**
```
Your topic seems broad. What specific message or value do you want to share?
(e.g., a tip, insight, announcement, or story)
```

### Phase 2: LinkedIn Text Generation (10-20 seconds)
- Generates SEO-optimized post text
- Applies brand voice for Nofil Shoaib
- Includes hook, body, engagement line, hashtags
- Validates quality before proceeding

### Phase 3: Canva Design Brief (5-10 seconds)
- Extracts visual theme from LinkedIn text
- Creates structured design brief:
  - Headline (5-8 words)
  - Color palette (4 hex codes)
  - Layout description
  - Brand placement ("Nofil Shoaib")

### Phase 4: Canva MCP Integration (10-30 seconds)
- Authenticates with Canva if needed
- Sends design request with brief parameters
- Polls for completion
- Returns design URL

### Phase 5: Final Assembly (1-2 seconds)
- Formats output for CLI display
- Provides clickable Canva link
- Includes execution summary

---

## Error Handling

### Input Errors

**Empty or too short:**
```
⚠️ Please provide a topic or theme for your LinkedIn post (at least 10 characters).
```

**Too vague:**
```
⚠️ Your topic seems broad. Can you be more specific?
Example: "How to improve code review processes in remote teams"
```

### Canva MCP Errors

**Authentication required:**
```
⚠️ Canva authentication required
Run this command to authenticate:
  [AUTH COMMAND PROVIDED]

For now, here's your LinkedIn post text without the design:
[TEXT PROVIDED]
```

**Design creation failed:**
```
⚠️ Canva design creation failed: [ERROR MESSAGE]

Your LinkedIn post text is ready below. You can create the design manually using:
- Headline: [BRIEF HEADLINE]
- Colors: [COLOR PALETTE]
- Brand: Nofil Shoaib

[TEXT PROVIDED]
```

**Timeout:**
```
⚠️ Canva request timed out after 30 seconds.

Your LinkedIn post text is complete. Try running the design generation again,
or create manually in Canva using the brief above.
```

### Graceful Degradation
- System always returns LinkedIn text, even if Canva fails
- Partial success is still useful output
- Clear error messages guide next steps

---

## Quality Standards

### LinkedIn Text Quality
- ✅ Character count: 150-2000
- ✅ Strong hook in first 2 lines
- ✅ Natural, conversational tone (not robotic)
- ✅ Brand name "Nofil Shoaib" integrated naturally
- ✅ 3-5 relevant hashtags
- ✅ Clear engagement call-to-action
- ✅ No AI clichés ("delve", "unlock", etc.)
- ✅ SEO-conscious wording

### Canva Design Quality
- ✅ Dimensions: 1200x627 (LinkedIn optimized)
- ✅ Brand "Nofil Shoaib" visible on every image
- ✅ Professional color palette
- ✅ Readable headline (5-8 words)
- ✅ Clean, modern aesthetic
- ✅ Theme aligns with post content
- ✅ No watermarks or external branding

---

## Troubleshooting

### "Canva MCP server not found"
**Solution:**
1. Check MCP server configuration
2. Ensure Canva MCP is installed
3. Restart Claude Code CLI

### "Authentication failed"
**Solution:**
1. Run authentication flow
2. Complete OAuth in browser
3. Paste callback URL when prompted
4. Retry generation

### "Design URL is broken"
**Solution:**
1. Check your Canva account's recent designs
2. URL may have a temporary access issue
3. Design should be in your Canva dashboard

### "Output quality is poor"
**Solution:**
1. Provide more specific topic input
2. Try different tone/length options
3. Review and manually refine output
4. File feedback for skill improvement

### "Execution is slow (>60s)"
**Possible causes:**
- Canva MCP server response time
- Network latency
- Complex topic requiring more processing

**Solution:**
- Wait for completion (progress indicators shown)
- If timeout, text will still be provided
- Retry Canva design separately if needed

---

## Customization

### Adjusting Brand Identity
To use for a different brand:

1. **Update `masterPostGen.md`:**
   - Change `brand` parameter from "Nofil Shoaib" to your brand name
   - Update brand identity description

2. **Update `linkedinPostGen.md`:**
   - Replace all references to "Nofil Shoaib"
   - Adjust tone guidelines if needed
   - Update signature format

3. **Update `canvaPostGen.md`:**
   - Replace brand name in all templates
   - Adjust color palettes for brand colors
   - Update brand placement guidelines

### Modifying Defaults
Edit `masterPostGen.md` Phase 1:
```markdown
Default values:
- tone: professional → Change to your preferred default
- length: medium → Change to short or long
- designStyle: modern → Change to minimal, bold, or corporate
```

### Adding New Tones or Styles
1. Add new option to tone/style enum in input contract
2. Define guidelines in respective sub-skill files
3. Update example outputs
4. Test thoroughly

---

## Performance Optimization

### Reduce Execution Time
- Use `--length=short` for faster generation (fewer words to craft)
- Skip Canva with `--no-design` if image not immediately needed
- Pre-authenticate Canva MCP to avoid auth flow delays

### Improve Output Quality
- Provide specific, detailed topics (not vague prompts)
- Include context: audience, goal, or key message
- Use appropriate tone for your target audience
- Review and iterate on first few generations to calibrate

### Batch Processing
For multiple posts:
```bash
# Generate multiple posts in sequence
/masterPostGen "Topic 1" --length=short
/masterPostGen "Topic 2" --length=short
/masterPostGen "Topic 3" --length=short
```

Note: Each runs independently; outputs don't reference each other.

---

## Best Practices

### Writing Effective Topics

**Good topics (specific, actionable):**
- ✅ "Why code reviews are crucial for junior developers"
- ✅ "How I reduced API response time by 70%"
- ✅ "The one habit that made me a better developer"
- ✅ "What I learned from my first production bug"

**Poor topics (too vague):**
- ❌ "technology"
- ❌ "career advice"
- ❌ "post about coding"
- ❌ "something inspiring"

### Choosing the Right Tone

- **Professional:** Technical content, industry insights, how-to guides
- **Casual:** Personal stories, lessons learned, relatable experiences
- **Inspirational:** Career journeys, overcoming challenges, motivation
- **Educational:** Tutorials, explanations, frameworks, methodologies

### Choosing the Right Length

- **Short (150-500):** Quick tips, observations, announcements
- **Medium (500-1000):** Standard posts with context and takeaway
- **Long (1000-2000):** In-depth stories, case studies, comprehensive guides

### Choosing the Right Design Style

- **Modern:** Tech topics, software development, professional content (default)
- **Minimal:** Conceptual topics, philosophy, simplicity-focused messages
- **Bold:** Announcements, provocative questions, high-energy content
- **Corporate:** Leadership, business strategy, formal announcements

---

## Maintenance

### Regular Updates
- Review generated posts for quality drift
- Update color palettes as design trends evolve
- Refine prompt engineering in sub-skills
- Monitor Canva MCP API changes

### Skill Versioning
Each skill file has a version number and last updated date:
- `masterPostGen.md` - v1.0
- `linkedinPostGen.md` - v1.0
- `canvaPostGen.md` - v1.0

Update version numbers when making significant changes.

### Logging & Feedback
Track these metrics:
- LinkedIn text quality (manual review sample)
- Canva design success rate
- Average execution time
- User satisfaction

---

## Advanced Usage

### Custom Context Passing
For programmatic use, you can pass structured context:

```javascript
{
  topic: "Your topic here",
  tone: "professional",
  length: "medium",
  designStyle: "modern",
  additionalContext: "Target audience: senior developers in fintech"
}
```

### Integration with Other Systems
- **Content calendar:** Generate posts on schedule
- **Analytics:** Track which posts perform best
- **A/B testing:** Generate variations with different tones/styles
- **Batch processing:** Generate multiple posts from a list of topics

---

## Support & Troubleshooting

### Common Questions

**Q: Can I edit the generated text?**
A: Yes! The output is meant to be a strong starting point. Feel free to refine and personalize.

**Q: Can I use a different Canva template?**
A: The system generates designs from scratch. After generation, you can edit in Canva.

**Q: How do I change the brand name?**
A: See Customization section above for step-by-step instructions.

**Q: Can I skip the Canva step?**
A: Yes, use the `--no-design` flag to generate text only.

**Q: Why is my post flagged as AI-generated?**
A: The system avoids common AI patterns, but manual refinement helps. Add personal anecdotes or specific details.

### Getting Help

**For skill issues:**
1. Check this README troubleshooting section
2. Review error messages carefully
3. Try with a simpler, more specific topic
4. Check Canva MCP authentication status

**For Canva MCP issues:**
1. Verify MCP server is running
2. Check authentication status
3. Test Canva MCP with simple request
4. Review Canva MCP server logs

---

## Roadmap & Future Enhancements

### Planned Features
- [ ] Multi-image carousel support
- [ ] A/B test generation (multiple variants)
- [ ] Analytics integration (track post performance)
- [ ] Voice customization (beyond 4 preset tones)
- [ ] Multi-language support
- [ ] Scheduled posting integration

### Potential Improvements
- [ ] Faster Canva design generation
- [ ] More design style options
- [ ] Custom color palette support
- [ ] Template library for common post types
- [ ] Integration with LinkedIn API for direct posting

---

## License & Credits

**Created:** 2026-06-19  
**Version:** 1.0  
**Brand:** Nofil Shoaib  
**Built for:** Claude Code CLI

**Dependencies:**
- Claude Code CLI
- Canva MCP Server

---

## Quick Reference Card

```bash
# Basic usage
/masterPostGen "Your topic"

# With options
/masterPostGen "Your topic" --tone=casual --length=short --designStyle=minimal

# Text only (no image)
/masterPostGen "Your topic" --no-design

# First-time Canva setup
# (Claude will guide you through authentication)
```

**Tones:** professional (default) | casual | inspirational | educational  
**Lengths:** short | medium (default) | long  
**Styles:** modern (default) | minimal | bold | corporate  

**Execution time:** < 60 seconds  
**Output:** LinkedIn text + Canva design link  
**Brand:** Nofil Shoaib (appears in all outputs)

---

**Ready to create your first post? Start with:**
```bash
/masterPostGen "Why code reviews are crucial for junior developers"
```
