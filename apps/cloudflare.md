## Cloudflare
##### Security Events, GraphQL Analytics API filters

See also: [Cloudflare Tunnel](cloudflare-tunnels.md)

---

### Security Events in the dashboard

**Security → Events** (zone) — filters only take exact values:

- *Add filter* → field / operator / value, e.g. `IP` `equals` `203.0.113.7`
- No quotes around values, no `AS` prefix on ASNs (`1423`, not `AS1423`)
- **No wildcards** → you can't do "all IPv6" or "path contains …" here
- Quick drill-down: hover a value in **Top events by source** → **Filter** / **Exclude**
- Look up a blocked request: filter by its **Ray ID** (shown on Cloudflare's block page / in GitHub webhook deliveries)

For anything fancier → GraphQL API below.

---

### Query Security Events with the GraphQL API

Dataset = `firewallEventsAdaptive`. Token needs **Zone → Analytics → Read**.

```bash
export CF_API_TOKEN=...            # Analytics:Read
ZONE=<zone id>                     # dashboard → zone Overview → API → Zone ID

cat <<'EOF' | sed "s/__ZONE__/$ZONE/" | tr -d '\n' \
 | curl -s https://api.cloudflare.com/client/v4/graphql \
     -H "Authorization: Bearer $CF_API_TOKEN" \
     -H "Content-Type: application/json" --data @- \
 | jq '.data.viewer.zones[0].firewallEventsAdaptive, .errors'
{ "query": "query($zoneTag: string, $filter: FirewallEventsAdaptiveFilter_InputObject) {
    viewer { zones(filter: {zoneTag: $zoneTag}) {
      firewallEventsAdaptive(filter: $filter, limit: 100, orderBy: [datetime_DESC]) {
        datetime action source ruleId clientIP clientAsn clientCountryName
        clientRequestHTTPHost clientRequestPath clientRequestQuery userAgent rayName
      } } } }",
  "variables": {
    "zoneTag": "__ZONE__",
    "filter": {
      "datetime_geq": "2026-12-08T00:00:00Z",
      "datetime_leq": "2026-12-08T23:59:59Z"
    }
  }
}
EOF
```

`.errors` is printed too — if an operator isn't supported for a field, the error lists the allowed ones.

---

### Filter operators (suffix on the field name)

| Suffix | Means | Symbol | Example |
|---|---|---|---|
| *(none)* | equals | `=` | `"clientCountryName": "MT"` |
| `_neq` | not equal | `≠` | `"clientRequestPath_neq": "/"` |
| `_gt` | greater than | `>` | `"edgeResponseStatus_gt": 399` |
| `_geq` | greater or equal | `≥` | `"datetime_geq": "2026-12-08T00:00:00Z"` |
| `_lt` | less than | `<` | `"edgeResponseStatus_lt": 400` |
| `_leq` | less or equal | `≤` | `"datetime_leq": "2026-12-08T23:59:59Z"` |
| `_in` | in list | `∈` | `"clientCountryName_in": ["MT", "IT"]` |
| `_notin` | not in list | `∉` | `"clientRequestPath_notin": ["/", "/robots.txt"]` |
| `_like` | pattern (`%` = any text) | | `"clientIP_like": "%:%"` |
| `_notlike` | doesn't match pattern | | `"clientRequestPath_notlike": "/api/%"` |

- All keys in one `filter` = **AND**
- Either/or = `"OR": [ {...}, {...} ]` (also `"AND": [ ... ]` for nesting)

---

### Ready-made filters (drop into `"filter": { ... }`)

**IPv6 only** (only IPv6 addresses contain `:`):
```json
"clientIP_like": "%:%"
```

**IPv4 only:**
```json
"clientIP_notlike": "%:%"
```

**Path is not `/` AND there is a query string:**
```json
"clientRequestPath_neq": "/",
"clientRequestQuery_neq": ""
```

**Path is not `/` OR there is a query string:**
```json
"OR": [ {"clientRequestPath_neq": "/"}, {"clientRequestQuery_neq": ""} ]
```

**Combined — IPv6, not root, with query string, whole day:**
```json
"filter": {
  "datetime_geq": "2026-12-08T00:00:00Z",
  "datetime_leq": "2026-12-08T23:59:59Z",
  "clientIP_like": "%:%",
  "clientRequestPath_neq": "/",
  "clientRequestQuery_neq": ""
}
```

**One hostname only:**
```json
"clientRequestHTTPHost": "dockhand-hook.kore-link.net"
```

**Exclude a prefix / several paths:**
```json
"clientRequestPath_notlike": "/api/%"
"clientRequestPath_notin": ["/", "/favicon.ico", "/robots.txt"]
```

Notes:
- `clientRequestQuery` likely includes the leading `?` (e.g. `?id=1`); "no query string" = `""`. Check raw output once if results look off.
- `_like` / `_neq` / `_notin` / `_notlike` are standard GraphQL Analytics operators, but not every field supports every operator — check `.errors`.
- Fallback if a filter isn't accepted: pull without it and filter locally:
  ```bash
  ... | jq '.data.viewer.zones[0].firewallEventsAdaptive[] | select(.clientIP | contains(":"))'
  ```

---

### Alternative: catch IPv6 with a WAF custom rule

Expression matching IPv6 sources:
```
(ip.src in {::/0})
```
or
```
(not ip.src in {0.0.0.0/0})
```
Action **Log** (paid plans) or **Managed Challenge** → hits show in Security Events under that rule (filter by **Rule ID** in the dashboard).
