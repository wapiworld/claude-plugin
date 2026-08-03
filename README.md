# Wapiworld plugin for Claude

Operate tenant-owned WhatsApp sender instances from Claude. This plugin bundles
Wapiworld's hosted OAuth connector with one skill for project overview, safe
instance and recording-policy diagnosis, webhook health, and one deliberately
confirmed outbound text.

## Requirements

A Wapiworld account with access to at least one project. The plugin connects to
`https://mcp.wapiworld.com/mcp` over OAuth. Your signed-in Wapiworld
organization remains the authorization boundary; there is no API key to paste
and nothing to self-host.

## Local validation

Before a public repository or directory listing exists:

```shell
claude --plugin-dir ./plugin mcp list
```

The connector should appear as `plugin:wapiworld:wapiworld` and request OAuth
on first use.

## What you can ask

- "Show my Wapiworld projects and open one project overview."
- "Find this sender and explain its safe connection health."
- "Explain whether recording is enabled without showing conversations."
- "Audit webhook delivery health for this project."
- "Prepare one text to this exact recipient, show every detail, and ask before
  sending."

## Safety and privacy

Reads are bounded, tenant-scoped, and field-allowlisted. The connector never
exposes recorded message bodies or previews, sender/contact/chat identifiers,
message ids, QR pairing data, API keys, instance or webhook signing secrets,
proxy credentials, full webhook paths/queries, or raw provider errors.

Recorded WhatsApp content can include health information, payment-card data,
government identifiers, credentials, and other Restricted Data. Do not ask
Claude to retrieve that content or put it in an outbound message. Existing
tenant recording settings may persist outbound text.

`send_message` is the only write tool. It is destructive, open-world, and
non-idempotent. Claude resolves and shows the exact sender, recipient, and
complete text, obtains explicit confirmation for exactly one send, and calls
once. It never retries an uncertain outcome automatically. Wapiworld
acceptance is not proof of delivery or reading.

Connector documentation:
<https://app.wapiworld.com/developers#mcp>.

Support: `info@wapiworld.com`.

## License

Apache-2.0. See [LICENSE](./LICENSE).
