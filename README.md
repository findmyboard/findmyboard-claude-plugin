# FindMyBoard

FindMyBoard helps engineers discover embedded hardware, compare specifications, research board suppliers and chipmakers, and keep project shortlists in their FindMyBoard account. The plugin provides access to the hosted FindMyBoard service and an onboarding skill for a first engineering search.

## Account access

A free FindMyBoard account is sufficient. Account access uses OAuth sign-in and permission consent. All users share the production service at https://mcp.findmyboard.ai/mcp. Search and capacity limits apply. MCP usage has separate limits from website AI-search credits. Interactive views depend on the host; text and structured results remain useful without them.

## Example requests

- Show the board categories and counts, then the available chipmakers for SoMs with 16 GB RAM.
- Find Qualcomm QCS6490 SoMs with Wi-Fi 6E, 16 GB RAM and Linux.
- Compare two matching boards and identify unknown specifications.
- Research Toradex as a supplier and Qualcomm as a chipmaker, with recorded evidence.
- Create a project for my camera prototype and add a board that I select.

## Catalog and account behavior

Live filter discovery reports counts without returning board records. Searches above thirty matches need refinement; accepted searches return at most fifteen boards and comparisons cover two to four. Counts change as the catalog changes. System-on-modules and development kits are separate categories. Missing specifications are unknown.

CRA/RED information is FindMyBoard's recorded supplier status, with evidence links where available. It does not certify every board from that supplier.

Saved boards, projects, shortlists and saved searches belong to the connected account and are shared with the website. Accepted board searches record recent-search history. Account changes require the user's intent. Full ten-board lists preserve their selections and reject additions. Project and saved-search deletion remain website actions.

Live stock, pricing, purchases, supplier outreach and bulk catalog exports are unavailable.

## Privacy and support

Clerk manages sign-in and consent. Requested tool arguments and selected account records are processed to provide the requested result. Cloudflare hosts the service; Supabase stores business records; sanitized diagnostics and usage events use Sentry and PostHog. MCP analytics excludes tool arguments and results, raw searches and conversation content. Account-linked analytics is not anonymous. The privacy policy describes retention and rights. Project descriptions and search requirements are account data; confidential information should be limited to what the requested task needs.

- [Documentation](https://www.findmyboard.ai/resources/findmyboard-mcp)
- [Privacy policy](https://www.findmyboard.ai/privacy-policy)
- [Terms](https://www.findmyboard.ai/terms-of-service)
- [Support](https://www.findmyboard.ai/support) or contact@findmyboard.ai

## License

The files in this plugin bundle are MIT licensed. This does not license the hosted service, its source code or its catalog, or grant trademark rights. Access to the hosted service remains subject to its terms. FindMyBoard does not claim affiliation with Anthropic or other MCP clients.
