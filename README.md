# 🗂️ Web Cache Deception — Research Notes

> Personal research notes on Web Cache Deception (WCD) attacks, exploitation techniques, and bypass strategies.  
> Based on PortSwigger Web Security Academy content + hands-on lab work.

---

## 📁 Repo Structure

```
web-cache-deception-notes/
├── README.md                        ← You are here
├── docs/
│   ├── 01-how-caching-works.md      ← Cache fundamentals
│   ├── 02-attack-methodology.md     ← Step-by-step attack guide
│   ├── 03-path-mapping.md           ← Path mapping discrepancies
│   ├── 04-delimiter-discrepancies.md← Delimiter-based attacks
│   ├── 05-normalization.md          ← Normalization discrepancies
│   ├── 06-static-directory.md       ← Static directory cache rules
│   ├── 07-filename-rules.md         ← Filename-based cache rules
│   └── 08-prevention.md             ← Defenses & mitigations
├── payloads/
│   ├── delimiter-list.txt           ← All delimiter characters to fuzz
│   ├── static-extensions.txt        ← Static file extensions to try
│   └── wcd-payloads.md              ← Crafted payload examples
└── tools/
    └── tips.md                      ← Burp Suite tips for WCD testing
```

---

## ⚡ Quick Reference

| Technique | Payload Pattern | What to Look For |
|---|---|---|
| Path mapping | `/api/user/123/wcd.css` | Same response + cached |
| Delimiter (`;`) | `/profile;wcd.css` | Origin truncates, cache stores |
| Delimiter (`.`) | `/profile.ico` | Ruby on Rails ignores unknown ext |
| Encoded delimiter | `/profile%23wcd.css` | Origin decodes `#`, cache doesn't |
| Normalization (origin) | `/assets/..%2fprofile` | Origin resolves, cache doesn't |
| Normalization (cache) | `/profile;%2f%2e%2e%2fstatic` | Cache resolves, origin doesn't |
| Filename rule | `/profile%2f%2e%2e%2frobots.txt` | Cache normalizes to `robots.txt` |

---

## 🔗 Resources

- [PortSwigger WCD Academy](https://portswigger.net/web-security/web-cache-deception)
- [Web Cache Deception Scanner BApp](https://portswigger.net/bappstore)
- [Cloudflare Cache Deception Armor](https://developers.cloudflare.com/cache/about/cache-deception-armor/)
