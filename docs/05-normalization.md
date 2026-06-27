# 05 — Normalization Discrepancies

## What Is Normalization?

Normalization converts different representations of a URL into a standardized format. This may include:
- Decoding percent-encoded characters (`%2f` → `/`)
- Resolving dot-segments (`..` and `.`)

**Problem:** Different parsers normalize differently.

---

## Two Exploitation Scenarios

### Scenario A — Origin Resolves, Cache Doesn't

Use a **static directory prefix** in the URL so the cache stores it, while the origin normalizes the path traversal and returns dynamic content.

**Payload structure:**
```
/<static-directory-prefix>/..%2f<dynamic-path>
```

**Example:**
```
/assets/..%2fprofile
```

| Parser | Sees |
|---|---|
| **Cache** | `/assets/..%2fprofile` → starts with `/assets` → stores response |
| **Origin** | Decodes `%2f` → `/`, resolves `..` → `/profile` → returns profile data |

---

### Scenario B — Cache Resolves, Origin Doesn't

More complex. Path traversal alone isn't enough — you also need a **delimiter** that the origin recognizes but the cache doesn't.

**Payload structure:**
```
/<dynamic-path><delimiter>%2f%2e%2e%2f<static-directory-prefix>
```

> Encode ALL characters in the path traversal sequence when exploiting cache normalization.

**Example:**
```
/profile;%2f%2e%2e%2fassets
```

| Parser | Sees |
|---|---|
| **Cache** | Resolves `%2f%2e%2e%2f` → `/assets` → stores response |
| **Origin** | `;` is a delimiter → truncates to `/profile` → returns profile data |

Without the delimiter, origin would see `/profile%2f%2e%2e%2fassets` and return an error.

---

## Detecting Normalization

### Testing the Origin Server

Use a non-cacheable method (e.g., `POST`) to avoid interference from cache:

```
/profile  →  /aaa/..%2fprofile
```

| Response | Meaning |
|---|---|
| Same as base | Origin decoded `%2f` and resolved `..` → normalized to `/profile` |
| Different (e.g. 404) | Origin didn't normalize — treated path literally |

> Start by encoding only the **second slash** in the dot-segment: `..%2f` not `%2e%2e%2f`  
> Some CDNs match the slash after the static directory prefix specifically.

### Testing the Cache Server

**Method 1 — Add traversal before the static path:**
```
/assets/js/stockCheck.js  →  /aaa/..%2fassets/js/stockCheck.js
```
- No longer cached → cache isn't normalizing. Confirms rule is based on `/assets` prefix.
- Still cached → cache may have normalized to `/assets/js/stockCheck.js`.

**Method 2 — Add traversal inside the static path:**
```
/assets/js/stockCheck.js  →  /assets/..%2fjs/stockCheck.js
```
- No longer cached → cache decoded `%2f` and resolved `..` → normalized to `/js/stockCheck.js` (no longer matches `/assets` prefix)
- Still cached → cache didn't normalize

**Confirming the cache rule:**  
Replace path after prefix with arbitrary string:
```
/assets/aaa
```
If still cached → confirms rule is based on the `/assets` prefix (not file extension).

---

## Encoding Tips

| What to Encode | Why |
|---|---|
| `/` → `%2f` | Prevent browser/cache from resolving traversal early |
| `.` → `%2e` | Full encoding: `%2e%2e%2f` = `../` |
| Try partial encoding too | `..%2f` vs `%2e%2e%2f` — different parsers react differently |

---

## Key Takeaway

| Scenario | Who Resolves | Payload Pattern |
|---|---|---|
| A | Origin only | `/static/..%2fdynamic-endpoint` |
| B | Cache only | `/dynamic-endpoint;%2f%2e%2e%2fstatic` |
