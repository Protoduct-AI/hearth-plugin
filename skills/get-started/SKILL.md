---
name: get-started
description: Use when the user wants to start using Hearth, asks what Hearth can do, or wants to read or log their meals, weight, workouts, plan or goal. Explains the tools and suggests first requests.
---

# Get started with Hearth

Hearth keeps the user's diet goal and their meal, weight and workout logs, the same ones they see in the Hearth iPhone app.

1. The user connects Hearth and signs in with their Hearth account. Hearth Pro unlocks every tool. Without Pro, `help` and `get_access_status` always work, and each account gets free tries of the other tools once: they end when 5 saves are used up or 7 days have passed since the first use. After that, the other tools say Pro is required. Tool replies show how many free tries are left; do not make up these numbers.
2. Suggest a first request:
   - "Show my Hearth meals for this week."
   - "Log my weight in Hearth: 68.4 kg today."
   - "How is my Hearth progress toward my goal?"
3. Hearth can read the goal, pacing and progress, show meals as a card, log meals (including a meal photo the user shares), weight and workouts, save a daily plan and coaching notes, and propose goal changes that the user approves in the app.

Rules:
- Before replacing an existing daily plan with `save_daily_plan`, tell the user and get their confirmation.
- Goal changes go through `update_goal` or `propose_adjustment` as proposals. Tell the user to approve them in the Hearth app.
- Hearth only reads and writes the user's own data. It does not read their calendar, email or files. Do not give medical diagnoses.
- If a tool says Hearth Pro is required, tell the user that plainly. Do not suggest purchases or link to plans.
