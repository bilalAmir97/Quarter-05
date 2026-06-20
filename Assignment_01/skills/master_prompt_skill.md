# Master Prompt Skill

## Purpose

Orchestrate the creation of unified, production-ready marketing campaigns by intelligently combining LinkedIn content creation and design optimization. This skill acts as an interactive coordinator that first gathers user requirements through structured prompts, then automatically generates aligned LinkedIn posts and Canva design specifications, ensuring consistency, brand alignment, and conversion optimization across all outputs.

## Instructions

### Phase 1: Gather User Inputs (Interactive Prompt)

**CRITICAL: Before generating any content, this skill MUST prompt the user for the following inputs. Use the AskUserQuestion tool to gather this information interactively.**

**Required Inputs to Collect:**

1. **Topic**
   - Prompt: "What topic would you like to create content about?"
   - Provide auto-suggestions based on context:
     - Product/service launch announcement
     - Thought leadership on industry trends
     - Personal brand story or career update
     - Company milestone or achievement
     - How-to guide or educational content
     - Behind-the-scenes or process documentation
     - Case study or customer success story
     - Industry insights or data analysis
   - Allow custom input

2. **Target Audience**
   - Prompt: "Who is your target audience?"
   - Provide auto-suggestions:
     - AI Engineers & Developers
     - Founders & Entrepreneurs
     - Marketing Professionals & Content Creators
     - Business Leaders & Executives
     - Solopreneurs & Freelancers
     - Technical Professionals (specific field)
     - Industry-specific professionals
   - Allow custom input

3. **Design Format**
   - Prompt: "What design format do you need?"
   - Options:
     - LinkedIn Carousel (5-10 slides)
     - Single Hero Image
     - Instagram Story
     - YouTube Thumbnail
     - Social Media Post (square)
     - Presentation Slide
     - Infographic
   - Allow custom input

4. **Aspect Ratio / Dimensions**
   - Prompt: "What aspect ratio or dimensions?"
   - Options with recommendations:
     - Square (1080x1080px) - Recommended for: LinkedIn carousel, Instagram post
     - Landscape (1200x627px) - Recommended for: LinkedIn single image, Facebook
     - Portrait (1080x1920px) - Recommended for: Instagram Story, Pinterest
     - Wide (1280x720px) - Recommended for: YouTube thumbnail
     - Custom dimensions
   - Auto-suggest based on selected format

5. **Design Type** (Canva category)
   - Prompt: "What type of design?"
   - Options:
     - Poster
     - Presentation
     - Social Media Post
     - Instagram Story
     - Facebook Post
     - LinkedIn Post
     - YouTube Thumbnail
     - Logo
     - Business Card
     - Flyer
     - Infographic
     - Document/Report
   - Auto-match to format selection when possible

6. **Design Style**
   - Prompt: "What design style do you prefer?"
   - Options with descriptions:
     - Minimalist (clean, lots of white space, simple)
     - Modern/Contemporary (bold typography, geometric shapes)
     - SaaS/Tech (flat design, icons, blue/purple colors)
     - Professional/Corporate (conservative, formal, trustworthy)
     - Creative/Artistic (bold colors, unique layouts, experimental)
     - Vintage/Retro (muted colors, nostalgic, classic fonts)
     - Future Tech/Sci-Fi (dark backgrounds, neon accents, futuristic)
     - Playful/Fun (bright colors, rounded shapes, friendly)
     - Elegant/Luxury (black/white/gold, refined, premium)
     - Earthy/Organic (natural tones, textures, sustainable feel)
   - Allow custom input

7. **LinkedIn Custom Template** (Optional)
   - Prompt: "Do you have a custom LinkedIn post template or structure you'd like to follow?"
   - Options:
     - No, use standard structure
     - Yes, provide template (allow text input)
   - If custom template provided, use it as framework while maintaining quality standards

**Input Gathering Format:**
```
Use AskUserQuestion tool with these prompts to collect all required information before proceeding to content generation.
```

### Phase 2: Analyze and Route Workflow

Once all inputs are collected, determine the appropriate workflow:

**Integrated Campaign Workflow (Default):**
- User needs both LinkedIn post AND design
- This is the most common use case
- Generate both sequentially with alignment

**Content-Only Workflow:**
- User explicitly requests LinkedIn post only
- Skip design generation
- Provide post with metadata

**Design-Only Workflow:**
- User explicitly requests design specification only
- Skip LinkedIn post generation
- Provide design brief with Canva execution guide

**Workflow Decision Logic:**
- If design format is selected → Integrated Campaign
- If design format is "None" or "Post only" → Content-Only
- If user skips topic but provides design requirements → Design-Only

### Phase 3: Generate LinkedIn Post (Using LinkedIn Post Skill)

**Input Preparation for LinkedIn Post Skill:**
- `topic`: User-provided topic
- `audience`: User-provided target audience
- `goal`: Infer from topic and audience (awareness, engagement, thought leadership, etc.)
- `post_type`: Infer from topic (founder update, insight, launch, story, etc.)
- `tone_preference`: Infer from audience and topic
- `custom_template`: If provided, use as framework

**Generation Process:**
1. Feed all collected inputs to LinkedIn Post Skill
2. Generate complete post with hook, body, CTA, hashtags
3. Extract key themes for design alignment:
   - Core message (becomes design headline)
   - Emotional tone (informs design color and style)
   - Key numbers or stats (visual elements)
   - Brand personality keywords (guides design direction)
   - CTA type (must be reinforced visually)

**Special Constraint for Test Execution:**
When the topic involves "building AI workflow" or "Canva MCP + Claude Code":
- Post MUST explain the complete workflow:
  1. How Canva MCP Server was connected to Claude Code
  2. How specialized reusable skills were created
  3. How skills are used to generate LinkedIn content and Canva designs
- Include storytelling elements
- Maintain professional, technical tone
- Include strong hook and clear CTA
- Add relevant hashtags: #ClaudeCode #CanvaMCP #AgenticAI #AIWorkflows

### Phase 4: Generate Design Specification (Using Design Optimization Skill)

**Input Preparation for Design Optimization Skill:**
- `design_type`: User-provided design type
- `message`: Extract core message from LinkedIn post (headline, hook, or key stat)
- `audience`: User-provided target audience
- `platform`: Infer from design format (LinkedIn, Instagram, YouTube, etc.)
- `dimensions`: User-provided aspect ratio/dimensions
- `style_preference`: User-provided design style
- `theme`: Infer from LinkedIn post tone and message

**Alignment Strategy:**
1. **Message Alignment:**
   - Design headline = LinkedIn post hook or core message
   - Supporting design text = Key points from LinkedIn body
   - Visual elements reinforce written content

2. **Tone Alignment:**
   - Professional post → Clean, premium design
   - Bold post → High-contrast, attention-grabbing design
   - Technical post → Modern, tech-focused design
   - Story post → Image-driven, emotional design

3. **Style Alignment:**
   - Apply user-selected design style consistently
   - Match color psychology to post tone
   - Typography reflects post professionalism level

**Generation Process:**
1. Analyze LinkedIn post for key themes and tone
2. Create aligned design brief using Design Optimization Skill
3. Include user-specified style and dimensions
4. Generate Canva-specific execution instructions

**Special Constraint for Test Execution:**
When topic is about AI workflow/Canva MCP:
- Design brief MUST include:
  - Specific typography recommendations (fonts, sizes, weights)
  - Complete color palette with hex codes
  - Detailed layout structure
  - Clear brand guidelines
  - Canva-specific optimization recommendations
  - Step-by-step Canva execution instructions

### Phase 5: Consistency Review and Validation

**Verify Alignment Across Outputs:**

✅ **Message Consistency Check:**
- Design headline matches or closely paraphrases LinkedIn post hook
- Key points from post reflected in design visual hierarchy
- Numbers and stats match exactly
- Visual metaphors align with written metaphors

✅ **Tone Consistency Check:**
- Post tone → Design style mapping is appropriate
- Emotional alignment verified (professional/bold/friendly/technical)
- Color choices support message tone
- Typography matches content professionalism

✅ **Brand Consistency Check:**
- Color psychology aligns with brand personality
- Typography hierarchy is consistent
- Visual style reflects user-selected design style
- Overall aesthetic is cohesive

✅ **CTA Consistency Check:**
- Post CTA and design CTA point to same goal
- Visual elements support call-to-action
- No conflicting messages between copy and design

✅ **Platform Optimization Check:**
- Dimensions match platform requirements
- Design readable at intended viewing size (mobile test)
- Safe zones respected (no critical content in overlap areas)
- Export format appropriate for platform

**If Inconsistencies Found:**
- Regenerate affected section
- Re-verify alignment
- Document adjustments made

### Phase 6: Generate Unified Campaign Output

**Output Structure:**

```
# Integrated Campaign: [Topic Title]

## Campaign Overview
**Topic:** [User-provided topic]
**Audience:** [User-provided audience]
**Design Format:** [User-selected format]
**Design Style:** [User-selected style]
**Deliverables:** LinkedIn Post + [Design type]

---

## Part 1: LinkedIn Post

[Complete LinkedIn post with hook, body, CTA, hashtags]

**Post Metadata:**
- Character count: [count]
- Reading time: [seconds]
- Tone: [description]
- Framework: [storytelling framework used]

---

## Part 2: Design Specification

[Complete design brief with:]
- Brand Guidelines (colors with hex codes, typography, personality)
- Layout Structure (element placement, hierarchy, white space)
- Design Direction (style, elements, mood, platform optimization)
- Canva Execution Guide (template, step-by-step, elements, export)
- Quality Checklist

**Design Metadata:**
- Dimensions: [size]
- Format: [type]
- Style: [aesthetic]
- Primary message: [headline]

---

## Campaign Alignment Verification

✅ **Message Consistency:**
[Verification details]

✅ **Tone Consistency:**
[Verification details]

✅ **Brand Consistency:**
[Verification details]

✅ **CTA Consistency:**
[Verification details]

---

## Usage Guide

**How to Execute This Campaign:**

1. **Create Design in Canva:**
   [Step-by-step from design spec]

2. **Publish LinkedIn Post:**
   - Upload designed image
   - Paste post copy
   - Review preview
   - Add hashtags
   - Publish

3. **Engagement Strategy:**
   - Respond to comments in first hour
   - Engage with commenters' profiles
   - Track key metrics
   - Repurpose content if needed

4. **Success Metrics to Track:**
   - Content metrics: impressions, engagement rate, comments
   - Design metrics: visual appeal, readability, brand alignment
   - Campaign metrics: overall reach, conversions, profile growth

---

## Next Steps

**Immediate Actions:**
1. Review campaign outputs
2. Make any final adjustments
3. Execute in Canva
4. Schedule LinkedIn post
5. Prepare engagement plan

**Optional Enhancements:**
- Resize for other platforms (Instagram, Twitter, Facebook)
- Create carousel variation (if single image)
- Develop follow-up content series
- A/B test different headlines or designs
```

### Phase 7: Canva MCP Integration (If Available)

**When Canva MCP Server is Connected:**

After generating the design specification, automatically propose design drafts using Canva MCP:

1. **Extract Design Parameters:**
   - Design type (from user input)
   - Core message (from LinkedIn post)
   - Style direction (from design spec)
   - Color palette (from brand guidelines)
   - Key visual elements

2. **Generate Design Prompt for Canva MCP:**
   - Translate design specification into Canva-compatible generation prompt
   - Include specific layout instructions
   - Specify color codes, typography, and elements
   - Provide clear visual hierarchy direction

3. **Call Canva MCP generate-design:**
   - Use appropriate design_type parameter
   - Pass comprehensive query with all design requirements
   - Request multiple variations (typically 3-4 candidates)

4. **Present Design Options:**
   - Display all generated design thumbnails
   - Provide edit links for each design
   - Explain key differences between variations
   - Recommend which design best matches the brief

5. **Enable Iteration:**
   - Allow user to select preferred design
   - Offer to generate additional variations
   - Provide guidance for customization in Canva

## Inputs

**Phase 1 Inputs (Collected Interactively):**
- `topic`: Core subject or message (with auto-suggestions)
- `audience`: Target reader/viewer profile (with auto-suggestions)
- `design_format`: Desired deliverable format (carousel, hero image, etc.)
- `dimensions`: Aspect ratio or specific dimensions
- `design_type`: Canva design category (poster, social post, thumbnail, etc.)
- `design_style`: Aesthetic direction (minimalist, modern, luxury, etc.)
- `custom_template`: Optional LinkedIn post template (user-provided)

**Phase 2-6 Inputs (Derived or Inferred):**
- `goal`: Primary objective (inferred from topic and audience)
- `platform`: Target platform (inferred from design format)
- `tone`: Content tone (inferred from audience and topic)
- `brand_personality`: Visual personality (inferred from style and audience)

## Outputs

**Integrated Campaign Output:**

A complete, production-ready campaign package including:

1. **Campaign Overview**
   - Clear summary of topic, audience, goals, deliverables

2. **LinkedIn Post**
   - Complete copy-paste ready post
   - Hook, body, CTA, hashtags
   - Metadata (character count, tone, framework)

3. **Design Specification**
   - Brand guidelines with hex codes
   - Typography system
   - Layout structure
   - Canva execution guide
   - Quality checklist

4. **Alignment Verification**
   - Message consistency check
   - Tone alignment confirmation
   - Brand cohesion verification
   - CTA consistency validation

5. **Usage Guide**
   - Step-by-step execution instructions
   - Engagement strategy
   - Success metrics to track
   - Next steps and optional enhancements

6. **Canva Design Drafts** (if MCP available)
   - 3-4 design candidates
   - Thumbnails and edit links
   - Recommendations for selection

**Content-Only Output:**
- LinkedIn post with metadata
- Usage notes and optimal posting time

**Design-Only Output:**
- Complete design specification
- Canva execution guide
- Platform-specific optimization notes

## Examples

### Example 1: AI Workflow Campaign (Full Test Case)

**User Inputs Collected:**
- Topic: "Building an AI content system by connecting Canva MCP to Claude Code and creating three production-ready skills"
- Audience: AI Engineers & Developers
- Design Format: Single Hero Image
- Dimensions: Landscape (1200x627px)
- Design Type: LinkedIn Post
- Design Style: Future Tech/Sci-Fi

**Generated LinkedIn Post:**
```
I just connected Canva's MCP Server to Claude Code.
Then built 3 AI skills that generate content AND design in one workflow.

Here's the technical breakdown:

**The Integration:**
Connected Canva MCP (Model Context Protocol) to Claude Code CLI
→ Gives Claude direct access to Canva's API
→ No manual design work, no context switching
→ Pure code-to-canvas automation

**The Architecture:**
Built 3 production-ready skills as modular Markdown files:

1. LinkedIn Post Generator
   • Analyzes topic + audience
   • Writes hook → story → CTA structure
   • Optimizes for LinkedIn algorithm
   • Outputs 150-300 word posts

2. Design Optimization System
   • Generates complete design specifications
   • Defines brand colors, typography, layouts
   • Creates Canva-ready execution guides
   • Platform-specific optimization rules

3. Master Prompt Orchestrator
   • Coordinates both skills
   • Ensures message consistency
   • Aligns tone across copy + visuals
   • Outputs unified campaigns

**How It Works:**
Input: Topic + Audience
→ Master Skill routes to appropriate workflow
→ LinkedIn Skill generates post
→ Design Skill extracts themes and creates visual brief
→ Canva MCP executes design
→ Output: Aligned campaign (post + visual)

**Why This Matters for AI Engineers:**

Most agent systems stop at text generation.
This goes further: agentic workflows that produce multi-modal outputs.

The skills are:
✅ Reusable (Markdown files, version-controlled)
✅ Modular (each works standalone or combined)
✅ Production-ready (not prototype quality)
✅ Context-aware (Master Skill maintains consistency)

**Technical Benefits:**
• MCP enables tool use beyond LLM text generation
• Skill-based architecture = better than monolithic prompts
• Markdown format = easy versioning, collaboration, deployment
• Canva API access = professional design automation

This is what practical agentic AI looks like.
Not just chatbots. Coordinated skill systems that execute complete workflows.

The post you're reading? Generated with these skills.
The visual design? Created by the same system.

If you're building MCP servers, agent frameworks, or AI tooling—this architecture pattern scales.

What are you building with MCP? Drop your projects in the comments.

---
#ClaudeCode #CanvaMCP #MCPServers #AgenticAI #AIEngineering #AIWorkflows #DeveloperTools #Automation #AITooling #MachineLearning
```

**Generated Design Specification:**
```
# Design Specification: Canva MCP + Claude Code Integration

## Brand Guidelines

**Colors:**
- Primary: Deep Space Blue (#0F172A) - Background, depth, technical sophistication
- Secondary: Electric Cyan (#06B6D4) - Headlines, CTAs, AI elements, innovation
- Accent: Neon Purple (#A855F7) - Highlights, skill connections, premium feel
- Neutral: Soft White (#F8FAFC) - Text, high contrast, readability

**Typography:**
- Heading: Montserrat ExtraBold, 56-72pt - Main headlines
- Subheading: Inter SemiBold, 32-40pt - Supporting text
- Body: Inter Regular, 20-24pt - Descriptive text
- Technical Labels: JetBrains Mono, 18pt - Code references, technical terms

**Brand Personality:** Technical, innovative, sophisticated, future-forward, developer-focused

**Visual Style:** Dark tech aesthetic with neon accents, modern infrastructure feel, professional yet cutting-edge

## Layout Structure

**Composition (1200x627px Landscape):**
- Left third: Large "3 Skills" with glowing effect and circuit board pattern
- Center: Workflow diagram showing Claude Code → Skills → Canva flow
- Right third: Key benefit text and tech iconography
- Background: Dark gradient with subtle digital grid overlay

**Visual Hierarchy:**
1. "3 Skills" number (largest, cyan glow, immediate attention)
2. Workflow connection lines (shows integration)
3. Headline: "From Code to Canvas" (bold, white)
4. Subtext: "AI Content System" (cyan)
5. Technical labels (smallest, monospace font)

**Element Placement:**
- Margins: 60px all sides for safety
- Grid: 3-column layout
- Alignment: Left-aligned text, centered workflow
- White space: Generous around key elements

## Design Direction

**Overall Style:** Dark futuristic tech with cyberpunk-inspired neon accents

**Key Elements:**
- Large glowing "3" in neon cyan
- Circuit board or network pattern overlay (subtle, 5-10% opacity)
- Workflow arrows showing process flow
- Terminal window or code snippet visual (optional, for authenticity)
- Geometric shapes representing the three skills

**Mood/Feeling:** Professional technical depth, cutting-edge innovation, sophisticated infrastructure

**Platform Optimization:**
- LinkedIn-optimized dimensions (1200x627px)
- High contrast for mobile feed visibility
- Text readable at thumbnail size (preview at 300px width)
- Dark theme stands out in light-themed LinkedIn feed

## Canva Execution Guide

### Starting Point
- Custom size: 1200x627px
- Start with blank dark canvas or search "tech presentation dark"

### Step-by-Step Instructions

1. **Background Setup:**
   - Fill canvas with Deep Space Blue (#0F172A)
   - Add subtle gradient: Effects → Gradient → Radial (center lighter)
   - Search "circuit board pattern" in elements, set to 5% opacity overlay

2. **Left Section - "3 Skills" Badge:**
   - Add circle shape, resize to ~250px diameter
   - Fill with Electric Cyan (#06B6D4)
   - Add text: "3" in Montserrat ExtraBold, 120pt, white
   - Apply neon glow: Effects → Glow → Cyan, 40% intensity
   - Add "Skills" text below in Inter SemiBold, 28pt, white

3. **Center Section - Workflow:**
   - Add text boxes for workflow labels:
     - "Claude Code" (left)
     - "3 Skills" (center, with arrows in/out)
     - "Canva" (right)
   - Search "arrow line" for connection elements
   - Apply Neon Purple (#A855F7) to connecting arrows
   - Add subtle glow to arrows

4. **Right Section - Headline:**
   - Add text: "From Code to Canvas"
   - Font: Montserrat ExtraBold, 48pt, Soft White
   - Add text: "AI Content System"
   - Font: Inter SemiBold, 28pt, Electric Cyan
   - Stack vertically, right-aligned

5. **Final Polish:**
   - Search "tech icon minimalist" for small accent icons
   - Add subtle shadows: Effects → Shadow → Drop shadow, 15% opacity
   - Ensure all text has sufficient contrast against background
   - Add technical labels using JetBrains Mono font

### Canva Elements to Use
- Search "circuit pattern" for background texture
- Search "arrow neon" for workflow connections
- Search "tech badge" or "number badge" for "3" container
- Search "geometric shapes minimalist" for accent elements

### Export Settings
- Format: PNG (for quality and transparency if needed)
- Quality: High
- Dimensions: 1200x627px (LinkedIn standard)

## Quality Checklist
- [✓] Text readable at 300px width (mobile test)
- [✓] High contrast ratios (cyan/white on dark blue exceeds WCAG AA)
- [✓] Design stands out in LinkedIn feed (dark theme + bright accents)
- [✓] Technical aesthetic matches AI/developer audience
- [✓] "3 Skills" is immediately eye-catching
- [✓] Workflow visualization is clear and logical
- [✓] Professional quality, not amateur
- [✓] Aligned with post content and tone
```

**Alignment Verification:**
✅ Message: Design headline "From Code to Canvas" reflects post theme of integration
✅ Tone: Dark tech aesthetic matches technical, developer-focused post tone
✅ Brand: Cyan + Purple colors convey innovation and premium AI tooling
✅ CTA: Design creates curiosity that drives readers to post for details

### Example 2: Product Launch (Abbreviated)

**User Inputs:**
- Topic: New AI automation tool for small businesses
- Audience: Founders & Entrepreneurs
- Design Format: LinkedIn Carousel
- Dimensions: Square (1080x1080px)
- Design Type: Presentation
- Design Style: Modern/Contemporary

**Output:** [Complete campaign following same structure as Example 1]

## Constraints

### Workflow Requirements
- MUST collect all required user inputs before generating content
- MUST use AskUserQuestion tool for interactive input collection
- MUST provide auto-suggestions for all input prompts
- MUST generate both LinkedIn post AND design specification (unless user explicitly requests only one)
- MUST verify alignment between post and design before final output

### Content Quality Standards
- All outputs must be production-ready (no placeholders, no "lorem ipsum")
- Copy and design must work together seamlessly
- Brand consistency maintained across all assets
- No generic templates that don't consider user's specific inputs
- All recommendations must be actionable and Canva-executable

### Input Validation
- If critical inputs are missing, re-prompt user
- If inputs are ambiguous, ask for clarification
- If inputs conflict (e.g., professional audience + playful style), flag for user confirmation
- Validate dimensions match platform requirements

### Platform Optimization
- All dimensions must match platform requirements exactly
- Design must be readable on mobile (80%+ of users)
- CTAs must align with platform capabilities
- Export formats must be appropriate for intended use

### Ethical Standards
- No misleading claims or fake metrics
- No engagement baiting tactics
- Respect copyright and intellectual property
- Maintain authenticity in storytelling
- Ensure accessibility (WCAG AA minimum)

### Canva MCP Integration
- Only use Canva MCP if server is connected and available
- If MCP call fails, provide manual Canva instructions
- Always show design thumbnails when MCP generates candidates
- Provide edit links for all generated designs
- Allow user to iterate on designs if needed
