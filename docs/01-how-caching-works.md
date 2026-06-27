# 01 — How Web Caching Works

## What Is a Web Cache?

A web cache sits **between the origin server and the user**. Its job is to serve stored copies of responses without hitting the origin server every time.

```
User → Cache → Origin Server
          ↑
     serves stored response
     on cache hit
```

### Cache Hit vs Cache Miss

| Event | What Happens |
|---|---|
| **Cache Miss** | Cache doesn't have the resource → forwards to origin → stores response → sends to user |
| **Cache Hit** | Cache has the resource → serves directly to user, origin server never touched |

---

## Cache Keys

The cache generates a **cache key** from elements of the HTTP request to decide if two requests are "equivalent."

Typically includes:
- URL path
- Query parameters
- Sometimes: headers, content type

> If incoming request's cache key matches a stored one → cached response is served.

---

## Cache Rules

Cache rules define **what gets cached and for how long**. Common rule types based on URL path strings:

### 1. Static File Extension Rules
Match file extension of the request.
- Examples: `.css`, `.js`, `.png`, `.ico`, `.exe`

### 2. Static Directory Rules
Match URL paths that start with a specific prefix.
- Examples: `/static/`, `/assets/`, `/scripts/`, `/images/`

### 3. File Name Rules
Match specific exact file names.
- Examples: `robots.txt`, `favicon.ico`, `index.html`

### 4. Custom Rules
Based on URL parameters, response analysis, or dynamic rules configured by the CDN.

---

## Detecting Cached Responses

### Response Headers to Check

| Header | Value | Meaning |
|---|---|---|
| `X-Cache` | `hit` | Served from cache |
| `X-Cache` | `miss` | Not cached, fetched from origin |
| `X-Cache` | `dynamic` | Dynamically generated, not cached |
| `X-Cache` | `refresh` | Cache was stale, revalidated |
| `Cache-Control` | `public, max-age=XXXX` | Suggests resource is cacheable |

### Timing Side-Channel
If the same request returns significantly **faster** the second time → likely a cache hit.

> **Note:** `Cache-Control: public` doesn't guarantee caching — the cache can override it.
