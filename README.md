# n8n-nodes-desk2app

[n8n](https://n8n.io) community node for [desk2app](https://desk2app.com): send **push notifications to your phone (iPhone or Android)** from any workflow, and pause a workflow until someone **approves with Face ID**.

![desk2app](https://desk2app.com/app/icon-180.png)

## Install

In n8n: **Settings → Community nodes → Install** and enter `n8n-nodes-desk2app`.

## Credentials

1. Install desk2app on your phone ([iPhone](https://apps.apple.com/app/desk2app/id6843775882) or [Android](https://play.google.com/store/apps/details?id=com.desk2app.app)).
2. In the [desk2app dashboard](https://desk2app.com/dashboard): **Add a system without a website** → **Create server key** → **Show pairing code**, and scan it with the app.
3. In n8n, create a **desk2app API** credential with that key.

## Operations

| Resource | Operation | What it does |
|---|---|---|
| Notification | Send | Push notification to everyone connected to the system (or one `User ID`). Optional link, priority, deduplication key. |
| Notification | Get | Delivery status of a notification. |
| Approval | Request | Ask for approval on the phone with Face ID or fingerprint (custom button labels). |
| Approval | Get | Read `status` (`pending`, `decided`, `expired`) and `decision` (`approve` or `reject`). |

### Wait for an approval

**Approval: Request** → **Wait** (30 s) → **Approval: Get** (`Approval ID` = `{{ $('desk2app').item.json.id }}`) → **IF** `status` is `pending`, loop back to Wait; otherwise continue when `decision` equals `approve`.

The node can also be used as a tool by n8n AI Agents (`usableAsTool`), so an agent can ask you for approval before it acts.

## Questions people ask

- [Approve an n8n workflow from your phone](https://desk2app.com/answers/n8n-approval-on-phone)
- [iPhone push from Zapier or Make](https://desk2app.com/answers/zapier-make-push-notification-iphone)
- [Stop an AI agent from sending email without approval](https://desk2app.com/answers/stop-ai-agent-sending-emails-without-approval)

## Links

[Guide](https://desk2app.com/integrations/n8n) · [Importable example workflow](https://github.com/desk2app/examples/tree/main/n8n) · [API quickstart](https://desk2app.com/docs/quickstart)

MIT License · Made by [DIGEO](https://digeo.nl), the Netherlands.
