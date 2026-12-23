# AskGSC

Connect your Google Search Console properties to Antigravity through a hosted Model Context Protocol (MCP) server. AskGSC provides 11 read-only tools for analyzing queries, pages, search performance over time, period comparisons, countries, devices, search types, keyword cannibalization, opportunities and losses.

## Install locally

From the directory containing the extracted `askgsc` folder:

```sh
agy plugin validate --strict ./askgsc
agy plugin install ./askgsc
agy plugin list
```

Open Antigravity and connect the AskGSC MCP server. Follow the browser sign-in and authorization flow when prompted. Sign in to AskGSC and connect a Google account that has access to a Search Console property. No API key or client secret is needed in this plugin.

## Try it

- List my Google Search Console properties.
- Show the last 28 days of clicks, impressions, CTR and average position for my selected property.
- Compare the last 28 days with the preceding 28 days and identify pages with declining clicks.

Use a Search Console property you are authorized to access. AskGSC does not modify Search Console data or settings. Results depend on available Search Console data and your AskGSC plan.

## Privacy and support

- Website: https://askgsc.app
- Account and setup: https://askgsc.app/connect
- Privacy policy: https://askgsc.app/privacy-policy
- Terms: https://askgsc.app/terms-of-service
- MCP endpoint: https://mcp.askgsc.app/mcp

Publisher: KALYVOX SASU (France).
