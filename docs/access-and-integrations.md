# Access, SharePoint, Copilot and tracing

How to give people and assistants access, and where the documents can come from.

## SharePoint through Microsoft Graph

`evidence-mcp sync-sharepoint` copies a SharePoint library into a corpus through Microsoft Graph,
with app-only access to that one site (`Sites.Selected`), and classifies each file by its
**Purview sensitivity label**. Unlabelled files, and labels not in the mapping, are treated as
`restricted`, so a labelling gap can only narrow access. Re-syncs download only changed files,
move re-labelled files and remove deleted ones; answers cite the SharePoint link. Word documents
(`.docx`) are now indexed too. Setup and permissions: [docs/sharepoint.md](sharepoint.md);
example configuration: [sharepoint.example.toml](../sharepoint.example.toml).

```bash
evidence-mcp sync-sharepoint --config sharepoint.toml --out corpus-sharepoint
evidence-mcp ingest --corpus corpus-sharepoint --ceiling internal
```

## Microsoft 365 Copilot through Copilot Studio

[integrations/copilot-studio](../integrations/copilot-studio/) connects a Copilot Studio agent to
this server as an MCP tool, published to Microsoft 365 Copilot and Teams. The agent calls the
server with the **signed-in user's** Entra ID token, so each person sees documents up to their
own clearance, managed by role assignment in Entra; the agent holds no broader credential. The
folder has the custom connector (streamable MCP, OAuth 2.0 with Entra ID), the agent's
instructions and the setup steps; tests check that the connector asks for exactly the scope the
server requires. It is configuration for a tenant, not a tested deployment.

Together with the SharePoint sync, the chain is: documents labelled in Purview, synced through
Microsoft Graph with their labels as classification, served to Copilot users within their roles.

## Access management

Over HTTP, every request needs a bearer token, and each caller sees documents up to **the lower
of the server's ceiling and their own clearance**. Statistics are public and need only a valid
token. The server publishes OAuth protected-resource metadata, so MCP clients that support OAuth
discover where to get a token; requests without one get `401` with a pointer to it.

**Tokens issued by the server** (a team server or a pilot):

```bash
evidence-mcp token create --name alice --clearance public     --tokens-file tokens.json
evidence-mcp token create --name bob   --clearance internal   --tokens-file tokens.json
evidence-mcp serve --transport streamable-http --auth tokens --tokens-file tokens.json
```

Tokens are shown once and stored only as SHA-256 hashes; `token revoke --name alice` removes one.

**Microsoft Entra ID** (an organisation): the server validates access tokens issued for its API
(signature against the tenant's published keys, issuer, audience, expiry, the `Evidence.Read`
scope) and reads the clearance from **app roles** assigned in Entra (`Evidence.Public`,
`Evidence.Internal`, `Evidence.Restricted`, highest wins). Who may see what is then managed where
the organisation already manages access: by assigning users or groups to roles.

```bash
export EVIDENCE_MCP_ENTRA_TENANT_ID=<tenant id>
export EVIDENCE_MCP_ENTRA_AUDIENCE=api://policy-evidence
evidence-mcp serve --transport streamable-http --host 0.0.0.0 --auth entra \
    --public-url https://evidence.example.org/mcp --allowed-host evidence.example.org
```

The app registration (exposed API, scope, app roles, assignment) is described step by step in
[docs/entra-id.md](entra-id.md).

Serving on a network address without authentication is refused, unless
`--allow-unauthenticated` states that a private network is the boundary (as inside the platform's
container network, where only the agents service can reach the server). Every document search
logs the caller and the ceiling applied, never the query text.

## Tracing

Set `OTEL_EXPORTER_OTLP_ENDPOINT` (Jaeger, Grafana Tempo, an OpenTelemetry Collector) and install
the `tracing` extra (in the container image). The MCP SDK opens a `tools/call <tool>` span for
every call and continues the caller's trace from the request's `_meta`, so an agent's tool call
and the server's work appear in one trace. The server adds the access decision to the span:
the ceiling applied for this caller, the server's ceiling, the number of passages, the search
mode and the most sensitive classification returned. **The query and the passages are never put
on a span.** Without an endpoint, tracing is off.
