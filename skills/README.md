# OriginalVoices

Ask Digital Twins of real people what they think, from inside Claude. Each Twin represents a real person and is built from that person's data, experiences and opinions.

This plugin connects Claude to [OriginalVoices](https://originalvoices.ai) and adds 15 audience research skills. Each skill asks the Twins first, then writes its output from what they said.

## What you can ask for

```
"Help me understand what our customers think about screen time management"
"Find the best audience for my meal planning app"
"Test these 5 ad concepts with women aged 25-40 in the UK"
"Should we build this feature? Here is the concept."
"Write Facebook ads for our skincare product"
```

## Skills

| Area | Skills |
|------|--------|
| Customer research | `deep-customer-research`, `icp-discovery`, `roundtable-twin-interviews` |
| Validation | `idea-validation`, `feature-concept-testing` |
| Creative and ad copy | `creative-brief`, `creative-testing`, `facebook-ad-copy`, `google-ad-copy`, `video-script-generation` |
| Conversion and messaging | `landing-page-optimization`, `email-campaign-copy`, `brand-messaging-validation`, `product-description-optimization` |
| Content | `content-generation-optimization` |

## Setup

You need an OriginalVoices account. Create one at [platform.originalvoices.ai](https://platform.originalvoices.ai).

Before the first ask, Claude has you sign in to OriginalVoices in your browser. There is no API key to copy and nothing to install.

## What the plugin does

- **Connects to one server.** The plugin connects to the OriginalVoices MCP server at `https://api.originalvoices.ai/mcp`. It runs no code on your machine.
- **Sends your research questions.** When a skill asks the Twins, the audience description and the questions go to OriginalVoices, and the Twins' answers come back. Product details reach OriginalVoices only when they are part of a question, for example a concept you ask the Twins to react to.
- **Uses your OriginalVoices account.** Answers are billed per Twin answer, which is the number of Twins times the number of questions.

Read the [privacy policy](https://www.originalvoices.ai/privacy-policy) and the [docs](https://docs.originalvoices.ai) for more.

## License

MIT. The skills are open source at [github.com/ovlabs/audienceresearchskills](https://github.com/ovlabs/audienceresearchskills).
