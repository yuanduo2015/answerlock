# AnswerLock (答题解锁)

An answer-to-unlock parental control app for Android — kids solve study questions to earn screen time. Turn "how long can I play" into "learn first, then play for a while."

English | [简体中文](./README.md)

## Download

PGYer (recommended, fastest): https://www.pgyer.com/datisuo-android (phone quiz app) · https://www.pgyer.com/dtjshzdds (TV quiz app) · https://www.pgyer.com/dtjsjzd-android (parent app)

Official site (pick the build for each device): https://www.dati365.cn

| File | Description |
| --- | --- |
| [答题解锁_v0.8.30_使用说明书.html](./答题解锁_v0.8.30_使用说明书.html) | Full user manual (Chinese, opens offline, printable to PDF) |
| [答题锁_家长版产品说明.html](./答题锁_家长版产品说明.html) | One-page product intro for parents (Chinese, easy to read and share) |
| [privacy.html](./privacy.html) | Privacy policy (Chinese) |

- Current version: **v0.8.30** (2026-12-29)
- APKs are served from the official site (https://www.dati365.cn) — binary files are no longer committed to this repo.
- Three-app architecture: **Parent app** (on the parent's phone — register with a phone number, manage everything remotely), **Child app** (phone/tablet — quiz-to-unlock and app blocking), **TV app** (full remote-control support).

## Get started in three steps

1. **Install both ends**: the parent app on your phone, the child app on your kid's phone/TV.
2. **Register & bind**: register on the parent app → add a family member (pick the grade) → generate a binding code → enter the code on the child device.
3. **Set the rules**: on the parent app, choose how many correct answers unlock how much play time and which apps to restrict. Rules sync to the child device automatically within ~15 seconds — you never need to touch your kid's phone.

## Key features

- **Remote "quiz now" (v0.8.29)**: one tap on your phone locks the child device into a quiz immediately — even mid-game. Commands expire after 1 minute.
- **More reliable remote commands (v0.8.30)**: commands are ignored during sleep lock / rest periods, rules re-sync right after rebinding a member, and a command is only acknowledged once it actually runs.
- **Three-app architecture (v0.8.0)**: remote parent management + child quiz-unlock + TV support; per-member rule isolation for multiple kids.
- **Cloud sync (v0.8.x)**: rules pushed to the cloud, child devices poll every 15 seconds; HTTPS everywhere. Blocking and quizzing keep working offline.
- **Cloud entitlement pool (v0.8.x)**: pro time is tied to the parent account — log in on a new phone and it carries over; invitation rewards stack on top, never overwrite.
- **English typing practice**: flashcard-style typing drills with 8 words per level, letter-by-letter checking, wrong-word retraining.
- **Free safety classroom**: safety questions across 13 categories (fraud, fire, traffic, water safety...) mixed into quizzing at no cost.
- **Solid guard rails**: device-admin anti-uninstall + accessibility blocking + overlay lock screen + battery whitelist; system settings blocked during countdowns; trusted clock prevents time tampering.
- **Gentle blocking**: when time runs out, the app waits for a natural break point (game settlement, video end) before locking — no hard cuts, no arguments.
- **Standalone mode (optional)**: use it entirely on-device without an account (machine-code based), same features as cloud mode.

## Free vs Pro

The free tier is free forever with **no caps** on blocking counts, restricted apps, unlock duration, difficulty levels, or the safety classroom. Pro differs in exactly three ways: permanent access to the full 200k+ question bank (free tier gets a 7-day trial, then cycles 10 questions), custom question banks, and all English typing levels.

## Privacy promise

No chat logs, no recording, no screenshots, no tracking of what was played. The cloud only stores what control requires (members, rules, bindings) over HTTPS; quiz history and wrong-answer books stay on the child device. No third-party analytics SDK.

## Support

- Official site: https://www.dati365.cn
- WeCom customer service QR code under "Parent app → About" (9:00–21:00 on workdays)
