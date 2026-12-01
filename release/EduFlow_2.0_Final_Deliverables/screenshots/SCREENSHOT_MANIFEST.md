# EduFlow 2.0 — Final Screenshot Manifest

- **Capture Date:** 2026-12-01
- **Resolution & Format:** `1440×900` JPEG (`quality: 92`)
- **Backend Isolation:** Temporary SQLite DB (`DISABLE_STARTUP_SEED=1`, removed cleanly after capture; zero `EDF-701` startup-seed contamination and zero real user/DB exposure)
- **Live Classroom Capture Disclosure:** `08-live-class.jpg` ran headless Chromium with `--use-fake-ui-for-media-stream`, `--use-fake-device-for-media-stream`, and granted `camera` / `microphone` permissions to verify the WebSocket (`WEBRTC • WS LIVE`) signaling room and granted device UI state without a physical webcam or multi-device peer session.
- **Learning Player Capture Disclosure:** `04-course-learning.jpg` streams `/media/sample_course_video.mp4` locally on `/course/2` with camera disabled (`Camera Off` honest standby badge) and an active AI Concept Tutor (`Tutor` tab) response.

| # | Filename | Route | Bytes | Dimensions | SHA-256 |
|---|---|---|---:|---|---|
| 1 | `01-landing-page.jpg` | `/` | `192,371` | `1440×900` | `9056def7aa58f6c2b93f7d715023dd3f16642438f6772bc30640ae7e05dc5da6` |
| 2 | `02-login.jpg` | `/login` | `96,185` | `1440×900` | `3e2878a7bf07bdd2fe45084a363550b9a6352a7ef5c2ae348b4a7bf9ada06d2f` |
| 3 | `03-student-dashboard.jpg` | `/dashboard` | `159,688` | `1440×900` | `2fdc4a5d1dd1985045bcc4be1f609ac6de9258fffa2ffe153c0b58162b424ea3` |
| 4 | `04-course-learning.jpg` | `/course/2` | `210,002` | `1440×900` | `9e4b658a491e9a7d113dc935817974528a45ff821a58ed60cc87f613c6fc3f8c` |
| 5 | `05-adaptive-learning.jpg` | `/course/2` (Check-In Modal) | `80,656` | `1440×900` | `38414d3717fb0ef4b535e37afcac451543cee74e16109f765d6f08acfd03e10c` |
| 6 | `06-teacher-dashboard.jpg` | `/teacher` | `145,977` | `1440×900` | `e4f41d6d4b8e67b2371cc4549195fc97ead2cdf65e81e85c8b38ca05849ba11a` |
| 7 | `07-admin-dashboard.jpg` | `/admin` | `143,674` | `1440×900` | `80555acb1b00f233cf134b33dda77aad6efdfdf35890b2dcec42a6876fb13b52` |
| 8 | `08-live-class.jpg` | `/live/demo-join-token-1/room` | `119,544` | `1440×900` | `b2cdac4b5845c1e3881baea81e6248f7a7178cdca06dd7394071e867aa09e373` |
