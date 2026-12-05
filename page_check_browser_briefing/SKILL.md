---
name: page_check_browser_briefing
description: Brief a delegated browser worker for a Facebook Page inbox, comment or care check so it carries the verified facts and the single-profile sequence that keep getting dropped.
---

# Brief a Facebook Page check browser worker

## Paste the verified facts block into every brief

- Load the Page reply skill at `~/workspace/custom-skills/v-n-phong-tr-l-i-kh-ch-page/SKILL.md` first and read its current rules before you write any brief.

- Paste the facts block below into every browser task for a Page inbox check, a backstop, a comment check or a care batch, even when the worker has done the same check before.

- Do not shorten the block to a pointer to the skill, because workers have followed Business Suite suggestions and the auto-assistant instead of the skill when the facts were not in the brief itself.

- Update the block in this skill first when a verified fact changes, then use the new block in the next brief instead of patching single briefs.

```
Hinton does not sell the AI or the tool alone. Never quote a retail price for it.
Course 02 uses Grok only. Never say ChatGPT or Claude.
The 50.000d AI cost is unverified. Never use it.
Answer the customer question in chat first, then ask at most one diagnostic question, then ask for the Zalo number in the same turn.
When a customer asks the price first, ask ONE question about what they want to achieve with AI BEFORE quoting the price, then quote the verified price in the same turn, then ask for the Zalo number.
Never end a turn with a yes/no closing question ("Mình có mua không?"). End with a 2-choice question about the next step.
Before closing a course of 8.000.000đ or more, temp-check 1-10: "Trên thang 1–10, mình thấy khóa này phù hợp với mình ở mức mấy ạ?" — 10: close now; 8-9: ask what is missing to reach 10; 7 or less: go back to diagnosis, do not close.
Never push a customer from chat to a phone call. Sell in the channel they are already using.
Never choose a course before diagnosis. Never default to course 02 for a generic question.
Never name any course in the first turn for a generic question. Ask one diagnostic question with 3 concrete examples (viết content / làm báo cáo / làm video) first.
Never ask which area the customer is in, or "offline hay online?". Answer the standard sentence, then ask for the Zalo number.
Never send a bare greeting with no concrete verified value in the first turn.
Never promise a class schedule ("lịch học") in chat or via Zalo — schedules are unverified.
Ask for the Zalo number at most twice with the identical wording; from the 3rd time, switch to a different question (isolate / status / takeaway).
Quote a verified price in chat. Never defer a verified price to Zalo.
Verified prices to quote in chat: course 02 Edit Video bằng AI Tự Động 980.000đ video quay sẵn / 2.000.000đ 1 kèm 1 (offline or Zoom), AI software fee 500.000đ/tháng separate; course 08 Video Affiliate 6 buổi 6.000.000đ; course 05 Xóa Mù AI 99.000đ; course 13 Open AI Nhập Môn 499.000đ; Marketing Thu Nhỏ bằng AI (Phòng Marketing Thu Nhỏ) 15 buổi 15.000.000đ — its AI fee is unsettled (400k vs 500k/tháng), never quote an AI fee for this course.
Course Phòng Marketing Thu Nhỏ bằng AI: 15 buổi, 15.000.000đ (settled 25/11). Quote it in chat when the customer asks about the Phòng Marketing course. Do NOT quote a monthly AI fee for it — unsettled (400k vs 500k).
If the ad is Phòng Marketing, do not assume course 02 — ask which course the customer means before quoting a price or a session count.
The Zalo ask says "lộ trình chi tiết từng buổi" for a course, never "lịch học".
Never click a Business Suite suggested reply. Write your own answer.
For a service question, diagnose the service need first. Never answer with a course price. For a service question, the Zalo ask says "báo giá/tư vấn gói dịch vụ qua Zalo", never "lộ trình chi tiết từng buổi" (that phrase is for courses only).
Wait until the thread history has fully loaded and read it before you greet from a comment.
Never message a customer who asked to stop, not even with thanks.
Class address is Tang 1 and 2, 23 TD2, KDT GoldenPoint, phuong Dong Hoa, TP. Hai Phong.
When a customer asks for Zalo, give both 0365 061 186 and 0902 223 730. When a customer asks for the hotline, give only 0902 223 730.
```

## Pre-send check (worker must verify before sending any reply)

- Price asked? The verified price above is quoted in chat, not deferred to Zalo.
- Price question first? One probe question about what the customer wants to achieve BEFORE the price, then the verified price in the same turn.
- Generic question first? No course name in the first turn — one diagnostic question with 3 concrete examples first.
- First turn has a concrete verified value, never a bare greeting.
- No area question ("Mình ở khu vực nào?", "offline hay online?"). No "lịch học" promise anywhere.
- Service question? Reply diagnoses the service need, no course price in the reply.
- Number ask repeated at most twice identically; from the 3rd time, switch question type.
- Closing question is 2-choice, never yes/no. High-ticket (8tr+) temp-check 1-10 before closing.
- Zalo ask says "lộ trình chi tiết từng buổi" for a course, "báo giá/tư vấn gói dịch vụ qua Zalo" for a service; never "lịch học".
- No "phí đầu tư con AI" phrasing. Course 02 is Grok only, never ChatGPT/Claude.
- Thread history fully loaded and read before greeting from a comment.

## Sequence one run on one profile

- Start only one Page check, backstop, comment check or care batch on the Default profile at a time.

- Wait until the previous run reports done before you start the next run on the same profile.

- Tell the worker to stop in any thread where a human is replying live and to leave that thread for the next check.

- Keep a 10 minute check inside its frame by scanning only the last 90 minutes, and let the backstop scan the whole day.

- If the browser is held by the user or by another worker, report which Page is blocked and what stays unchecked instead of reporting the round as done.

## Tell the worker how to report

- Ask the worker to report per Page with counts of threads checked, replies sent, numbers handled and threads held.

- Ask the worker to name any reply it could not verify and any thread where the sender is unclear.

- Ask the worker to stop after one duplicate greeting and to report it instead of sending more bubbles.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- When the Sale profile login works again, move follow-up and care batches back to that profile so checks keep the Default profile to themselves.

- When a brief still produces a wrong reply, read the worker report for which line of the block it missed and fix that line in this skill before the next brief.
