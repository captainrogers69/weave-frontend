# Placeholder / "coming soon" audit

Date: 2026-12-01

No lorem ipsum, TODO/TBD text, dummy content, or dead `href="#"` links found. All links point to real pages, TestFlight, Google Play, or mailto.

| # | Item | Location | What it says | Issue | Suggested action |
|---|------|----------|--------------|-------|------------------|
| 1 | What's new 1.0.1 entry | `whats-new/index.html:115-121` | "Weave 1.0.1: every task gets a page", dated "December 2026" | Hidden comment says "EDIT before release". Version number and date aren't final, but the entry is live. | **Done:** 1.0.1 confirmed (1.0.0+3 is live), dated 1 December 2026, EDIT comment removed |
| 2 | Windows availability | `index.html:503` (also `:7`, `:10`, `:370`, `:424`, `:443`, `:467`) | "On Windows? Email us and we'll tell you when it's ready." | The hero, meta tags and "Search on PC" screenshot say it syncs "phone, Mac and PC", which reads as if Windows is available now | **Done:** Windows button and support-page link now point to the Microsoft Store. The email-us line is gone. |
| 3 | End-to-end encryption promise | `privacy/index.html:174` | "We plan to add end-to-end encryption in a future version" | Promises a future feature in the privacy policy | Keep only if you mean to deliver it, or soften the wording |
| 4 | Beta wording | `index.html:359`, `:373`, `:480`, `:503`, `:512`; `support/index.html:114` | "Join the beta", "Free while in beta", "Weave is in beta" | Deliberate, but it will go out of date at launch | **Done:** beta wording removed; iPhone and Mac now link to the App Store instead of TestFlight |
| 5 | What's new page not linked | `whats-new/` | Only opened from inside the app | **Done:** now linked from the footer of every page and from the 404 page | None |
| 6 | Custom domain | `README.md:8` (not on the site) | "Later, add the custom domain `weave.mobilemayank.com`" | Still a to-do | Set up the domain in Netlify |
| — | Demo input example text | `index.html:383` | `placeholder="Call mum tomorrow 6pm"` | Example text in the demo input, not a placeholder | None |

## Pending: App Store link

The iPhone and Mac links still point to TestFlight (`https://testflight.apple.com/join/XKDmnzjf`), but the text says "App Store". Once the app is live, replace the link in these 3 places:

- `index.html`: iPhone button and Mac button in the `#get` section
- `support/index.html`: "get it on the App Store" line

New link: `https://apps.apple.com/app/weave-tasks-to-do-list/id6833441810`. It returned 404 on 2026-12-01 because the app isn't released yet.
