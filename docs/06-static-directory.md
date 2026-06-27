# 06 — Static Directory Cache Rules

## Overview

Web servers commonly serve static resources from dedicated directories. CDNs cache these directories aggressively.

Common static directory prefixes:
```
/static/
/assets/
/scripts/
/images/
/js/
/css/
/public/
/media/
/files/
/resources/
```

---

## Vulnerability

If there's a **normalization discrepancy**, a path traversal payload can make the cache think the request is for the static directory while the origin serves dynamic content.

---

## Finding Cached Static Directories (Recon)

In **Burp > Proxy > HTTP History:**
1. Filter: show only 2xx responses with MIME types `script`, `image`, `css`
2. Look for responses with `X-Cache: hit` or caching headers
3. Note the directory prefixes being cached

---

## Testing

### Scenario A — Origin normalizes, cache doesn't

```
/assets/..%2fprofile
```
- Cache: `/assets/..%2fprofile` → prefix matches `/assets` → cached ✅
- Origin: resolves to `/profile` → returns profile data ✅

### Scenario B — Cache normalizes, origin doesn't

Need a delimiter too:
```
/profile;%2f%2e%2e%2fassets
```
- Cache: resolves to `/assets` → cached ✅
- Origin: `;` truncates → returns profile data ✅

---

## Confirming the Cache Rule

After finding a cached response, confirm it's the **directory prefix** triggering the rule (not extension):

```
GET /assets/randomstring123 HTTP/1.1
```
If response is cached → rule is definitely prefix-based.

---

## Notes

- Path traversal basics are a prerequisite — review `../` traversal if needed
- Always try encoded variants: `%2f`, `%2e%2e`, `%2e%2e%2f`
- First encode only second slash (`..%2f`) before full encoding (`%2e%2e%2f`)
- Some CDNs specifically check the slash after the prefix — behavior varies
