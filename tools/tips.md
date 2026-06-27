# Burp Suite Tips for WCD Testing

## Setup

- Use **Burp Repeater** for manual testing — faster iteration than browser
- Use **Burp Intruder** for delimiter fuzzing
- Install **Web Cache Deception Scanner BApp** from BApp Store

---

## Detecting Cache Hits in Repeater

1. Send request once → note `X-Cache` header and response time
2. Send same request again → check for `X-Cache: hit` or faster response time
3. If response time drops significantly on 2nd request → likely cached

---

## Intruder Config for Delimiter Fuzzing

```
Target:  GET /profile§§wcd.css
Payload: delimiter-list.txt
```

1. Highlight the character position between path and `wcd.css`
2. Add payload marker `§§`
3. Go to Payloads tab → paste delimiter-list.txt contents
4. **Payload Encoding → uncheck "URL-encode these characters"**
5. Run attack
6. Sort by response length or status code
7. Manually verify interesting responses in Repeater

---

## Confirming a Finding

1. Send crafted URL in Repeater **with victim session cookie**
2. Confirm response body contains sensitive data
3. Confirm `X-Cache: hit` on 2nd request (or faster time)
4. Send same request **without session cookie** — if you still get the data, it's confirmed

---

## HTTP History Filter for Static Directories

Proxy > HTTP History:
- Filter by MIME type: `Script`, `CSS`, `Images`
- Filter by status: `2xx`
- Look for `X-Cache: hit` in responses
- Note directory prefixes for normalization testing

---

## Scanner

Run **Burp Scanner** on target with audit checks enabled:
- It automatically detects WCD via path mapping discrepancies
- Use active scan on authenticated endpoints

---

## Common Pitfalls

| Pitfall | Fix |
|---|---|
| Testing in browser | Use Burp Repeater — browser may redirect or invalidate session |
| Burp encoding delimiters | Disable URL encoding in Intruder Payload Encoding |
| Cache already warm | Add random cache-buster to test fresh: `?cb=<random>` — but note this changes the cache key |
| CDN stripping cookies | Some CDNs strip `Cookie` from cache key — check if response varies |
| Short TTL | Work quickly after victim visit; cache may expire |
