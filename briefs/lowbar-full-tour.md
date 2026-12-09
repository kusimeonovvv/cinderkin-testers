# Full-App Exploratory QA Brief — Lowbar (quit vaping, all tabs)

Lowbar helps people vape less, a little each day. You are a new user who vapes and wants to cut down.
Test **every main screen** like that real user on your device. Report broken buttons, text clipping,
overlap with Android's status or navigation bar, confusing wording, or crashes.

Known and expected in this test build (do NOT report these):
- The paywall shows no prices or "prices unavailable": store payments are not connected in test builds.
- No widget appears by itself: the home-screen widget is added from the phone's launcher, not inside the app.

## Required Tour (do all steps within your budget)
1. **Welcome:** check the first screen is readable and the main button is not covered by the navigation bar, then start.
2. **Quiz:** answer every question honestly as a pod user (any answers are fine). On the price question, try typing a price once, then continue. Check every option is readable and nothing is cut off at large font.
3. **Results → Costs → How it works → What to expect → Your plan:** read each screen. Do the numbers make sense? Is anything confusing or scary?
4. **Paywall:** check "Restore" and the "continue free" option are visible, then continue free. Decline any one-time offer.
5. **Home / Today tab:** if a "morning heads-up" sheet appears, tap "Not now". Note the "puffs left today" number, tap the log-puff button 3 times, and check the number drops by 3.
6. **Visit the other tabs (1–2 screens each):**
   - **Plan:** check the daily plan is clear and fits the screen.
   - **Progress:** check charts / numbers are readable and nothing overlaps the bottom tab bar.
   - **SOS** (craving help): open it, read it, close it.
   - **Settings:** open each setting once (reminder time, "Share anonymous usage stats" switch, restore purchases). Do NOT tap "Delete all my data" until the very end; then try it and check the app returns to a clean start.
7. **Report:** list only real visual/functional issues (severe first) with exact screenshot numbers, plus your honest 1–10 score and one sentence: would you pay for this app, and why or why not?
