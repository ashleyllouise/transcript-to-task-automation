# Reddit Launch Post

## Subreddits to Target:

1. **r/SideProject** (best for launches)
2. **r/Python** (technical audience)
3. **r/productivity** (end users)
4. **r/coolgithubprojects** (curated projects)
5. **r/opensource** (community builders)

---

## Post Title:
I automated task extraction from meetings/Slack/email → auto-creates in Asana/Notion/Linear [Open Source]

---

## Post Body:

**The Problem:**

I was spending 10-15 minutes after every client call manually entering tasks into my task manager. My old workflow:

1. Finish meeting
2. Download transcript
3. Upload to ChatGPT
4. Ask it to extract tasks
5. Get CSV back
6. Import to Asana
7. Fix formatting/dates

This is ridiculous in 2025.

**The Solution:**

I built an open-source tool that does this automatically:

- 📁 **Watches** Google Drive for new meeting transcripts (Google Meet, Otter.ai, etc.)
- 📧 **Monitors** Gmail for emails with action items
- 💬 **Tracks** Slack channels for tasks mentioned in conversations
- 📝 **Accepts** plain text notes you paste in

Then it:
- 🤖 Uses AI (Gemini free tier) to extract tasks with due dates
- ✅ Creates them automatically in Asana, Notion, or Linear
- 🔍 De-duplicates (same task in email + Slack = only 1 task)
- 📧 Sends you a summary email (optional)

**Time saved:** 10-15 min per meeting → 0 min
**Manual steps:** 7 → 0

---

**Tech Details** (for the curious):

- Python 3.8+
- Plugin architecture (easy to extend)
- Google APIs (Drive, Gmail)
- Slack SDK
- Gemini for AI extraction (free: 1,500 requests/day)
- Works with Asana/Notion/Linear (templates for Todoist/ClickUp/etc.)

It runs locally on your machine (privacy-first). Set it to check every hour, or run it manually.

---

**Multi-account support:**

If you're like me and have 3 Google accounts and 2 Slack workspaces, it handles that. One config file, all accounts monitored.

---

**Setup time:** ~15 minutes if you're comfortable with:
- Command line
- API keys
- Python

Not technical? I added a guide for using Claude Code to walk you through it step-by-step.

---

**What's next:**

v1.0 just launched. Looking for:
- Feedback on what task sources to add next (Zoom Cloud? Microsoft Teams?)
- Contributors (templates are there, just implement the interface!)
- Real-world testing

---

**Repo:** https://github.com/ashleyllouise/transcript-to-task-automation

**Quick Start:** 15-min setup guide in the repo

Happy to answer questions!

---

## Post Flair:
- r/SideProject: "Launched"
- r/Python: "Project"
- r/productivity: "Tool"

---

## Tips:

**Timing:**
- Tuesday-Thursday, 9am-12pm EST (highest engagement)
- Avoid Monday mornings and Friday afternoons

**Engagement:**
- Respond to every comment in first 2 hours
- Be helpful, share technical details
- Thank people for suggestions
- Share your "why" (personal story resonates)

**What to avoid:**
- Over-promotion
- Ignoring constructive criticism
- Posting the exact same text to multiple subreddits (customize each)

**Good responses to common questions:**

**Q: "Why not just use [existing tool]?"**
A: Great question! [Tool] is awesome for X, but doesn't handle Y. This fills that gap. Also, self-hosted = you own your data.

**Q: "Can you add support for [my tool]?"**
A: Absolutely! I've included a template in the repo. Would you be interested in contributing it, or should I add it to the roadmap?

**Q: "This seems complicated to set up."**
A: Fair feedback! The target user is someone comfortable with CLI. For v2.0, I'm considering a web UI. Would that be more your speed?

---

## After Posting:

- Monitor for first 3 hours actively
- Cross-post to other subreddits (with 1-2 hour gaps, not all at once)
- Share interesting discussions on Twitter
- Update post with "Edit: Thanks for all the feedback!" after 6-12 hours
