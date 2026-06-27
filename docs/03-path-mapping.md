# 03 — Path Mapping Discrepancies

## What Is Path Mapping?

Path mapping = how a URL path gets associated with a resource on the server.

### Traditional URL Mapping (Filesystem-based)
```
http://example.com/path/in/filesystem/resource.html
                   ↑ actual directory structure on disk
```

### REST-Style URL Mapping (Logical/Abstract)
```
http://example.com/path/resource/param1/param2
                              ↑ logical endpoint, not a file
```

---

## The Discrepancy

| Parser | Sees `/user/123/profile/wcd.css` as... |
|---|---|
| **Origin (REST-style)** | Request to `/user/123/profile` endpoint with `wcd.css` as irrelevant extra segment |
| **Cache (filesystem)** | Request for file `wcd.css` in directory `/user/123/profile/` → matches `.css` cache rule |

**Result:** Origin returns dynamic profile data → cache stores it as a CSS file.

---

## How to Test

### Step 1 — Test Origin Behavior
Add an arbitrary path segment to your target endpoint:
```
/api/orders/123  →  /api/orders/123/foo
```
If the response still returns the same order data → origin is using REST-style mapping and ignores the extra segment. ✅

### Step 2 — Test Cache Behavior
Add a static extension to the arbitrary segment:
```
/api/orders/123/foo  →  /api/orders/123/foo.js
```
If the response is now **cached** → the cache is interpreting the full path including `.js` and has a cache rule for that extension. ✅

---

## Crafting the Exploit

Combine both findings:
```
/api/orders/123/wcd.js
```

- Cache sees: file `wcd.js` in `/api/orders/123/` → stores it
- Origin sees: request to `/api/orders/123` endpoint → returns order data

Victim visits URL → sensitive data cached → attacker fetches it.

---

## Notes

- Try multiple extensions: `.css`, `.js`, `.ico`, `.png`, `.exe`
- This attack is **endpoint-specific** — the origin may abstract differently per endpoint
- Burp Scanner detects this automatically during audits
- Also available: Web Cache Deception Scanner BApp
