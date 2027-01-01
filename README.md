# MediaSavior plugins for Cursor

[MediaSavior](https://www.mediasavior.com) publishes two independent Cursor plugins. Each connects Cursor to a hosted Model Context Protocol (MCP) server over Streamable HTTP.

## NextEO

[NextEO](https://www.nexteo.ai) reports how visible your business is in AI search. Read visibility scores, review tracked prompts and see which sources AI answers cite. The connector is read-only and cannot edit your website.

Once listed, search the Cursor Marketplace for **NextEO** by **MediaSavior**, select **Install** and connect your NextEO account.

Try asking “Which sources did AI answers cite for my business?”

[Connection guide](https://www.nexteo.ai/connect-ai) · [Privacy](https://www.nexteo.ai/privacy) · [Terms](https://www.nexteo.ai/terms)

## Mops

[Mops](https://mops.bot) lets you hand tasks to your crew, check progress and review pending approvals. Risky actions wait for your approval.

Once listed, search the Cursor Marketplace for **Mops** by **MediaSavior**, select **Install** and connect your Mops account. Choose the workspace you want Cursor to access.

Try asking “Which tasks are waiting for my approval?”

[Contact Mops](https://mops.bot/contact) · [Privacy](https://mops.bot/privacy) · [Terms](https://mops.bot/terms)

## Connect and sign in

1. Open Cursor Settings and find the plugin's MCP server under **Tools & MCP**. Enable it and select **Connect** if prompted.
2. Sign in on the product's own site, review the requested access and approve it. Each service handles OAuth separately. NextEO registers the client automatically.
3. Return to Cursor and check that the server's tools are available. You do not need to put credentials in a file.

## Troubleshooting

- **Listing unavailable?** You can connect directly before publication. Copy the server entry from [NextEO](plugins/nexteo/mcp.json) or [Mops](plugins/mops/mcp.json) into the `mcpServers` object in your project's `.cursor/mcp.json`. If the file does not exist, copy the whole JSON file. Remove the manual entry when you install the corresponding plugin to avoid duplicate tools.
- **Missing tools or expired session?** Check your connection, then reconnect the server and sign in again. If access is denied, confirm the account and workspace with your administrator.
- **Request timed out?** Check whether your network allows HTTPS to the server in the linked configuration. Check Mops task history before retrying a submission to avoid creating a duplicate.

For plugin help, email [MediaSavior](mailto:contact@mediasavior.com). For NextEO account questions, email [NextEO support](mailto:nexteo@mediasavior.com). Include the plugin name and Cursor version. Leave out credentials and private workspace data.

## License

[MIT](LICENSE)
