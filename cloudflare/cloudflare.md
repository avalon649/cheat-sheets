## Cloudflare
##### Security Events, GraphQL Analytics API filters, WAF rule operators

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
| `_ilike` | pattern, ignores upper/lower case | | `"userAgent_ilike": "%bot%"` |
| `_has` | array contains value | | `"botDetectionTags_has": "<tag>"` |
| `_nothas` | array doesn't contain value | | `"botDetectionTags_nothas": "<tag>"` |
| `_hasall` | array contains all of list | | `"contentScanObjTypes_hasall": ["<type1>", "<type2>"]` |
| `_hasany` | array contains at least one of list | | `"contentScanObjTypes_hasany": ["<type1>", "<type2>"]` |
| `_isempty` | array is empty (`true` / `false`) | | `"wafRequestSignatureRefs_isempty": false` |

Which field type takes which operator (`firewallEventsAdaptive`):

| Field type | Operators |
|---|---|
| String | *(none)* `_neq` `_gt` `_geq` `_lt` `_leq` `_in` `_notin` `_like` `_notlike` `_ilike` |
| Number, date/time | *(none)* `_neq` `_gt` `_geq` `_lt` `_leq` `_in` `_notin` |
| Array | `_has` `_nothas` `_hasall` `_hasany` `_isempty` (no plain equals) |

- All keys in one `filter` = **AND**
- Either/or = `"OR": [ {...}, {...} ]` (also `"AND": [ ... ]` for nesting)

---

### All filter fields (`firewallEventsAdaptive`)

String unless marked **(n)** number, **(t)** date/time or **(a)** array. Some fields only have data (or are only available) on paid plans / add-ons.

**Time**

| Field | What |
|---|---|
| `datetime` (t) | exact event time |
| `date` (t) | day, e.g. `2026-12-08` |
| `datetimeMinute` / `datetimeFiveMinutes` / `datetimeFifteenMinutes` / `datetimeHour` (t) | event time rounded down |

**Visitor**

| Field | What |
|---|---|
| `clientIP` | IPv4 or IPv6 address |
| `clientIPClass` | `unknown` `clean` `badHost` `searchEngine` `allowlist` `greylist` `monitoringService` `securityScanner` `noRecord` `scan` `backupService` `mobilePlatform` `tor` |
| `clientAsn` | ASN number as a string, no `AS` prefix: `"1423"` |
| `clientASNDescription` | ASN name |
| `clientCountryName` | 2-letter country code: `"MT"` |
| `userAgent` | user agent |

**Request**

| Field | What |
|---|---|
| `clientRequestHTTPHost` | hostname |
| `clientRequestHTTPMethodName` | `GET`, `POST`, … |
| `clientRequestHTTPProtocol` | HTTP version |
| `clientRequestScheme` | `http` / `https` |
| `clientRequestPath` | path |
| `clientRequestQuery` | query string |
| `clientRefererScheme` / `clientRefererHost` / `clientRefererPath` / `clientRefererQuery` | parts of the referer URL |

**What Cloudflare did**

| Field | What |
|---|---|
| `action` | action taken (block, log, challenge, …) |
| `source` | security product that triggered (WAF custom rule, managed rule, rate limit, …) |
| `ruleId` / `rulesetId` | rule / ruleset that matched |
| `ref` | your own rule identifier (set via API) |
| `description` | rule description |
| `matchIndex` (n) | `0` = last matching rule, `1` = the one before, … |
| `rayName` | Ray ID |
| `originatorRayName` | Ray ID of the request that issued the challenge |
| `kind` | always `firewall` |

**Response / edge**

| Field | What |
|---|---|
| `edgeResponseStatus` (n) | status sent to the visitor |
| `originResponseStatus` (n) | status from your origin |
| `edgeColoName` | Cloudflare data center (airport code) |
| `sampleInterval` (n) | sampling interval |
| `zoneVersion` (n) | zone version |

**Bots / TLS fingerprint**

| Field | What |
|---|---|
| `botScore` (n) | bot score |
| `botScoreSrcName` | detection that produced the score |
| `botDetectionIds` (a) / `botDetectionTags` (a) | matched detections |
| `verifiedBotCategory` | category of verified bot |
| `jsDetectionPassed` | passed background JavaScript detection |
| `ja3Hash` / `ja4` | TLS fingerprints |

**WAF scores / detections**

| Field | What |
|---|---|
| `wafAttackScore` (n) / `wafAttackScoreClass` | overall attack score / class (low score = likely attack) |
| `wafSqliAttackScore` / `wafXssAttackScore` / `wafRceAttackScore` / `wafPathTraversalAttackScore` (n) | score per attack type |
| `wafRequestSignatureRefs` (a) / `wafRequestSignatureCategories` (a) | matched attack signatures |
| `leakedCredentialCheckResult` | `password_leaked` `username_and_password_leaked` `username_password_similar` `username_leaked` `clean` |
| `contentScanNumObj` / `contentScanNumMaliciousObj` (n) | uploaded objects / malicious ones |
| `contentScanHasFailed` (n) | `1` = not everything could be scanned |
| `contentScanObjResults` / `contentScanObjSizes` / `contentScanObjTypes` (a) | result / size / type per object |

**API Shield, fraud, AI**

| Field | What |
|---|---|
| `apiGatewayMatchedHost` / `apiGatewayMatchedEndpoint` | matched API host / endpoint |
| `fraudEventType` | `login` / `signup` |
| `fraudAttack` / `fraudEmailRisk` / `fraudUserId` | fraud detection results |
| `fraudDetectionIds` / `fraudDetectionTags` (a) | matched fraud detections |
| `firewallForAiInjectionScore` (n) | prompt injection score |
| `firewallForAiAnyPiiCategory` (n) | `1` = personal data found in prompt |
| `firewallForAiPiiCategories` / `firewallForAiUnsafeTopicCategories` (a) | categories found |
| `firewallForAiCustomTopicCategoriesScoresMin` (n) | lowest custom topic score, `100` = none |

Deprecated: `httpApplicationVersion`, `wafMlAttackScore`, `wafMlSqliAttackScore`, `wafMlXssAttackScore`.
Output only, can't be filtered on: `metadata`, `ja4Signals`, `firewallForAiCustomTopicCategories`.

**Which `action` / `source` values do I have?** Put this in place of the `firewallEventsAdaptive(...) { ... }` block in the query above, with the filter's type changed to `ZoneFirewallEventsAdaptiveGroupsFilter_InputObject`, and the `jq` path changed to `.firewallEventsAdaptiveGroups`:
```graphql
firewallEventsAdaptiveGroups(filter: $filter, limit: 100, orderBy: [count_DESC]) {
  count
  dimensions { action source }
}
```

Field list taken from the [schema docs](https://pages.johnspurlock.com/graphql-schema-docs/cloudflare.html#ZoneFirewallEventsAdaptiveFilter_InputObject) (unofficial copy of Cloudflare's schema), 2026-12-10. Operators: [Cloudflare docs](https://developers.cloudflare.com/analytics/graphql-api/features/filtering/).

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
- Not every field supports every operator (see the field type table above) — check `.errors`. Other datasets can differ.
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

---

### WAF rule expression operators

Different syntax from GraphQL: `<field> <operator> <value>`, used in custom rules, rate limiting rules, etc.

| Operator | Also | Works on | Example |
|---|---|---|---|
| `eq` | `==` | string, IP, number | `http.host eq "example.com"` |
| `ne` | `!=` | string, IP, number | `ip.src ne 203.0.113.7` |
| `lt` / `le` | `<` / `<=` | string, number | `cf.waf.score le 20` |
| `gt` / `ge` | `>` / `>=` | string, number | `http.response.code ge 400` (response rules) |
| `contains` | | string | `http.request.uri.path contains "/wp-"` |
| `wildcard` | | string, ignores case | `http.request.uri.path wildcard "/api/*"` |
| `strict wildcard` | | string, case-sensitive | `http.request.uri.path strict wildcard "/Admin/*"` |
| `matches` | `~` | string, regex (**Business/Enterprise**) | `http.request.uri.path matches "^/v[12]/"` |
| `in {...}` | | string, IP, number | `ip.src.country in {"MT" "IT"}` |
| `in $list` | | saved list | `ip.src in $my_list` |
| `starts_with()` | | string function | `starts_with(http.request.uri.path, "/api/")` |
| `ends_with()` | | string function | `ends_with(http.request.uri.path, ".php")` |

Combine, in order of precedence: `not` (`!`) → `and` (`&&`) → `xor` (`^^`) → `or` (`||`). Use `( )` to be explicit.

- Operators must be lowercase; list values are separated by **spaces**, not commas
- String matches are case-sensitive except `wildcard` → `lower(http.request.uri.path) contains "/wp-login.php"`
- `wildcard` must match the **whole** value; `contains` / `matches` can match part of it

Common fields: `ip.src`, `ip.src.asnum`, `ip.src.country`, `ip.src.continent`, `http.host`, `http.request.method`, `http.request.uri` (path + query), `http.request.uri.path`, `http.request.uri.query` (without `?`), `http.request.full_uri`, `http.request.headers`, `http.user_agent`, `http.referer`, `http.cookie`, `cf.client.bot`, `ssl`.
Full list: [Fields reference](https://developers.cloudflare.com/ruleset-engine/rules-language/fields/reference/)
