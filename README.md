# Site Landing Page & Site Referrer → Cookies (GTM Recipe)

> Persist the user's site landing host, landing page path, and referral source into browser cookies using only GTM sandboxed Custom Templates. No Custom HTML tags. No new Content Security Policy SHA-256 hashes.

---

## Overview

This Google Tag Manager container recipe captures where a user landed on your site and what referred them there — and keeps that information alive across sessions for up to two years.

The data is written to cookies on the very first GTM event (Initialisation), before GA4 fires, using a sandboxed Custom Template that requires no changes to your Content Security Policy. Session-scoped cookies record the current visit's landing and referral context. Persistent cookies with a `_1` suffix record the user's **first ever** landing and referral — written once and never overwritten, kept fresh by a rolling expiry mechanism.

Both cookie sets are automatically forwarded to every GA4 hit via Shared Event Settings (as event-scoped custom parameters) and GA4 User Properties.

---

## Download

**[⬇ Download GTM Container JSON from Google Drive](https://drive.google.com/file/d/1gGGLwncgBRXL6LJ9etkZuCdYndIXUhot/view?usp=drivesdk)**

---

## Why This Recipe Exists

### The landing context problem

A user's landing page and referral source only exist in the browser at the moment of the first page load. Navigate to a second page and `document.referrer` changes. Open a new browser session and it is gone. Without a persistence layer, you can only attribute conversions to landing and referral context if the conversion happens in the same session as the landing — which is rare in any considered-purchase or B2B context.

### Why `utm_source` alone is not enough

Google's convention is that `utm_source` should identify the actual traffic source. In practice, many campaigns use it as a free-text campaign label: `utm_source=spring-promo`, `utm_source=sales-outreach`, `utm_source=email-footer`. These describe campaign intent, not origin. The browser's `document.referrer` — captured as the referral host cookie — reflects where the user actually navigated from, independent of any UTM tagging. It provides a ground-truth origin signal that complements (and sometimes corrects) the declared UTM source.

### Why no new CSP hashes are required

The traditional way to write cookies in GTM is a Custom HTML tag containing an inline `<script>` block. Every such script requires its SHA-256 hash in your `Content-Security-Policy: script-src` header. Every time the script changes — even a whitespace edit — the hash changes and must be redeployed, typically requiring a security team review cycle.

This recipe uses only GTM sandboxed Custom Templates. Templates execute inside GTM's own runtime using sandbox APIs (`setCookie`, `getUrl`, `getReferrerUrl`), which operate within the CSP allowance already granted to `googletagmanager.com`. No new hashes. No CSP changes. Ever.

---

## Cookies Written

### Session Cookies (current visit)

Expire when the browser closes. Refreshed at the start of each new browser session.

| Cookie Name | Content |
|---|---|
| `landHost` | Hostname of the first page landed on this session (e.g. `example.com`) |
| `landPath` | Page path of the first landing page this session (e.g. `/pricing`) |
| `referHost` | Hostname of the referring site at session start (e.g. `partner.example.org`) |
| `referPath` | Full referrer path at session start (URI-decoded) |

### Persistent Cookies (first-touch, user-level)

Expire 730 days from first write (rolling — extended on every visit). Written **once only**, on the user's first ever visit. Never overwritten.

| Cookie Name | Expiry | Content |
|---|---|---|
| `landHost_1` | 730 days (rolling) | Hostname of the user's first ever landing page |
| `landPath_1` | 730 days (rolling) | Page path of the user's first ever landing page |
| `referHost_1` | 730 days (rolling) | Hostname of the referring site on the user's first ever visit |
| `referPath_1` | 730 days (rolling) | Full referrer path on the user's first ever visit (URI-decoded) |

---

## Container Contents

### Folders

| Folder | Contents |
|---|---|
| `Analytics` | GA4 configuration tag, shared settings variables, environment/stream routing, client ID and timestamp utilities |
| `Process site landing & site referrer 2 cookies` | Two write tags (session and user/persistent) plus eight Cookie Variable variables |
| `Extend Cookie Life` | Cookie Rewriter tag and two supporting variables for rolling expiry |

### Tags

| Tag | Type | Trigger | Purpose |
|---|---|---|---|
| `Google Analytics Configuration` | `googtag` | Consent Initialisation | Standard GA4 config. Shared Event Settings forward all landing/referral parameters on every hit. |
| `Write site landing & site referrer 2 cookies user` | Custom Template | Initialisation — fires only when `landHost_1` AND `referHost_1` are both absent | Writes `landHost_1`, `landPath_1`, `referHost_1`, `referPath_1` as persistent cookies expiring 730 days. Fires exactly once in the user's lifetime. |
| `Write site landing & site referrer 2 cookies session` | Custom Template | Initialisation — fires only when `landHost` AND `referHost` are both absent | Writes `landHost`, `landPath`, `referHost`, `referPath` as session cookies. Fires once per new browser session. |
| `Extend Cookie Life Tag` | Custom Template (Cookie Rewriter) | DOM Ready — fires only when `_arrewr` sentinel is absent | Rewrites persistent cookies with a fresh 720-day expiry. Runs once per page load. |

### Triggers

| Trigger | Type | Condition | Purpose |
|---|---|---|---|
| `Write site landing & site referrer 2 cookies user` | Initialisation | `{{site Referral Host user}}` AND `{{site Landing Host user}}` both match `^(undefined\|null\|0\|false\|NaN\|)$` | Ensures the persistent write only fires when both cookies are absent — i.e. the user's first ever visit |
| `Write site landing & site referrer 2 cookies session` | Initialisation | `{{site Referral Host session}}` AND `{{site Landing Host session}}` both match `^(undefined\|null\|0\|false\|NaN\|)$` | Ensures the session write only fires at the start of each new session |
| `Extend Cookie Life Trigger` | DOM Ready | `{{Extend Cookie Life Already Ran Cookie Value}}` matches `^(undefined\|null\|0\|false\|NaN\|)$` | Fires Cookie Rewriter once per page load via sentinel guard |

### Cookie Variables (GTM First-Party Cookie type)

| Variable Name | Cookie Read | Decode URI | Track |
|---|---|---|---|
| `site Landing Host session` | `landHost` | No | Current session |
| `site Landing Page Path session` | `landPath` | Yes | Current session |
| `site Referral Host session` | `referHost` | No | Current session |
| `site Referral Page Path session` | `referPath` | Yes | Current session |
| `site Landing Host user` | `landHost_1` | No | First touch (persistent) |
| `site Landing Page Path user` | `landPath_1` | Yes | First touch (persistent) |
| `site Referral Host user` | `referHost_1` | No | First touch (persistent) |
| `site Referral Page Path user` | `referPath_1` | Yes | First touch (persistent) |

### Custom Templates

| Template | Author | Purpose |
|---|---|---|
| `Write site landing & site referrer 2 cookies` | drewspen | Reads landing host, landing path, referrer host, and referrer path and writes them as browser cookies. Configurable expiry, name suffix, root domain scoping, and URI decoding. GTM sandboxed runtime only — no CSP implications. |
| `Cookie Rewriter` | drewspen | Rewrites a list of cookies with a refreshed expiry date, converting static windows to rolling windows. |
| `Get Root Domain` | drewspen | Extracts the registrable root domain for cookie scoping across subdomains. |
| `If Else If — Advanced Lookup Table` | Sublimetrix | Coalesce and routing logic. |
| `Timestamp` | Sublimetrix | Unix timestamp reads from GA4 session and client cookies. |

---

## GA4 Integration

### Shared Event Settings (event-scoped custom parameters)

These parameters appear on every GA4 event hit automatically via the Google Tag Shared Event Settings variable.

| GA4 Event Parameter | GTM Variable | Track |
|---|---|---|
| `e_cur_landing_host` | `{{site Landing Host session}}` | Current session landing hostname |
| `e_cur_landing_path` | `{{site Landing Page Path session}}` | Current session landing path |
| `e_cur_referral_source` | `{{site Referral Host session}}` | Current session referral hostname |
| `e_1st_landing_host` | `{{site Landing Host user}}` | First-ever landing hostname |
| `e_1st_landing_path` | `{{site Landing Page Path user}}` | First-ever landing path |
| `e_1st_referral_source` | `{{site Referral Host user}}` | First-ever referral hostname |

### GA4 User Properties

These properties persist at the user level in GA4 and are available in audience definitions, Explorations, and BigQuery exports.

| GA4 User Property | GTM Variable | Track |
|---|---|---|
| `u_cur_landing_host` | `{{site Landing Host session}}` | Current session landing hostname |
| `u_cur_landing_path` | `{{site Landing Page Path session}}` | Current session landing path |
| `u_cur_referral_source` | `{{site Referral Page Path session}}` | Current session referral path |
| `u_1st_landing_host` | `{{site Landing Host user}}` | First-ever landing hostname |
| `u_1st_landing_path` | `{{site Landing Page Path user}}` | First-ever landing path |
| `u_1st_referral_source` | `{{site Referral Page Path user}}` | First-ever referral path |

---

## Architecture: How a Landing Becomes a Cookie Becomes a GA4 Parameter

```
User arrives at site (first ever visit)
        │
        ▼
GTM fires: Initialisation event
(earliest GTM event — before page_view, before GA4)
        │
        ├─► Trigger check: landHost_1 AND referHost_1 absent?
        │           YES → Write user tag fires
        │                 Writes landHost_1, landPath_1, referHost_1, referPath_1
        │                 (persistent, 730 days, _1 suffix)
        │                 ← THESE VALUES ARE NEVER OVERWRITTEN
        │
        └─► Trigger check: landHost AND referHost absent?
                    YES → Write session tag fires
                          Writes landHost, landPath, referHost, referPath
                          (session, expires on browser close)

GTM fires: DOM Ready
        │
        └─► Trigger check: _arrewr sentinel absent?
                    YES → Extend Cookie Life Tag fires
                          Rewrites _1 persistent cookies → expiry reset to now + 720 days
                          Sets _arrewr sentinel (prevents re-firing this page load)

Every GTM event (page_view, scroll, click, form_submit, etc.)
        │
        └─► Cookie Variable variables read current cookie values
            → Shared Event Settings delivers to GA4 as:
              e_cur_landing_host, e_cur_landing_path, e_cur_referral_source
              e_1st_landing_host, e_1st_landing_path, e_1st_referral_source
            → User Properties set on GA4:
              u_cur_*, u_1st_*

Days or weeks later: user returns directly (no UTM, no referrer)
        │
        ├─► Session cookies absent → session write tag fires with new session context
        ├─► Persistent _1 cookies still hold original first-visit values
        └─► Cookie Rewriter resets _1 expiry → rolling 720-day window
```

---

## Import Instructions

1. **Download** the JSON file from the [Google Drive link](https://drive.google.com/file/d/1gGGLwncgBRXL6LJ9etkZuCdYndIXUhot/view?usp=drivesdk).
2. In GTM, navigate to **Admin → Import Container**.
3. Upload `site-landing-and-referrer-2-cookies-recipe.json`.
4. Choose **Merge** — do not Overwrite, to preserve your existing tags.
5. Update `Measurement Stream ID Production` and `Measurement Stream ID Development` constant variables to your actual GA4 Measurement IDs.
6. Verify `{{Root Domain}}` resolves correctly for your site in GTM Preview mode.
7. In GA4, register the six event parameters as custom **Event-scoped** dimensions under **Admin → Custom definitions → Custom dimensions**:
   - `e_cur_landing_host`, `e_cur_landing_path`, `e_cur_referral_source`
   - `e_1st_landing_host`, `e_1st_landing_path`, `e_1st_referral_source`
8. Register the six User Properties as **User-scoped** custom dimensions:
   - `u_cur_landing_host`, `u_cur_landing_path`, `u_cur_referral_source`
   - `u_1st_landing_host`, `u_1st_landing_path`, `u_1st_referral_source`
9. Test in GTM Preview mode:
   - Open a page. Check the Initialisation event in Tag Assistant — confirm all eight cookie variables populate.
   - Navigate to a second page. Confirm landing cookies still show the **first** page, not the current page.
   - Open a new browser session. Confirm session cookies are empty on load (triggering a new write) and `_1` persistent cookies retain original values.

---

## Use Cases

- **First-touch CRM attribution** — populate hidden form fields from persistent cookies to pass `landPath_1` and `referHost_1` to your CRM on lead submission, without server-side infrastructure
- **Referral source ground-truth** — identify where traffic actually originated when `utm_source` contains campaign labels rather than actual sources
- **First landing page cohort analysis** — segment users in GA4 or BigQuery by `e_1st_landing_path` to understand how entry point correlates with conversion rate, session depth, and lifetime value
- **Multi-session journey mapping** — compare `e_cur_referral_source` against `e_1st_referral_source` on conversion events to identify mid-funnel re-engagement channels
- **UTM hygiene auditing** — surface mismatches between declared `utm_source` and actual `referHost` to find incorrectly tagged campaigns
- **Intent-based audience building** — create GA4 audiences based on `u_1st_landing_path` for remarketing to users who first landed on high-intent pages (e.g. `/pricing`, `/demo`)

---

## Cookie Consent Considerations

Writing persistent cookies that record landing and referral data for attribution purposes may require user consent under GDPR, CCPA, or equivalent regulations depending on your jurisdiction and intended use. Review with your legal team.

If you operate a consent-managed site, gate both Write tags behind a consent trigger that only fires after the user has accepted analytics or marketing cookies. The Initialisation trigger type can be combined with consent state conditions in GTM.

---

## Related Recipe

This recipe pairs with the [UTM & URL Query String → Cookies recipe](https://drive.google.com/file/d/1YOIJseTGI_XH5O-HPkHOEcbHK01bQCpm/view?usp=drivesdk), which persists UTM parameters (`utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`) and platform click IDs using the same sandboxed template approach. Both recipes share the same Extend Cookie Life infrastructure and the same CSP-transparent architecture.

---

## Credits

Sandboxed Custom Templates: **drewspen**  
Lookup table and timestamp templates: **Sublimetrix**
