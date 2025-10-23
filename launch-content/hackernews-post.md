# Hacker News Launch Post

## Title:
Show HN: AI Task Capture – Auto-extract tasks from meetings, Slack, email

## URL:
https://github.com/ashleyllouise/transcript-to-task-automation

## Text (optional comment to post immediately):

I built this because I was spending 10-15 minutes after every client call manually entering tasks into Asana.

The workflow was: meeting transcript → upload to LLM → get CSV → manually import. Too many steps.

So I automated it. Now it:
- Watches Google Drive for new meeting transcripts
- Monitors Slack channels and Gmail
- Uses Gemini (free tier) to extract action items
- Auto-creates tasks in Asana/Notion/Linear with due dates
- Includes smart deduplication (same task in email + Slack = 1 task)

**Tech stack:**
- Python 3.8+
- Google APIs (Drive, Gmail)
- Slack SDK
- Gemini for task extraction (free: 1,500 requests/day)
- Asana/Notion/Linear APIs

**Plugin architecture** makes it easy to add new sources or task managers. Templates provided for Todoist, ClickUp, etc.

It's designed for technical users (requires CLI comfort), but we've added a guide for using Claude Code to walk through setup.

**What's working:** Multi-account support for Google/Slack, fuzzy string matching for duplicates, email notifications.

**Open questions:**
1. Should I add OpenAI/Claude support, or is free Gemini enough?
2. Any interest in a hosted version vs self-hosted only?
3. What other task sources would be useful? (Zoom Cloud? Teams?)

Happy to answer questions or help with setup!

Repo: https://github.com/ashleyllouise/transcript-to-task-automation

---

## Tips for Success:

**When to post:**
- 8-10am EST on weekdays
- Avoid Friday/Saturday (lower engagement)

**Be active:**
- Respond to comments within first 2 hours
- Be helpful, not defensive
- Share technical details when asked
- Thank people for suggestions

**If it doesn't gain traction:**
- Don't repost within 24 hours (violates HN rules)
- Try again in a week with different angle/title

**Good signs:**
- Front page within 2-3 hours
- Substantive technical discussion
- People asking about specific use cases

**Red flags:**
- Title is too marketing-y
- Defensive responses to criticism
- Over-explaining vs listening
