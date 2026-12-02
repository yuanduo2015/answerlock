# AnswerLock 答题解锁

An answer-to-unlock parental control app for Android — kids solve study questions to earn screen time. Turn "how long can I play" into "learn first, then play for a while."

English | [简体中文](./README.md)

## Download

| File | Description |
| --- | --- |
| [answerlock_v0.6.14_mobile.apk](./answerlock_v0.6.14_mobile.apk) | Phone / tablet build (Android, arm64 + v7a + x86_64, ~24.4 MB) |
| [answerlock_v0.6.14_tv.apk](./answerlock_v0.6.14_tv.apk) | Android TV build (all ABIs, ~24.1 MB) |
| [答题解锁_v0.6.14_使用说明书.html](https://github.com/yuanduo2015/answerlock/blob/master/答题解锁_v0.6.14_使用说明书.html) | Full user manual (Chinese, opens offline, printable to PDF; use this GitHub link if Gitee blocks it) |
| [答题锁_家长版产品说明.html](./答题锁_家长版产品说明.html) | One-page product intro for parents (Chinese, easy to read and share) |

- Current version: **v0.6.14** (2026-12-02, key changes across rounds: pro question bank expansion — adds 2500+ questions (math programmatically generated, English word lists, Chinese idioms, science/humanities knowledge points); primary English banks filled to 150/book, all other banks to 200/book, merged total 16000+; everything else identical to v0.6.13. v0.6.13: disclaimer & UX adjustments — disclaimer adds a liability clause (family conflicts/accidents are the parent's responsibility); wrong-answer cooldown defaults to 3s; Huawei builds now show the WeCom support QR code; quiz page: continue button moved above the main button, unlock banner on one row. v0.6.12: free typing levels adjustment — the free tier now opens the first 5 levels of each typing book (was 10), pro unlimited, everything else identical to v0.6.11. v0.6.11: customer service upgrade — support entry moves to a WeCom (Enterprise WeChat) "contact me" QR code shown directly in the upgrade/invite dialogs (long-lived, members re-bindable from the admin console); features and question banks identical to v0.6.10. v0.6.10: free-tier benefits update — daily blocks 10 → 20; typing practice opens the first 10 levels of each book for free, level 11+ requires pro; safety classroom 2,561 questions re-graded into basic/medium/challenge; free version locks quiz difficulty to basic, defaulting to basic in setup wizard and study-content page, medium/challenge for pro. v0.6.9: question bank expansion — pro version adds 3000+ questions across all subjects (math/Chinese/English expanded heavily, plus physics/chemistry/biology/history/geography/politics), total ≈13,480 questions; answer feedback simplified to two modes: voice-only (default) or sfx-only, old settings migrate automatically; sfx list trimmed (removed "magic harp" correct sfx and "wind chime down" wrong sfx); adult/elder grades now offer only the Safety subject, college defaults to English+Safety, primary-to-senior defaults to all subjects; safety classroom removes two sensitive categories. v0.6.8: Huawei AppGallery adaptation — builds installed from Huawei AppGallery hide the in-app "Version Upgrade" entry automatically (the store forbids guiding users to external downloads; updates go through the app store), all other channels (Pgyer/GitHub) behave exactly as before; v0.6.7: TV earn-minutes fix — when the question pool runs out mid-session, the empty state offers "Finish & Unlock" first so earned minutes are never taken away (aligned with the mobile-side fix); v0.6.6: the custom-questions page renamed "自定义错题 / Custom Wrong-Questions" to match its home-sheet entry with no "upload" wording left, parent home animation initialization hardened. v0.6.5: parent home consolidation — "Rules & Theme" merged into one card (summary rows plus theme/font switching together), custom questions folded into the "Records & Custom Wrong-Questions" sheet (4 entries), "Change Password" moved inside the "Blocked Apps" card, duplicate bottom buttons removed; rules page clarifies overnight rest windows (end earlier than start = crosses into next day) and warns when a directly-typed value is clamped; rest-time lock screen shows a visible "Parent Login" button; home rules summary adds the wrong-answer-penalty row; forgot-PIN security question has brute-force protection (5 wrong tries then a 60s wait); fixed TV change-PIN / security-question / forgot-PIN-reset pages with unresponsive remote keys; quiz-page dead-end exit, wrong answers after unlocking no longer revoke minutes; old-TV crash fix, universal TV keypad, parent-side "save & return"; guide dialog waits 6 seconds. Previous v0.6.3: earn-minutes-by-quizzing, safety-bank fixes, fallback interception, hardened PIN storage)
- Phone SHA256: `C652089AE643E2CD265EAECB0604D7DBFF85C4393D451B727D876B985592F73C`
- TV SHA256: `14F279C1C6D7797903BCBE153214D873EF1C0923921C466E35CB94C080B27C99`
- ⚠️ **Signing note**: v0.3.65+ is signed with the official key. When upgrading from v0.3.63/0.3.64, please uninstall the old version first (uninstalling clears local answers and settings); v0.3.65 and later upgrade over the top as usual.

## Quick start

1. **Install** — download the APK on the phone and open it (allow "install unknown apps" when prompted).
2. **5-minute setup** — set a 6-digit parent PIN, pick grade / subjects / difficulty, then enable Accessibility, Device Admin and other permissions until every indicator turns green.
3. **Start supervision** — choose the entertainment apps to limit, tap "开始答题" (Start Quizzing), and return to the home screen. When your child opens a restricted app, they will be asked to answer questions before the app unlocks.

Note: the app interface and manual are currently Chinese-only; the steps above cover the essentials.

## Highlights

- **Pro question bank expansion (v0.6.14)** — adds 2500+ questions; primary English banks 3→150/book, all other banks 200/book, merged total 16000+; zero duplicates/clashes/bad answers
- **Disclaimer & UX adjustments (v0.6.13)** — disclaimer liability clause; wrong-answer cooldown defaults to 3s; Huawei builds show WeCom support QR (pricing still hidden); continue button above main button, unlock banner one row
- **Free typing levels adjustment (v0.6.12)** — free tier opens 5 levels per book (was 10); wall/badge/dialog all follow the single constant; pro unlimited
- **Customer service upgrade (v0.6.11)** — support entry upgraded to a WeCom contact QR code (long-lived, re-bindable without app updates); the personal WeChat ID is fully retired; TV flows direct users to scan on the phone
- **Free-tier benefits update (v0.6.10)** — daily blocks 10 → 20; typing level wall at 11+ per book (lock badge + upgrade dialog); safety bank fully re-graded (basic 1152 / medium 896 / challenge 513); free version enforces basic difficulty at the quiz-selector level
- **Question bank expansion & settings simplification (v0.6.9)** — pro bank adds 3000+ questions across all subjects (math generated programmatically for answer accuracy), total ≈13,480; default feedback is now voice-only with sfx-only as an option; adult/elder grades offer Safety only, college defaults English+Safety; safety classroom removes two sensitive categories
- **Huawei AppGallery adaptation (v0.6.8)** — builds installed from Huawei AppGallery hide the in-app "Version Upgrade" entry automatically; updates go through the app store (Huawei audit forbids guiding users to external downloads). Pgyer / GitHub and all other channels behave exactly as before
- **TV earn-minutes empty-state fix (v0.6.7)** — when the question pool runs out mid earn-minutes session, the empty state offers "Finish & Unlock" first to take away earned minutes (aligned with the mobile-side fix)
- **Custom wrong-questions page name unified (v0.6.6)** — the custom-questions page is renamed "自定义错题" to match its home-sheet entry; no "upload" wording remains — question data stays on device; parent home animation initialization hardened for extra stability
- **Old-TV crash fix & universal keypad (v0.6.4 rework)** — the instant crash on Android 5/6 TVs such as Xiaomi is fixed; all four PIN keypads (setup, change PIN, security question, forgot-PIN reset) use page-managed focus indexing independent of screen size, scaling or model — arrow keys highlight cell by cell without skipping, remote number keys type directly
- **Parent-side "save & return" (v0.6.4 rework)** — rules / study content / blocked apps / safety classroom all save to disk automatically when pressing back; on write failure the page stays with a retry hint instead of silently dropping changes
- **Per-subject question counts (v0.6.4)** — the study-content page shows the drawable question count on each subject chip (counted under the current difficulty, same pool as actual quizzing), making subject mix-and-match obvious at a glance
- **Earn minutes by quizzing, more answers more time (v0.6.3)** — after unlocking, tap "1 more question = 1 more minute" to keep quizzing in place: every extra correct answer adds 1 more minute (wrong answers don't count), shown live at the top of the quiz page; finish anytime and play exactly what was earned (TV: "1 more question = 1 more viewing minute")
- **Fallback interception & guard alerts (v0.6.3)** — when HarmonyOS occasionally pauses accessibility events and interception goes blind, the app detects it and starts a UsageStats-based fallback; the parent home adds a fifth guard item "Interception Fallback (Usage Access)" with per-brand setup guidance, a tappable yellow banner and a red alert when interception is stalled
- **English typing practice (v0.5.0 / v0.6.1, phone / tablet)** — card-based word typing: each level has 8 words, shown briefly (3 s by default, adjustable 1.5/3/5/8 s) then hidden, and the child types them on the built-in on-screen keyboard with per-letter validation (correct letters turn green, mistakes flash red); includes “listen” and “peek” helpers. Pass to earn stars, retry wrong words immediately afterwards; first 2+ star pass of a level each day grants 5 extra minutes of unlocked time. Since v0.6.1 there is one book per grade (16 books, every word with IPA), grouped by stage with the current grade pinned on top
- **College grades & CET-4/6 banks (v0.5.0)** — pick freshman to senior; subjects are English / Safety, with a 300-question CET English bank per grade (freshman selections never draw senior questions)
- **Answer to unlock** — answer the required number of questions to earn a play session; wrong answers add extra questions (configurable 0–5) and go to a mistake notebook for review
- **Safety Classroom (v0.4.0, free)** — the safety bank spans 5 stages (primary / junior / senior / adult / senior citizens) with **2756 questions** (284 sensitive-content questions removed as of v0.4.4), all free: blended into kids' quizzes (~1 in 5), a dedicated "Safety" difficulty card, and a family self-test that never consumes the child's quota; content written from public safety materials by the Ministry of Public Security and related authorities
- **Time counts only when actually used (v0.3.59)** — play time is settled by actual usage: minutes not played before a parent takeover are refunded to the daily quota, and the in-app child-mode preview no longer consumes the child's quota
- **Game-friendly interception** — if the timer runs out mid-game, the app waits until the match ends (settlement / exit / background) before showing questions, avoiding hard interruptions; capped at 30 min on phones, 15 min on TVs (Standard edition)
- **Four anti-uninstall defenses** — device admin + accessibility guard + foreground service + auto-restart recovery
- **Self-service PIN recovery** — set a security question from "Change Password" in parent settings (gently prompted when changing the PIN, skippable), then reset the parent PIN yourself if forgotten, no support ticket needed; wrong answers have brute-force protection (5 wrong tries then a 60-second wait, so kids cannot guess their way in)
- **Phone / tablet / TV** — tablets get an automatic large-screen layout; the TV build works fully by remote control and adapts to different TV brands and screen sizes
- **Younger-kid friendly (v0.3.56)** — pinyin annotations on questions/answers for grades 1–2; a “read the question / read the answer” button on the quiz page
- **Rich question bank (v0.3.66)** — all 66 banks now hold 150+ questions each; Pro enables "question bank expansion" by default for 10,000 questions in total; distractors are length-calibrated so correct answers no longer stand out visually
- **Data stays on the device** — no sign-up, no cloud collection; uninstalling the app removes all local data

## Version & support

- The free edition covers the core flow (up to 2 restricted apps, 10 blocks per day); Pro is ¥99/year, ¥249 for 3 years or ¥399 lifetime (one-time purchase) — to upgrade, contact support on WeChat: **hiyuanmi2015**
- Upgrading the app — v0.3.65+ uses the official signing key: when upgrading from older builds, uninstall first and install fresh; later versions can be installed over the previous one with rules and records kept on the device.

---

AnswerLock is a parental-supervision tool for managing children's screen time. Please set reasonable quiz counts and time limits, and agree on the rules with your child in advance.

> AI生成