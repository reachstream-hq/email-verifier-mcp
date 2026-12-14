# ReachStream Email Verifier MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-reachstream-hq-email-verifier-mcp-c65f7011/badge.svg)](https://www.tensorblock.co/mcp/servers/github-reachstream-hq-email-verifier-mcp-c65f7011)

Verify email addresses from Claude, ChatGPT or any MCP client. ReachStream Email Verifier is a hosted remote MCP server: connect the URL below, sign in with your ReachStream account, and ask your assistant to check one email or a list of up to 10,000. It can also re-check catch-all and risky results and settle them as Valid or Invalid in the same request.

```
https://emailverifier-mcp.reachstream.com/mcp
```

- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.1 with PKCE. Sign in with your ReachStream login (email and password, Google, Microsoft or LinkedIn). There is no API key to copy.
- **Hosted:** nothing to install or run. This repository holds documentation and registry metadata only; the server itself is operated by ReachStream.

[Product page](https://www.reachstream.com/email-verifier/mcp-connector/) · [Setup guide](https://www.reachstream.com/email-verifier/mcp-connector-documentation/) · [Pricing](https://www.reachstream.com/email-verifier/pricing/) · [REST API docs](https://emailverifier.reachstream.com/api/v1/redoc)

## Connect

### Claude (web, Desktop and mobile)

1. Open **Customize → Connectors** and search for **ReachStream Email Verifier**, then select **Connect**.
2. If it isn't listed for your plan or workspace, choose **Add custom connector** and paste `https://emailverifier-mcp.reachstream.com/mcp`.
3. Sign in with your ReachStream account when prompted. Once the connector shows **Connected**, it is also available in the Claude mobile app.

Listing: [claude.ai/directory/connectors/reachstream-email-verifier](https://claude.ai/directory/connectors/reachstream-email-verifier)

### Claude Code

```bash
claude mcp add --transport http reachstream-email-verifier https://emailverifier-mcp.reachstream.com/mcp
```

Then run `/mcp` inside Claude Code and sign in.

### ChatGPT

Open **Plugins**, search for **ReachStream**, and connect **ReachStream Email Verifier** (by ReachStream Inc.). Availability depends on your ChatGPT plan and workspace settings.

### Any other client that supports remote MCP servers

Add a remote (Streamable HTTP) server with the URL `https://emailverifier-mcp.reachstream.com/mcp`. The client opens the ReachStream sign-in page on first use.

## Try it

- "Verify jane@acme.com using ReachStream Email Verifier."
- "Check these three emails: jane@acme.com, john@acme.com, bad-address@example.com."
- "Verify these 50 leads and resolve the catch-alls."
- "What's the status of my last verification request?"

Verification runs in the background. The assistant submits the emails, gets a request ID, and checks back until every address has a final status.

## Tools

| Tool | What it does |
| --- | --- |
| `create_email_verification_request` | Submit up to 10,000 emails for standard verification. Returns a request ID with status `pending`. |
| `get_email_verification_request` | Get the status and results of one verification request. |
| `get_multiple_email_verification_requests` | Get up to 200 verification requests at once. |
| `create_verify_and_resolve_request` | Verify emails, then re-check every Catch-All, Risky and Risky-Valid result with the Catch-All Resolver. |
| `get_verify_and_resolve_request` | Get one Verify + Resolve request. Results stay empty until the whole request completes. |
| `get_multiple_verify_and_resolve_requests` | Get up to 100 Verify + Resolve requests at once. |

Checks cover syntax, domain, MX records, SMTP (RCPT TO) and mailbox response. No email is ever sent to the address being checked.

Verify + Resolve requests that need the resolver usually take about 3 to 3.5 hours. Agents should report that the request is running and check back later rather than poll in a loop.

## Results

| Status | Meaning | What to do |
| --- | --- | --- |
| Valid | The mailbox exists and can receive mail. | Send. |
| Catch-All | The domain accepts mail for any address, so this mailbox can't be confirmed on its own. | Use Verify + Resolve, or send with caution. |
| Risky-Valid | The mailbox appears to exist but has risk traits, such as a role address. | Send with caution. |
| Risky | Higher chance of a bounce or blocklist hit, such as disposable addresses. | Avoid, or resolve first. |
| Invalid | The mailbox doesn't exist, or the address is malformed or undeliverable. | Don't send. |
| Do Not Mail | A spam trap or otherwise unsafe address. | Never send. |
| Pending / Processing | Verification is still running. | Check again shortly. |

## Credits and limits

- 1 credit per verified email; 2 credits per unique email for Verify + Resolve.
- Duplicates aren't charged, and emails that fail to process (for example, a malformed address) aren't charged.
- Up to 10,000 emails per request.
- Free trial: 100 credits for 30 days, no credit card. Paid plans start at $15/month, or $9 pay-as-you-go for 1,000 credits. See [pricing](https://www.reachstream.com/email-verifier/pricing/).
- Requests are rate-limited per account by plan. For large lists, send fewer, larger batches.

## Troubleshooting

| You see | What to do |
| --- | --- |
| "No approval received" | Verifying uses credits, so the client asks you to approve the tool call. Send the request again and approve it; ad blockers or a background tab can hide the prompt. |
| Stuck on the sign-in screen | Restart the connection from your client's connector settings and sign in with the email your ReachStream account uses. |
| "Request limit reached" or "Plan expired" | Your account is out of credits or past its validity date. Check your balance on reachstream.com. |
| "Rate limit exceeded" | Wait under a minute and try again. |
| Result stays "pending" | Larger lists take longer. Ask the assistant to check again. |
| "Request not found" | The request ID belongs to a different ReachStream account. Confirm which account you're signed in with. |

## Security and privacy

- OAuth 2.1 with PKCE; the client never sees your ReachStream password.
- Verifications run under your own account, plan and credits.
- [Privacy policy](https://www.reachstream.com/privacy/) · [Terms of service](https://www.reachstream.com/terms-of-services/) · [Trust Center](https://trust.spokesly.com/)

## Support

Email support@reachstream.com or visit [help.reachstream.com](https://help.reachstream.com/).

## License

The documentation and metadata in this repository are released under the [MIT License](LICENSE). The ReachStream Email Verifier service is proprietary and governed by the [ReachStream Terms of Service](https://www.reachstream.com/terms-of-services/).
