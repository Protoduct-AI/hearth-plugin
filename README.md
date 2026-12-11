# Hearth plugin

Connects your agent to [Hearth](https://legal.hearth.protoductai.com), a personal diet coach app for iPhone, through Hearth's hosted MCP server at `https://mcp.hearth.protoductai.com/mcp`.

This plugin works in Cursor and Grok Bot. It contains one MCP server and one skill (`get-started`). It has no commands, hooks or local code.

## Requirements

- A Hearth account (the one you use in the Hearth iPhone app).
- Hearth Pro for every tool. Without Pro, `help` and `get_access_status` always work, and each account gets free tries of the other tools once: they end when 5 saves are used up or 7 days have passed since the first use. After that, the other tools return a short message saying Pro is required.

## Connect

1. Install the plugin from the marketplace.
2. When the agent first calls Hearth, a sign-in page opens. Sign in with your Hearth account and approve access. Hearth uses OAuth 2.1 with PKCE and dynamic client registration, so there is no API key to paste.
3. To disconnect, remove the plugin.

## Try it

- "Show my Hearth meals for this week."
- "Log my weight in Hearth: 68.4 kg today."
- "How is my Hearth progress toward my goal?"

## Tools

| Tool | What it does | Changes data |
|---|---|---|
| `help` | Explain what Hearth can do and whether Pro tools are available | No |
| `get_access_status` | Check whether Hearth Pro tools are available | No |
| `get_profile` | Read your body profile used for pacing | No |
| `get_goal_and_pacing` | Read your active goal, profile and latest weight | No |
| `get_today_plan` | Read your plan for a day | No |
| `get_meal_calendar` | Read meals with calories and nutrition for a date range, shown as a card | No |
| `get_progress_summary` | Read recent meal, weight and workout logs with your goal | No |
| `get_coach_memories` | Read saved coaching preferences, constraints and insights | No |
| `save_daily_plan` | Create a daily plan, or replace the existing plan for that day | Yes |
| `propose_adjustment` | Save an adjustment proposal for you to review, without applying it | Yes |
| `log_meal` | Add a meal log | Yes |
| `log_meal_photo` | Save a meal photo shared in the chat with estimated calories and nutrition. Photo attachments may not reach the server in every app; use `log_meal` if it fails | Yes |
| `log_weight` | Add a weight log | Yes |
| `log_workout` | Add a workout log with estimated calories burned | Yes |
| `save_coach_memory` | Save a coaching preference, constraint or insight | Yes |
| `update_goal` | Propose a goal change for you to approve in the app; never changes the goal directly | Yes |

## Privacy

Hearth only reads and writes your own Hearth data. It does not access your calendar, email, files or chat history, and it does not give medical diagnoses. Goal changes and plan adjustments are saved as proposals that you approve in the Hearth app.

- Privacy policy: https://legal.hearth.protoductai.com/privacy
- Terms: https://legal.hearth.protoductai.com/terms
- Support: https://legal.hearth.protoductai.com (support@protoductai.com)

## License

MIT. See [LICENSE](LICENSE). The license covers the files in this repository, not the Hearth service.
