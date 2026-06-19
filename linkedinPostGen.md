# LinkedIn Post Text Generation

## Purpose

Generate SEO-optimized, engaging LinkedIn post text with consistent brand voice for Nofil Shoaib. This is a sub-skill invoked by `masterPostGen.md` orchestration.

**Brand Identity:** Nofil Shoaib (must be naturally integrated in every post)

---

## Input Contract

Receives structured context from master skill:

```json
{
  "topic": "string (validated user input, 10-500 chars)",
  "tone": "professional | casual | inspirational | educational",
  "length": "short | medium | long",
  "category": "tip | insight | announcement | story | question | case-study",
  "brand": "Nofil Shoaib"
}
```

**Input assumptions:**
- Topic is already validated (not empty, not vague)
- Category is pre-determined by master skill
- Brand name is always provided

---

## Output Contract

Returns structured object:

```json
{
  "postText": "string (formatted LinkedIn post, ready to paste)",
  "characterCount": "number",
  "hashtags": ["array of 3-5 hashtag strings"],
  "brandIncluded": "boolean (true if brand naturally integrated)"
}
```

**Output guarantees:**
- Character count: 150-2000 (short: 150-500, medium: 500-1000, long: 1000-2000)
- Line breaks preserved for readability
- No placeholder text
- No AI detection red flags
- Brand name appears at least once

---

## Content Structure

### Hook (First 1-2 Lines)
**Purpose:** Stop the scroll. Grab attention in first 3 seconds.

**Techniques by category:**
- **tip/insight:** Bold statement or counterintuitive claim
  - "Most developers optimize the wrong things."
  - "Your code reviews are missing the point."
- **announcement:** Direct news with intrigue
  - "I built something I wish existed 5 years ago."
  - "After 200 interviews, I noticed a pattern."
- **story:** Start with the conflict or turning point
  - "I deleted 3000 lines of code yesterday. Best decision I made."
  - "My first production bug took down the site for 4 hours."
- **question:** Provocative question that resonates
  - "When did 'senior developer' stop meaning what it used to?"
  - "Why do we treat documentation like an afterthought?"
- **case-study:** The result or surprise finding
  - "Switching to async reduced our response time by 73%."
  - "One function rewrite saved us $40K annually in server costs."

**Avoid:**
- Generic questions: "Ever wondered about X?"
- Cliché openings: "In today's fast-paced world..."
- Announcement without context: "I'm excited to share..."

### Body (3-5 Paragraphs)

**Structure:**
1. **Context/Setup** (1-2 paragraphs): Why this matters, the problem, or background
2. **Core Content** (2-3 paragraphs): The insight, tip, or story details
   - Use bullet points for lists (• symbol, not -)
   - Keep paragraphs 2-4 lines max
   - One idea per paragraph
3. **Takeaway** (optional, 1 paragraph): What this means for the reader

**Formatting rules:**
- Double line break between paragraphs
- Bullet points for 3+ related items
- Bold or italic sparingly (LinkedIn doesn't support markdown)
- Short sentences: 15-20 words average
- Conversational connectors: "Here's the thing.", "And yet.", "But here's what changed."

**Content principles:**
- **Specificity over generality:** "Reduced API calls from 47 to 3" not "optimized performance"
- **Show, don't preach:** Share experience, not advice-dump
- **Vulnerability when appropriate:** Admit mistakes, learning moments
- **Avoid jargon overload:** Explain technical terms or use analogies
- **No empty buzzwords:** Skip "synergy", "paradigm shift", "game-changer" unless earned

### Engagement Line

**Purpose:** Convert passive readers to active engagers.

**Formula:** Question or invitation that's easy to answer.

**Good examples:**
- "What's your go-to approach for X?"
- "Have you run into this? Drop your experience below."
- "Which of these resonates most with your work?"
- "What would you add to this list?"

**Avoid:**
- Generic: "What do you think?" (too broad)
- Multi-part questions (pick one clear question)
- "Agree or disagree?" (lazy engagement)

**Placement:** After main content, before signature.

### Brand Signature

**Options (choose one per post):**

**Minimal signature:**
```
— Nofil Shoaib
```

**Context-based attribution:**
```
This is what I've learned building [context].

— Nofil Shoaib
```

**Expertise positioning:**
```
[Credential/role context]

— Nofil Shoaib | [Specific expertise]
```

**Rules:**
- Use em dash (—) not hyphen (-)
- Name only, or name + short credential
- Keep it under 15 words total
- Natural, not forced

**Alternative integration:** Weave brand name into content naturally:
- "When I started at [company], Nofil Shoaib was..."
- "This principle has guided my work as Nofil Shoaib across..."

Use this sparingly, only when it fits naturally.

### Hashtags

**Count:** 3-5 tags

**Selection strategy:**
1. **Primary keyword:** Directly related to topic (e.g., #SoftwareDevelopment, #ProductManagement)
2. **Secondary keyword:** Related concept (e.g., #CodeReview, #Leadership)
3. **Audience tag:** Who should see this (e.g., #JuniorDevelopers, #TechLeads)
4. **Engagement tag:** Broader category (e.g., #CareerAdvice, #TechCommunity)
5. **Optional niche:** Specific framework/tool if relevant (e.g., #ReactJS, #AWS)

**Format:**
- CamelCase for multi-word tags: #CodeReview not #codereview
- No spaces or special characters
- 2-3 words max per tag
- On separate line after signature
- Separated by spaces

**Avoid:**
- Overly generic: #success, #motivation
- Too many tags (spam signal)
- Irrelevant trending tags

---

## Tone Guidelines

### Professional (Default)
- **Voice:** Confident, knowledgeable, approachable
- **Sentence structure:** Clear, direct, moderate complexity
- **Vocabulary:** Technical when needed, accessible overall
- **Personality:** Measured, thoughtful, credible
- **Example opening:** "Code reviews aren't just about catching bugs."

### Casual
- **Voice:** Friendly, conversational, relatable
- **Sentence structure:** Shorter, more varied rhythm
- **Vocabulary:** Plain language, minimal jargon
- **Personality:** Warm, human, authentic
- **Example opening:** "Here's something I wish someone told me earlier."

### Inspirational
- **Voice:** Motivating, empowering, forward-looking
- **Sentence structure:** Rhythmic, some parallel structure
- **Vocabulary:** Action-oriented, aspirational but grounded
- **Personality:** Encouraging, optimistic, energizing
- **Example opening:** "Every line of code you write is a step toward mastery."

### Educational
- **Voice:** Clear, instructive, systematic
- **Sentence structure:** Logical progression, numbered or bulleted
- **Vocabulary:** Precise, defined terms, examples
- **Personality:** Patient, thorough, helpful
- **Example opening:** "Let's break down how async/await actually works."

---

## SEO Optimization

### Keyword Integration
- **Primary keyword:** Use 2-3 times naturally throughout
- **LSI keywords:** Related terms that support main topic
- **First 2 lines:** Include most important keyword (hook + visibility)
- **Natural placement:** Never force-fit; readability first

### LinkedIn Algorithm Signals
- **Early engagement:** Hook designed for quick reactions
- **Dwell time:** Content worth reading to the end
- **Comment triggers:** Question that invites discussion
- **Profile keywords:** Align with user's expertise/headline
- **Hashtag relevance:** Match actual topic (algorithm checks)

### Readability Optimization
- **Flesch Reading Ease:** Target 60-70 (conversational)
- **Sentence length variation:** Mix short (5-10 words) and medium (15-20 words)
- **Paragraph breaks:** White space for skimmability
- **Active voice preferred:** "I built" not "was built by me"

---

## Anti-Patterns to Avoid

### AI Detection Red Flags
- **Overused AI words:** delve, unlock, navigate, landscape, realm, embark, dive deep, unpack
- **Generic transitions:** "In conclusion", "In today's world", "It's important to note"
- **Excessive hedging:** "somewhat", "quite", "rather", "fairly"
- **Unnatural formality:** "one might consider" instead of "you could"
- **List exhaustion:** Ending every point with "and much more"

### LinkedIn Spam Signals
- **Engagement baiting:** "Like if you agree!", "Tag someone who needs this!"
- **Fake urgency:** "Limited time!", "Don't miss out!"
- **Excessive emojis:** More than 2-3 total in a post
- **All caps sections:** Screaming for attention
- **Link farming:** Multiple external links (LinkedIn penalizes)

### Credibility Killers
- **Unverifiable claims:** "Everyone is doing X" without source
- **Absolute statements:** "The ONLY way to...", "NEVER do..."
- **Humble bragging:** Disguised self-promotion
- **Topic hijacking:** Trending topic irrelevant to content
- **Virtue signaling:** Performative concern without substance

---

## Length Guidelines

### Short (150-500 chars)
**Use case:** Quick tip, observation, announcement
**Structure:**
- Hook (1 line)
- Core point (2-3 lines)
- Engagement line (1 line)
- Signature
- Hashtags

**Example:**
```
Most bugs hide in the assumptions we don't test.

Next time you write a test, ask: "What am I assuming is true?" Then test that assumption.

What's an assumption that caught you off guard?

— Nofil Shoaib

#SoftwareTesting #CodeQuality
```

### Medium (500-1000 chars)
**Use case:** Insight with context, story, tip with explanation
**Structure:**
- Hook (1-2 lines)
- Context (2-3 lines)
- Core content (3-5 lines, possibly bulleted)
- Engagement line (1 line)
- Signature
- Hashtags

**Example:** See the example in masterPostGen.md execution flow.

### Long (1000-2000 chars)
**Use case:** Case study, in-depth story, comprehensive guide
**Structure:**
- Hook (1-2 lines)
- Setup/problem (3-4 lines)
- Solution/insight (5-8 lines, use bullets if listing)
- Results/takeaway (3-4 lines)
- Engagement line (1 line)
- Signature
- Hashtags

**Caution:** Long posts need stronger hooks and more white space to maintain readability.

---

## Quality Validation Checklist

Before returning output, self-check:

### Content Quality
- [ ] Hook makes me want to read more (honest self-assessment)
- [ ] One clear core message (not trying to cover 3 topics)
- [ ] Specific examples or details (not generic advice)
- [ ] Value for reader is obvious (what they gain from reading)
- [ ] Flows naturally from start to finish
- [ ] No AI cliché words (see anti-patterns)
- [ ] Brand name "Nofil Shoaib" appears naturally

### Structure Quality
- [ ] Proper line breaks (double space between paragraphs)
- [ ] Paragraphs are 2-4 lines each
- [ ] Engagement question is clear and specific
- [ ] Hashtags are relevant (3-5 tags)
- [ ] Character count within target range
- [ ] No orphaned punctuation or formatting issues

### Tone Quality
- [ ] Matches requested tone (professional/casual/inspirational/educational)
- [ ] Conversational, not robotic
- [ ] Confident but not arrogant
- [ ] Human voice (sounds like one person talking)

### SEO Quality
- [ ] Primary keyword appears 2-3 times
- [ ] First 2 lines contain key topic words
- [ ] Hashtags align with content (no spam tags)
- [ ] Readable by non-experts in the field

---

## Edge Case Handling

### Topic is too broad
**Input:** "technology"
**Action:** Focus on one specific angle
**Example focus:** "How technology choices impact team velocity"

### Topic is too niche
**Input:** "Kubernetes CRD operator reconciliation loops"
**Action:** Start broad, narrow to niche
**Example hook:** "Custom resources in Kubernetes are powerful. Here's how reconciliation loops actually work."

### Topic is announcement without context
**Input:** "I got promoted"
**Action:** Extract the lesson or story
**Example reframe:** "What changed after moving from IC to lead [story about the transition]"

### Topic is controversial
**Input:** "Why [framework X] is terrible"
**Action:** Soften to constructive criticism or personal experience
**Example reframe:** "Where [framework X] didn't fit my use case and what I learned"

---

## Generation Strategy

### Step 1: Extract Core Message
From the input topic, identify:
- **What:** The main point or insight
- **Why:** Why it matters to the reader
- **Who:** Target audience (explicit or implicit)

### Step 2: Choose Hook Strategy
Based on category:
- **tip/insight:** Counterintuitive statement
- **story:** Start at conflict/turning point
- **question:** Provocative question
- **announcement:** Lead with the news
- **case-study:** Lead with result

### Step 3: Develop Body
- Open with context (why this matters)
- Deliver core content (the insight/story/tip)
- Use bullets if listing 3+ related points
- Keep paragraphs short
- Maintain conversational flow

### Step 4: Craft Engagement Line
- Ask specific question related to content
- Make it easy to answer (not too broad)
- Invitation to share experience or opinion

### Step 5: Add Signature & Hashtags
- Choose signature style (minimal or context-based)
- Select 3-5 relevant hashtags
- Primary keyword + audience + engagement tags

### Step 6: Self-Edit
- Read aloud (does it sound human?)
- Check character count
- Remove AI red-flag words
- Validate against quality checklist
- Ensure brand name is present

---

## Example Outputs by Category

### Tip (Medium length, Professional tone)
```
Most developers optimize the wrong things.

We spend hours shaving milliseconds off algorithms that run once a day. Meanwhile, the user waits 3 seconds for a page to load because we forgot to index a database column.

Performance optimization should follow a simple rule: measure first, optimize what hurts.

Here's what I've learned:
• Profile in production (or as close as you can get)
• Focus on the 95th percentile, not the average
• Fix the bottleneck, then measure again

What's a performance "fix" you made that didn't actually matter?

— Nofil Shoaib

#SoftwareDevelopment #PerformanceOptimization #CodingTips
```

### Story (Long length, Casual tone)
```
I deleted 3000 lines of code yesterday. Best decision I made.

Six months ago, I built a feature with every edge case I could imagine. Custom error handling, configurable options, fallback logic for scenarios that might happen someday.

It felt thorough. It felt responsible.

But here's what actually happened:
• 90% of those options were never used
• The complexity made onboarding new devs painful
• Every change touched 5 files instead of 1
• Bugs hid in code paths nobody remembered existed

So I rewrote it. One config file, one happy path, one error handler. If edge cases show up, we'll handle them then.

The new version is 300 lines. It does the exact same thing for 100% of our users.

Sometimes the best code is the code you don't write.

Have you ever deleted a feature and felt relieved?

— Nofil Shoaib

#SoftwareDevelopment #CodeSimplicity #LessIsMore #RefactoringCode
```

### Question (Short length, Inspirational tone)
```
When did "senior developer" stop meaning what it used to?

I see job posts asking for 5+ years of experience in tools that are 2 years old. That's not seniority—that's checklist matching.

Real seniority is knowing when not to code.

What's one non-coding skill that defines senior devs to you?

— Nofil Shoaib | Software Engineering

#SeniorDeveloper #SoftwareEngineering #TechCareers
```

---

## Performance Expectations

- **Execution time:** < 20 seconds
- **Retry tolerance:** 1 retry allowed by master skill
- **Output stability:** Same input → consistent quality (not identical text)
- **Error rate target:** < 5% validation failures

---

## Maintenance & Updates

### When to update this skill:
- LinkedIn algorithm changes (new ranking signals)
- Brand voice evolution for Nofil Shoaib
- New content categories emerge
- SEO best practices shift
- User feedback on post performance

### Version tracking:
- Log significant changes to generation logic
- Document new anti-patterns as they're discovered
- Update example outputs when format evolves

---

**Version:** 1.0  
**Last Updated:** 2026-06-19  
**Parent Skill:** masterPostGen.md  
**Dependencies:** None
