# Audience Research Skills

**Build with audience insight, not assumptions.**

AI agent skills that give instant access to real human perspectives on any audience. Predict behaviour, validate ideas, shape messaging, and more - powered directly by what your target audience thinks and feels. Built for Claude, Claude Code, Cursor and other AI tools.

Built by [OV Labs](https://originalvoices.ai). Learn more about what we do and how it works at the [OriginalVoices docs](https://docs.originalvoices.ai).

**Contributions welcome!** Found a way to improve a skill or have a new one to add? [Open a PR](#contributing).

## What are Skills?

Skills are markdown files that give AI agents specialized knowledge and workflows for specific tasks. When you add these to your project, Claude Code can recognize when you're working on an audience research task and apply the right frameworks and best practices - using OriginalVoices Digital Twins (`ask_twins`) to gather real audience insight.

## Available Skills

<!-- SKILLS:START -->
| Skill | Description |
|-------|-------------|
| [deep-customer-research](skills/deep-customer-research/) | Conduct deep qualitative customer research on any topic using 10-12 comprehensive questions covering behaviour, pain points, emotions, priorities, decision-making, unmet needs, trust signals, and willingness to pay. |
| [icp-discovery](skills/icp-discovery/) | Find your ideal customer profile by testing a product or concept across 5+ distinct demographic segments simultaneously, ranking segments by fit and extracting messaging guidance for the top ICP. |
| [creative-testing](skills/creative-testing/) | Test and validate creative concepts — ads, copy, taglines, scripts, packaging — with real audience feedback before spending budget. Supports up to 10-12 concepts in a single session. |
| [facebook-ad-copy](skills/facebook-ad-copy/) | Generate Facebook and Instagram ad copy grounded in real audience insight, creating 10-15 ad variations rooted in what real people actually said. |
| [google-ad-copy](skills/google-ad-copy/) | Generate Google Responsive Search Ad (RSA) assets grounded in real audience insight — 15 headlines and 4 descriptions optimized for Quality Score. |
| [landing-page-optimization](skills/landing-page-optimization/) | Optimize landing page messaging and conversion elements using real audience insight covering headline testing, trust signals, CTA preferences, and conversion drivers. |
| [email-campaign-copy](skills/email-campaign-copy/) | Generate email marketing campaigns informed by real subscriber insight — subject lines, opening hooks, CTA drivers, and frequency tolerance. |
| [feature-concept-testing](skills/feature-concept-testing/) | Validate feature concepts with real user insight before committing engineering resources — test whether a feature solves a real problem, how users would use it, and whether they'd pay for it. |
| [brand-messaging-validation](skills/brand-messaging-validation/) | Validate brand messaging with real audience insight — positioning clarity, emotional resonance, authenticity, and differentiation. |
| [content-generation-optimization](skills/content-generation-optimization/) | Generate SEO and AEO-optimized content informed by real audience insight — blog posts, articles, and guides that rank well and get read. |
| [creative-brief](skills/creative-brief/) | Generate a creative brief grounded in real audience insight — giving creative teams a validated human foundation to build from, not assumptions. |
| [idea-validation](skills/idea-validation/) | Validate a business idea, product concept, or value proposition with real audience feedback — delivering a clear Go / Pivot / Kill verdict with evidence. |
| [product-description-optimization](skills/product-description-optimization/) | Optimize ecommerce product descriptions using real audience insight — what matters to buyers, what language resonates, and what drives purchase decisions. |
| [video-script-generation](skills/video-script-generation/) | Generate video scripts for creators or AI, informed by real audience insight — hooks, tone, pacing, and engagement drivers optimized for the target audience. |
| [roundtable-twin-interviews](skills/roundtable-twin-interviews/) | Run adaptive multi-round moderated interviews with Digital Twins — 8 rounds of iterative questioning that goes deeper with each pass, producing a full transcript and analytical research report. |
<!-- SKILLS:END -->

## Installation

### Option 1: CLI Install (Recommended)

Use [npx skills](https://github.com/vercel-labs/skills) to install skills directly:

```bash
# Install all skills
npx skills add ovlabs/audienceresearchskills

# Install specific skills
npx skills add ovlabs/audienceresearchskills --skill deep-customer-research icp-discovery

# List available skills
npx skills add ovlabs/audienceresearchskills --list
```

This automatically installs to your `.claude/skills/` directory.

### Option 2: Claude Code Plugin

Install via Claude Code's built-in plugin system. The plugin installs all the skills and connects Claude Code to the OriginalVoices MCP server, so there is nothing else to set up. You sign in to OriginalVoices the first time a skill asks the Twins.

```bash
/plugin install originalvoices --marketplace ovlabs/audienceresearchskills
```

On Claude Code older than 2.1.275, use two steps:

```bash
# Add the marketplace
/plugin marketplace add ovlabs/audienceresearchskills

# Install all audience research skills
/plugin install originalvoices
```

The plugin was called `audience-research-skills` before. If you installed it under that name, uninstall it and install `originalvoices`.

### Option 3: Clone and Copy

Clone the entire repo and copy the skills folder:

```bash
git clone https://github.com/ovlabs/audienceresearchskills.git
cp -r audienceresearchskills/skills/* .claude/skills/
```

### Option 4: Git Submodule

Add as a submodule for easy updates:

```bash
git submodule add https://github.com/ovlabs/audienceresearchskills.git .claude/audienceresearchskills
```

Then reference skills from `.claude/audienceresearchskills/skills/`.

### Option 5: Fork and Customize

1. Fork this repository
2. Customize skills for your specific needs
3. Clone your fork into your projects

### Option 6: SkillKit (Multi-Agent)

Use [SkillKit](https://github.com/rohitg00/skillkit) to install skills across multiple AI agents (Claude Code, Cursor, Copilot, etc.):

```bash
# Install all skills
npx skillkit install ovlabs/audienceresearchskills

# Install specific skills
npx skillkit install ovlabs/audienceresearchskills --skill deep-customer-research icp-discovery

# List available skills
npx skillkit install ovlabs/audienceresearchskills --list
```

## Prerequisites

These skills require access to OriginalVoices Digital Twins via the `ask_twins` function. This is available through the [OriginalVoices MCP server](https://docs.originalvoices.ai). The Claude Code plugin (Option 2) connects it for you; with any other install option, connect it yourself.

## Usage

Once installed, just ask Claude Code to help with audience research tasks:

```
"Help me understand what our customers think about screen time management"
→ Uses deep-customer-research skill

"Find the best audience for my meal planning app"
→ Uses icp-discovery skill

"Test these 5 ad concepts with our target audience"
→ Uses creative-testing skill

"Write Facebook ads for our skincare product"
→ Uses facebook-ad-copy skill

"Validate our new brand positioning"
→ Uses brand-messaging-validation skill
```

You can also invoke skills directly:

```
/deep-customer-research
/icp-discovery
/creative-testing
```

## Skill Categories

### Customer Research
- `deep-customer-research` — Comprehensive qualitative research on any topic
- `icp-discovery` — Find your ideal customer profile across segments
- `roundtable-twin-interviews` — Adaptive multi-round moderated interviews

### Validation
- `idea-validation` — Validate business ideas with a Go / Pivot / Kill verdict
- `feature-concept-testing` — Validate features before building

### Creative & Ad Copy
- `creative-brief` — Audience-informed creative briefs for teams and agencies
- `creative-testing` — Test creative concepts before spending budget
- `facebook-ad-copy` — Audience-informed Facebook/Instagram ads
- `google-ad-copy` — Audience-informed Google RSA assets
- `video-script-generation` — Video scripts optimized for target audiences

### Conversion & Messaging
- `landing-page-optimization` — Optimize pages for conversion
- `email-campaign-copy` — Subscriber-informed email campaigns
- `brand-messaging-validation` — Validate positioning and taglines
- `product-description-optimization` — Optimize ecommerce product descriptions

### Content
- `content-generation-optimization` — SEO/AEO content from audience insight

## Contributing

Found a way to improve a skill? Have a new skill to suggest? PRs and issues welcome!

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding or improving skills.

## License

[MIT](LICENSE) — Use these however you want.
