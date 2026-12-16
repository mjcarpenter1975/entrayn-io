# N-536: pricing section wording for the invite-only beta (17 Dec 2026)

Review evidence only. This folder isn't deployed: `vercel.json` builds only `*.html`, `brand/*`, `shots/*` and the root icons and images.

**What changed (`index.html` only), using Lane 3's exact text from `claude/entrayn-io-founding-wording-check-2026-12-17.md`, items 1 and 2:**
1. **Pricing note:**
   - before: "Prices in Australian dollars. 30-day free trial, no card needed. Pay yearly and get 2 months free. …"
   - after: "Prices in Australian dollars. Pay yearly and get 2 months free. …"
2. **The three plan buttons:**
   - before: "Start free trial" → `https://entrayn.app/signup?role=pt`, which shows "Beta places are full";
   - after: "Join the private beta" → `mailto:hello@entrayn.app?subject=Entrayn%20private%20beta`, the same link as the hero and the closing section. No sign-up form.

**Not changed (on purpose):** the Founding Coach line (item 3) goes up with or after the new Terms. The optional FAQ sentence (item 4) mentions Founding, so it waits too.

**Screenshots:** the `#pricing` section, before and after, at phone (390 px) and laptop (1280 px) width, taken in headless Chrome with the network off. Fonts fall back the same way in both, and nothing else on the page differs. The faint bar across the top is the page's sticky menu, caught by the section screenshot; it's the same before and after.

**Checked in the page itself (both widths):**
- all three coach buttons read "Join the private beta" and open `mailto:hello@entrayn.app?subject=Entrayn%20private%20beta`;
- the note no longer mentions a trial;
- no other "trial" or "signup" text remains anywhere in `index.html`.
