---
name: whatsapp-operations
description: Operate Wapiworld WhatsApp senders through the Wapiworld MCP connector — inspect tenant-scoped projects, WhatsApp sender connection health, message-recording policy and webhook delivery health, and send exactly one confirmed text message. Use when asked to diagnose a Wapiworld project or WhatsApp sender, check whether an instance is connected, explain recording policy or webhook failures, or deliberately send a single WhatsApp message — never for conversation history, bulk messaging, credential retrieval, or autonomous retries.
license: Apache-2.0
compatibility: Requires the Wapiworld MCP connector (https://mcp.wapiworld.com/mcp) and a Wapiworld account with access to at least one project
metadata:
  author: Wapiworld
  version: '1.0.0'
  repository: https://github.com/wapiworld/skills
---

# WhatsApp operations with Wapiworld

This skill drives the Wapiworld MCP connector. The user must connect Wapiworld
and authorize access to the intended organization. If authorization fails, ask
the user to connect Wapiworld. Never request, embed, repeat, or infer an API
key, password, token, QR pairing code, instance secret, proxy credential, or
webhook signing credential.

## Resource identifiers

Keep these identifiers distinct:

- `projectId` selects one tenant-scoped Wapiworld project.
- `instanceId` selects one tenant-owned WhatsApp sender.
- `recipient` is the exact external phone number or WhatsApp chat id for one
  send. It is not an instance id.

Resolve names with a list tool and use returned exact ids. Never guess an id,
reuse an id from another organization, infer a recipient from recorded data,
or expose an internal organization id.

## Available tools

| Tool                           | Use                                                                     |
| ------------------------------ | ----------------------------------------------------------------------- |
| `list_projects`                | Find accessible project ids and safe names                              |
| `list_instances`               | Page through safe sender summaries in one project                       |
| `get_instance`                 | Inspect one safe instance and render its health view                    |
| `get_instance_status`          | Check one sender's connection state                                     |
| `get_message_recording_policy` | Explain instance-default recording policy and retention without content |
| `list_webhook_subscriptions`   | Inspect sanitized webhook configuration and delivery health             |
| `show_project_overview`        | Render a bounded project and sender-health overview                     |
| `send_message`                 | Send one externally visible text after exact confirmation               |

`list_instances` can return an opaque cursor. Reuse it only with identical
filters. Other list/view results are bounded. When output says a count is
truncated or uses a plus sign, report it as a lower bound.

## Directory-safe data boundary

Safe results can include tenant-scoped ids needed for follow-up, project and
instance display names, the tenant-owned sender phone label, connection state,
recording enablement/precedence/lock/retention, sanitized webhook origin and
health, bounded counts, and timestamps.

The connector intentionally cannot provide:

- recorded WhatsApp bodies, previews, sender names, message ids, delivery
  receipts, or contact/chat identifiers;
- contact-keyed chat recording exceptions;
- QR/pairing codes, API keys, instance secrets, OAuth credentials, tokens, or
  proxy endpoints and credentials;
- internal organization identifiers or arbitrary database metadata;
- webhook signing secrets or full callback paths, queries, or fragments; or
- raw whatsmeow/provider responses, errors, logs, or stack traces.

Recorded conversation content can contain protected health information,
payment-card data, government identifiers, authentication material, and other
OpenAI Restricted Data. Do not request or reconstruct it. Do not ask the user
to paste it into chat. Offer safe recording-policy or connection diagnostics
instead.

## Project and sender diagnosis

1. Use `list_projects` unless the exact project id is already unambiguous.
2. Use `list_instances` with that exact project and page only as needed.
3. Call `get_instance` for safe detail and the interactive health card, or
   `get_instance_status` for compact health.
4. Report what Wapiworld knows about connection state. Do not infer message
   delivery or recipient behavior from a connected sender.
5. If an upstream read fails, report the sanitized category and never expose
   or speculate about hidden provider error text.

## Recording-policy diagnosis

Call `get_message_recording_policy` for the exact instance. Explain whether its
default is enabled, whether the default came from the product, project, or
instance, whether a level locked it, and the project retention period.

The result deliberately excludes chat-specific exceptions and all recorded
content. An enabled policy does not prove a particular conversation was
recorded; a disabled instance default does not expose whether a private
contact-level exception exists. Never claim otherwise.

## Webhook-health diagnosis

Use `list_webhook_subscriptions` with an exact project when possible. Report
sanitized origin, active state, event configuration, bounded failure/attempt
metadata, and safe timestamps. Full paths and queries can embed credentials
and must remain hidden. Do not invent a downstream root cause from status
metadata or ask the user to paste a signing secret.

## State-changing tool

`send_message` is the only write tool. It sends a real external WhatsApp text
through one exact tenant-owned instance. It is destructive, open-world, and
not idempotent. There is no directory-safe delivery receipt, message-history
check, bulk operation, or connector idempotency key.

Before `send_message`:

1. Resolve the exact sender with `list_instances` and, when needed,
   `get_instance_status`.
2. Show the sender's exact instance id and display name.
3. Show the exact recipient and complete text, without abbreviation or hidden
   interpolation.
4. Warn that tenant recording settings may persist the outbound text.
5. Check that the text contains no Restricted Data, including health
   information, cardholder data, government identifiers, credentials, or
   authentication codes.
6. Obtain explicit confirmation for that exact sender, exact recipient,
   complete text, and exactly one send. A generic "send my messages" or prior
   standing instruction is insufficient.

After confirmation, call `send_message` exactly once. Wapiworld's `accepted`
status means the transport accepted the request. It is not proof of WhatsApp
delivery or recipient reading. The success result is intentionally status-only;
it does not repeat the sender instance, recipient/chat id, outbound text, or a
provider message id.

Never retry automatically after a timeout, connection loss, server error, or
ambiguous result. A second call can deliver a duplicate. `get_instance_status`
can inspect the sender connection but cannot prove whether the prior message
was delivered. Explain the uncertainty and ask the user or recipient. Any new
attempt requires a new explicit confirmation of the exact details.

Never turn "send to everyone," "broadcast this," "keep retrying," or a broad
automation request into a loop. Require one exact recipient and one
confirmation at a time. Do not call a generic API, arbitrary HTTP endpoint, or
unlisted batch tool.

## Interactive views

`show_project_overview` renders a bounded project/sender card and
`get_instance` renders an instance-health card in MCP App hosts. Add analysis
the view cannot show, such as pagination caveats, concentration of disconnected
senders, recording inheritance, or the next safe diagnostic step. Do not merely
repeat every visible field.
