# 04 — Delimiter Discrepancies

## What Are Delimiters?

Delimiters mark boundaries between parts of a URL. Standard ones:
- `?` — separates path from query string
- `#` — fragment identifier
- `/` — path separator

But the URI RFC is permissive, so different frameworks use additional characters as delimiters.

---

## The Discrepancy

If the **origin server** treats a character as a delimiter but the **cache doesn't**, an attacker can append a static extension that only the cache sees.

### Example: Java Spring `;`

| Parser | Sees `/profile;foo.css` as... |
|---|---|
| **Origin (Spring)** | `;` is a matrix variable delimiter → path is `/profile` |
| **Cache (non-Spring)** | `;` is part of the path → full path is `/profile;foo.css` → matches `.css` rule |

### Example: Ruby on Rails `.`

| Request | Origin Behavior |
|---|---|
| `/profile` | Returns HTML profile page |
| `/profile.css` | CSS formatter doesn't exist → returns error |
| `/profile.ico` | `.ico` not recognized → falls back to HTML formatter → returns profile data |

If cache has a rule for `.ico` → profile data gets cached.

### Example: OpenLiteSpeed `%00`

| Parser | Sees `/profile%00foo.js` as... |
|---|---|
| **Origin (OpenLiteSpeed)** | `%00` (null byte) is a delimiter → path is `/profile` |
| **Cache (Akamai/Fastly)** | Doesn't decode `%00` → full path is `/profile%00foo.js` → matches `.js` rule |

---

## How to Test

### Step 1 — Find Origin Delimiters

1. Add arbitrary string to target URL:
   ```
   /settings/users/list  →  /settings/users/listaaa
   ```
   Save this response as your **reference**.

2. Insert a candidate delimiter between original path and arbitrary string:
   ```
   /settings/users/list;aaa
   ```
   - Response matches **base** response → `;` IS a delimiter on origin ✅
   - Response matches **arbitrary string** response → `;` is NOT a delimiter

### Step 2 — Verify Cache Doesn't Use Same Delimiter

Add a static extension after the delimiter:
```
/settings/users/list;aaa.js
```
- Response is **cached** → cache doesn't treat `;` as delimiter ✅
- Cache has a `.js` cache rule ✅

### Step 3 — Build Exploit

```
/settings/users/list;wcd.js
```

| Parser | Interprets as |
|---|---|
| Cache | `/settings/users/list;wcd.js` → matches `.js` rule → stores response |
| Origin | `/settings/users/list` → returns dynamic data |

---

## Encoded Delimiter Variant

Some delimiters get URL-encoded by the browser before reaching the cache. In those cases, test the encoded version:

```
/profile%23wcd.css    ← encoded #
/profile%3fwcd.css    ← encoded ?
/profile%00wcd.css    ← encoded null
```

### How it works:
- Origin decodes `%23` → `#` → treats as delimiter → sees `/profile`
- Cache doesn't decode `%23` → sees full path `/profile%23wcd.css` → matches `.css` rule

Or in some CDNs:
- Cache applies rule on encoded path first, then decodes and forwards to origin
- Origin receives decoded path and returns dynamic content

---

## Important Notes

- Some characters (`{`, `}`, `<`, `>`, `#`) get URL-encoded by **browsers** before reaching the cache — can't be used directly
- Burp Intruder: **disable URL encoding** under Payload Encoding when fuzzing
- Delimiters are generally consistent within a server, so one working delimiter = many exploitable endpoints
- See `payloads/delimiter-list.txt` for full fuzzing list
