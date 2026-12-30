# FindMyBoard

![FindMyBoard](.claude-plugin/icon.png)

FindMyBoard helps engineers discover embedded hardware, compare specifications, research board suppliers and chipmakers, and keep project shortlists in their FindMyBoard account. This lightweight plugin connects to the hosted FindMyBoard MCP service and includes an onboarding skill for a first engineering search.

## Connect

A **free FindMyBoard account is sufficient**. Complete its normal OAuth sign-in and permission consent; no paid FindMyBoard subscription is required for MCP. Usage and capacity limits still apply. All users connect to **https://mcp.findmyboard.ai/mcp**, using Streamable HTTP. There are no client secrets or API keys to paste into this plugin. MCP usage is subject to service limits, separate from website AI-search credits.

In Claude, add this URL as a custom connector while testing, or connect through the directory when the listing is available. For Claude Code, run:

```sh
claude mcp add --transport http --scope user findmyboard https://mcp.findmyboard.ai/mcp
```

Then use `/mcp` in Claude Code to complete authentication. If you install the plugin bundle, use its included server instead of adding a second manual connection. The `get-started` skill is available as `/findmyboard:get-started` where plugin skills are supported. Interactive views depend on the host; text and structured tool results remain useful without them.

## Try it

- Show the board categories and counts, then the available chipmakers for SoMs with 16 GB RAM.
- Find Qualcomm QCS6490 SoMs with Wi-Fi 6E, 16 GB RAM and Linux.
- Compare two matching boards and show unknown specifications clearly.
- Research Toradex as a supplier and Qualcomm as a chipmaker, with recorded evidence.
- Create a project for my camera prototype and add a matching board when I select one.

## What to expect

Live filter discovery reports counts without returning board records. Searches above thirty matches need refinement; accepted searches return at most fifteen boards and comparisons cover two to four. Counts change as the catalog changes. System-on-modules and development kits remain separate categories. Missing specifications are unknown.

CRA/RED information is FindMyBoard's recorded supplier status, with evidence links where available. It does not certify every board from that supplier. Saved boards, projects, shortlists and saved searches use the connected account, shared with the website. Accepted board searches also record recent-search history. Full ten-board lists preserve their selections. Project and saved-search deletion remain website actions.

Live stock, pricing, purchases, supplier outreach and bulk catalog exports are unavailable.

## Privacy and support

Clerk manages sign-in and consent. Requested tool arguments and selected account records are processed to provide the requested result. Cloudflare hosts the MCP service; Supabase stores business records; sanitized diagnostics and usage events use Sentry and PostHog. MCP analytics excludes tool arguments/results, raw searches and conversation content. Account-linked analytics is not anonymous. See the privacy policy for retention and rights; do not put confidential conversations into project names or search labels unnecessarily.

- [Setup documentation](https://www.findmyboard.ai/resources/findmyboard-mcp)
- [Privacy policy](https://www.findmyboard.ai/privacy-policy)
- [Terms](https://www.findmyboard.ai/terms-of-service)
- [Support](https://www.findmyboard.ai/support) or contact@findmyboard.ai

## License

The files in this plugin bundle are MIT licensed. This does not license the hosted service, its source code, its catalog, or grant trademark rights. Access to the hosted service remains subject to its terms. FindMyBoard does not claim affiliation with Anthropic or other MCP clients.
