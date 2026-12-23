# PaperClic · Research connectors

Look up scientific papers and check references from your AI assistant. PaperClic searches Crossref and Europe PMC, then retrieves a public record by DOI or PMID. Open the source link to check what the article actually supports.

## Try a reference

> Find the PRISMA 2020 statement in the BMJ. Check DOI 10.1136/bmj.n71 and PMID 33782057. Do the titles and publication years agree? Link both records.

> Which part of this public citation disagrees with its DOI record? List missing fields separately.

## Connect

For clients supporting remote MCP, use Streamable HTTP at **https://mcp.paperclic.com/mcp**. The two read-only tools are `search` and `fetch`. No PaperClic login or API key is required. Client availability and permissions depend on your provider. Choose a single installation method per client.

- **Claude**. In Connectors, add a custom web connector with the URL above and select no sign-in.
- **Claude Code**. Run `claude mcp add --transport http paperclic-web https://mcp.paperclic.com/mcp` or try the packaged skill from the cloned repository with `claude --plugin-dir .`.
- **Cursor**. Merge the server entry from [mcp.json](mcp.json) into your project's `.cursor/mcp.json`. Keep your other server entries.
- **Gemini CLI**. Review [gemini-extension.json](gemini-extension.json), then run `gemini extensions install https://github.com/MedBizu/paperclic-connectors`.
- **VS Code**. Add the server as an HTTP MCP server with the URL above. Review tool permissions before running a query.
- **DeepSeek Harness and Grok**. Where a remote MCP client is available, configure the same URL as a Streamable HTTP server. Limit enabled tools to the two lookups.

To remove the connector, remove its server entry in your client. For Gemini CLI run `gemini extensions uninstall paperclic-web`.

## Scope and privacy

Use only public keywords and publication identifiers. Requests go to the PaperClic server and relevant bibliographic providers. Do not submit drafts, patient details, secrets or unpublished material. This connector does not access a personal library or retrieve full text. A ranked list of up to ten matches is a starting point for discovery. Check coverage and review the papers before drawing conclusions.

[PaperClic](https://paperclic.com) · [Help and support](https://docs.paperclic.com/integrations/paperclic) · [Privacy](https://docs.paperclic.com/integrations/paperclic/privacy) · [Terms](https://docs.paperclic.com/integrations/paperclic/terms)

Developed by Tecaless.
