# 08 — Prevention & Mitigations

## For Developers

### 1. Use `Cache-Control` Headers on Dynamic Resources

Every dynamic endpoint should return:
```http
Cache-Control: no-store, private
```

- `no-store` — prevents any caching
- `private` — tells CDN this response is user-specific

### 2. Don't Let CDN Rules Override `Cache-Control`

Configure your CDN to **respect** the origin's `Cache-Control` directives instead of applying blanket rules that override them.

### 3. Enable Cache Deception Armor (Cloudflare)

Cloudflare has a built-in protection that verifies the response's `Content-Type` matches the file extension in the URL.

- `/profile.css` that returns `Content-Type: text/html` → won't be cached
- Prevents most static extension attacks

Other CDNs have similar features — check your CDN's documentation.

### 4. Audit URL Parsing Consistency

Ensure no discrepancy between how the origin and cache parse:
- Path delimiters
- Encoded characters
- Dot-segments / path traversal sequences

---

## For Pentesters / Report Writing

When reporting a WCD vulnerability, include:

- **Endpoint affected:** e.g., `GET /api/user/profile`
- **Payload used:** e.g., `/api/user/profile;wcd.css`
- **Discrepancy type:** e.g., delimiter discrepancy — origin (Java Spring) treats `;` as matrix variable delimiter, cache does not
- **Cache rule triggered:** e.g., static extension rule for `.css`
- **Impact:** unauthenticated attacker can retrieve authenticated user's sensitive data from cache
- **Evidence:** Request/response showing `X-Cache: hit` on second fetch
- **Fix:** Add `Cache-Control: no-store, private` to the response; configure CDN not to override it

---

## Summary Checklist

```
[ ] All dynamic endpoints return Cache-Control: no-store, private
[ ] CDN configured to honor Cache-Control from origin
[ ] Cache Deception Armor (or equivalent) enabled
[ ] URL parsing is consistent between origin and cache
[ ] Regular audits with Burp Scanner / WCD Scanner BApp
```
