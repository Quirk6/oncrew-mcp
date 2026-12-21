# OnCrew AI Receptionist MCP Server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-quirk6-oncrew-mcp-70ccc061/badge.svg)](https://www.tensorblock.co/mcp/servers/github-quirk6-oncrew-mcp-70ccc061)


Official remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for **[OnCrew](https://oncrew.ai)** — 24/7 AI receptionist, emergency triage, and call-answering platform built for US home-service contractors (HVAC, plumbing, electrical, roofing, restoration, garage door, and appliance repair).

- **Transport:** Streamable HTTP (`protocol_version: 2025-03-26`)
- **Live Endpoint:** `https://oncrew.ai/api/mcp`
- **Documentation:** [https://oncrew.ai/answering-service-integrations/mcp](https://oncrew.ai/answering-service-integrations/mcp)
- **Authentication:** Bearer API Key (`Authorization: Bearer oc_live_...` or `X-API-Key: oc_live_...`), generated in [OnCrew Settings -> API & MCP](https://oncrew.ai/settings#api-mcp)
- **Live Voice Demo:** Call `(213) 319-5075` or test any contractor website at [https://oncrew.ai/demo](https://oncrew.ai/demo)

## Tools (6 Live Production Tools)

| Tool | Description |
| :--- | :--- |
| `list_recent_calls` | List recent calls answered by your OnCrew AI receptionist with caller details, urgency, outcome, duration, and summary. |
| `get_roi_and_lsa_stats` | Return call volume, booked jobs, emergency captures, after-hours share, `$0` spam calls blocked, estimated recovered revenue, and Google Local Services Ads (LSA) dispute-eligible call count. |
| `get_lsa_dispute_packet` | Inspect or generate Google LSA dispute evidence packets for junk, wrong-service, out-of-area, or duplicate calls. |
| `update_business_hours_or_routing` | Update live receptionist business hours, after-hours answering, live transfer settings, Emergency Auto-Dispatch on-call ladder, or a technician's on-call status. Applies to the very next call. |
| `manage_faqs_and_knowledge` | List active FAQs and unanswered caller knowledge gaps, add a new FAQ entry, or answer an open knowledge gap so your receptionist uses it immediately on the next call. |
| `check_calendar_availability` | Check live open appointment slots across your connected calendar or FSM (Google Calendar, Outlook, Cal.com, Calendly, Universal `.ics` Bridge, Jobber, Housecall Pro, or ServiceTitan). |

## Quick Setup

### Claude Code

```bash
claude mcp add --transport http oncrew https://oncrew.ai/api/mcp \
  --header "Authorization: Bearer YOUR_OC_LIVE_API_KEY"
```

### Cursor / Windsurf / Claude Desktop (MCP JSON Config)

```json
{
  "mcpServers": {
    "oncrew": {
      "url": "https://oncrew.ai/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_OC_LIVE_API_KEY"
      }
    }
  }
}
```

### Verify Server Metadata (No Auth Required)

```bash
curl -s https://oncrew.ai/api/mcp | jq .
```

## Example Prompts

- *"Show me all urgent plumbing calls answered after 6 PM yesterday and whether any had unanswered FAQ questions."*
- *"Pull our Google LSA dispute evidence packets for wrong-service and out-of-area calls this week."*
- *"Mark Carlos off-call tonight and switch after-hours routing to Dave until 7 AM."*
- *"Check tomorrow's open appointment slots on our connected calendar."*

## Open Datasets & Related Resources

- [101-Vendor Answering Service Pricing Index (CC-BY-4.0)](https://oncrew.ai/answering-service-pricing-index) ([JSON API](https://oncrew.ai/api/pricing-index.json))
- [US Contractor Phone Coverage Benchmark (7,749 websites)](https://github.com/Quirk6/contractor-phone-coverage-benchmark-2026)
- [US Call Forwarding Codes Reference](https://github.com/Quirk6/us-call-forwarding-codes)

## Security & Support

- API keys are scoped per company account and can be rotated or revoked anytime in [OnCrew Settings](https://oncrew.ai/settings#api-mcp).
- All MCP traffic runs over HTTPS/TLS with Bearer token authentication.
- Support: `abe@oncrew.ai` · Docs: [https://oncrew.ai/answering-service-integrations/mcp](https://oncrew.ai/answering-service-integrations/mcp)

## License

This documentation and configuration repository is licensed under the [MIT License](./LICENSE). The hosted OnCrew MCP service at `https://oncrew.ai/api/mcp` is operated by OnCrew.
