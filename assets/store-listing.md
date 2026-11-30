# GreenLight — App Store Listing Copy

Paste these fields directly into App Store Connect.

---

## Name
GreenLight

## Subtitle  (30 chars max — current: 29)
UK Driving Theory Test Prep

## Promotional Text  (170 chars max — can be updated any time without resubmission)
700+ official DVSA questions, AI-powered explanations, and a full mock test simulator — 100% free. The smartest way to pass your theory test first time.

## Keywords  (100 chars max, comma-separated, no spaces after commas)
driving theory,dvsa,theory test,mock test,learner driver,hazard awareness,uk driving,revision

## Description  (4000 chars max)

GreenLight is the smartest revision app for the UK driving theory test — built around the full official DVSA question bank with AI explanations that actually teach you why answers are right.

ADAPTIVE PRACTICE
GreenLight tracks your performance across all 14 DVSA categories and automatically shows you the questions you struggle with most. Your revision time goes exactly where it's needed.

AI EXPLANATIONS AFTER EVERY ANSWER
After you answer each question, GreenLight shows a plain-English explanation of why the correct answer is right — written by AI to be memorable, not just the official DVSA text copied and pasted. Whether you got it right or wrong, you'll know why, and it'll stick.

700+ OFFICIAL DVSA QUESTIONS ACROSS 14 CATEGORIES
Every topic the theory test covers:
• Alertness & Attitude
• Hazard Awareness
• Safety Margins
• Vehicle Handling & Safety
• Road and Traffic Signs
• Motorway Rules
• Vulnerable Road Users
• Documents, Accidents & Vehicle Loading
…and more

MOCK TEST SIMULATOR
Take a full 50-question mock test with a live 57-minute countdown — exactly like the real exam. You need 43 out of 50 to pass. GreenLight shows your score, time taken, and a category breakdown so you know precisely what to revise next.

WEAK SPOT TRACKER
Your Progress screen shows accuracy per category, highlights where you're below the pass threshold, and keeps your mock test history so you can see improvement over time.

FREE TO USE
Every feature is free — no subscription, no paywall, no ads.

---

GreenLight is not affiliated with or endorsed by the Driver and Vehicle Standards Agency (DVSA).

---

## Support URL
https://rishman-code.github.io/passmate/support.html

## Privacy Policy URL
`docs/privacy-policy.html` in this repo is the actual policy text. Enable GitHub Pages
for this repo (Settings → Pages → Source: `main` branch, `/docs` folder) and use the
resulting URL (e.g. `https://rishman-code.github.io/passmate/`) here.

---

## App Store Category
Primary:   Education
Secondary: Utilities

## Age Rating
4+ (no objectionable content)

## Price
Free. This release ships with RevenueCat unconfigured (see CLAUDE.md's
Paywall section) -- every feature is unlocked for everyone, no purchase
flow exists in this build. The monthly (£4.99) / yearly (£49.99)
subscription plan is fully built (src/lib/revenuecat.ts) but deliberately
turned off for now; re-enable it in a future version by restoring
EXPO_PUBLIC_REVENUECAT_IOS_KEY and setting up the matching App Store
Connect subscription group + RevenueCat entitlement (`greenlight_theory_test`)
at that time.

---

## Screenshot Order (upload in this order for best storytelling)
1. 01-home.png       — Dashboard with quick-start actions
2. 02-practice.png   — All 14 DVSA categories at a glance
3. 03-question.png   — Clean question screen with A/B/C/D options
4. 04-result.png     — Instant AI explanation after answering
5. 05-progress.png   — Category breakdown and weak spot tracking

Screenshot caption ideas (displayed below each screenshot in the App Store):
1. "Revise smarter, not longer"
2. "All 14 DVSA categories in one place"
3. "700+ official questions"
4. "AI explains every answer"
5. "Track exactly where you need work"
