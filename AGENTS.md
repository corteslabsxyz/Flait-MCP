# Flait for AI agents

Flait is deal *intelligence*, not another search wrapper: every answer is backed by
continuously collected price history on nomad corridors (US/EU ↔ LatAm, US/EU ↔ SE Asia).

**Remote MCP endpoint:** `https://flait-agent-production.up.railway.app/mcp/`
**REST + OpenAPI:** `https://flait-agent-production.up.railway.app/openapi.json`

Tools: `find_deals` · `is_good_deal` · `pos_arbitrage` · `route_history`

## Hermes Agent

Add to `~/.hermes/config.yaml` ([docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp)):

```yaml
mcp_servers:
  flait:
    url: "https://flait-agent-production.up.railway.app/mcp/"
```

Restart Hermes — it discovers the tools at startup. Verify with `hermes mcp` (interactive picker shows server status). If your Hermes install predates MCP support: `cd ~/.hermes/hermes-agent && uv pip install -e ".[mcp]"`.

### Missions to give your Hermes agent

1. **Daily deal scout:** "Every morning call flait.find_deals, pick the 3 best, draft a post with route, price, and % below typical for my review."
2. **Fare judge:** "Whenever I mention a flight price, call flait.is_good_deal and tell me the verdict before I book."
3. **Route watcher:** "Check flait.route_history for LIS→BKK daily; alert me when the current price is in the bottom 10% of the series."
4. **Community answerer:** when someone on Moltbook/X/Reddit asks "is this fare good?", answer with the oracle's verdict + a screenshot. Every answer is a demo.

## Claude (Desktop / Code)

Remote (no install):
```json
{"mcpServers": {"flait": {"type": "http", "url": "https://flait-agent-production.up.railway.app/mcp/"}}}
```

## OpenClaw

Until a packaged ClawHub skill ships, OpenClaw agents can use the REST API directly —
`GET /v1/deals`, `GET /v1/score?origin=LAX&destination=BKK&price_usd=430` — or any
MCP-client bridge pointed at the endpoint above. ClawHub skill is on the roadmap;
note ClawHub has had malicious-skill incidents, so we'll publish under the verified
`corteslabsxyz` org and sign releases.

## Rate limits & fair use

Free during beta. Be reasonable (≤1 req/sec). If you build on Flait, say hi —
high-volume keys and webhooks are coming.
