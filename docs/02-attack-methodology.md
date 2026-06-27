# 02 — WCD Attack Methodology

## Core Concept

Trick the cache into storing a **dynamic response** (containing sensitive user data) by making the URL look like a static resource.

The victim visits a malicious URL → their dynamic response gets cached → attacker fetches the same URL → gets victim's data.

---

## Attack Flow

```
1. Find dynamic endpoint with sensitive data
         ↓
2. Identify cache/origin URL parsing discrepancy
         ↓
3. Craft malicious URL that:
   - Origin treats as dynamic (returns sensitive data)
   - Cache treats as static (stores the response)
         ↓
4. Send victim to that URL
         ↓
5. Fetch the cached response yourself
```

---

## Step 1 — Find Target Endpoints

Look for endpoints that:
- Return sensitive/personal data in the response body
- Support `GET`, `HEAD`, or `OPTIONS` (these are cached; `POST`/`PUT` generally aren't)
- Examples: `/profile`, `/api/user`, `/account/settings`, `/api/orders/123`

> Check Burp's HTTP history — sensitive data may not be visible in the rendered page but is in the raw response.

---

## Step 2 — Identify Discrepancies

Three main types of discrepancies to look for:

| Type | Description |
|---|---|
| **Path mapping** | Origin uses REST-style routing, cache uses filesystem-style |
| **Delimiter** | Origin treats a character as a delimiter, cache doesn't (or vice versa) |
| **Normalization** | Origin/cache differ on how they resolve `%2f`, `..`, encoded chars |

See individual docs for each type.

---

## Step 3 — Craft the Payload

General payload patterns:

```
# Path mapping
/api/user/123/wcd.css

# Delimiter
/profile;wcd.css
/profile%23wcd.css
/profile%00wcd.css

# Normalization (origin resolves)
/assets/..%2fprofile

# Normalization (cache resolves)
/profile;%2f%2e%2e%2fassets
```

---

## Step 4 — Verify Caching

After the victim visits, send the same request yourself (in Burp, not the browser):

```
GET /profile;wcd.css HTTP/1.1
Host: target.com
```

Check for `X-Cache: hit` or faster response time.

> **Don't test in browser** — some apps redirect unauthenticated users or invalidate sessions, which hides the vulnerability.

---

## Testing Tips

- Use **Burp Intruder** for fuzzing delimiters — disable URL encoding under Payload Encoding
- Use **Burp Repeater** to confirm cache hits
- Test a **range of extensions**: `.css`, `.js`, `.ico`, `.png`, `.exe`, `.txt`
- Each endpoint may have different abstraction rules — test them individually
