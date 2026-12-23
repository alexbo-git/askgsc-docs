# AskGSC for GitHub Copilot

Bring Google Search Console evidence into your coding workflow. AskGSC exposes 11 read-only MCP tools via a hosted endpoint, so you can prioritize SEO changes using actual search performance instead of guesses.

## Getting started

Once listed, install from Awesome Copilot:

```sh
copilot plugin install askgsc@awesome-copilot
```

For local testing before publication, clone this repository and use the direct-install command (deprecated in newer Copilot CLI versions):

```sh
git clone https://github.com/alexbo-git/askgsc-docs.git
cd askgsc-docs
copilot plugin install ./copilot/askgsc
```

Open Copilot and authorize the AskGSC server when prompted. You need an AskGSC account connected to a Google account with access to at least one Search Console property. No Google API key or local MCP server is needed.

- [Account and setup](https://askgsc.app/connect)
- [AskGSC](https://askgsc.app)
- [Privacy policy](https://askgsc.app/privacy-policy)
- [Terms of service](https://askgsc.app/terms-of-service)
- [Support](https://askgsc.app/contact)

## Example prompts

- List my Search Console properties and summarize the latest complete 28 days of search performance.
- Find pages losing clicks compared with the previous 28 days, and map their URLs to routes in this repository.
- Identify high-impression, low-CTR queries and propose changes to relevant page titles and descriptions, using current code as context.

The included `search-performance-review` skill guides Copilot through a reproducible SEO review. AskGSC itself cannot change Search Console data, website settings or repository files. Repository changes are a separate Copilot action and should be made only when requested.

The plugin configuration and skill are MIT licensed. The hosted AskGSC service is subject to its own terms.
