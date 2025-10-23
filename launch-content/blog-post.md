# How I Automated Task Management from Meetings, Slack, and Email (Open Source)

*Saving 10-15 minutes per meeting by eliminating manual task entry*

---

## The Problem

If you're like me, you have meetings. Lots of them. Client calls, team standups, strategy sessions.

And after each one, the same tedious ritual:

1. Download the meeting transcript
2. Skim through looking for action items
3. Upload to ChatGPT or Claude
4. Ask it to extract tasks
5. Get a CSV back
6. Import to Asana (or Notion, or Linear, or...)
7. Fix the formatting and dates
8. Finally, actually start working

**Time spent:** 10-15 minutes per meeting
**How I felt about it:** 😤

In 2025, this is absurd.

---

## The Solution

I built an open-source tool that does all of this automatically:

**AI Task Capture Automation**

Here's what it does:

### 🎯 Multi-Source Task Extraction

It watches multiple sources for action items:

- **Google Drive**: Monitors "meet recordings" folders across multiple accounts
- **Gmail**: Scans emails for tasks (via Gmail API)
- **Slack**: Tracks specific channels across workspaces
- **Plain Text**: Paste notes or upload text files directly

### 🤖 AI-Powered Extraction

Uses Google Gemini (free tier: 1,500 requests/day) to:
- Extract actionable tasks
- Identify due dates
- Parse priority levels
- Add context notes

### ✅ Auto-Creation in Task Managers

Creates tasks automatically in:
- **Asana** (teams/agencies)
- **Notion** (individuals/small teams)
- **Linear** (engineering teams)
- More coming (Todoist, ClickUp, etc.)

### 🔍 Smart Deduplication

Same task mentioned in both email AND Slack?

No problem. It uses fuzzy string matching (85% similarity threshold) to create just **one** task, not two.

---

## How It Works

```
Meeting happens (Google Meet, Zoom, etc.)
    ↓
Transcript saved to Google Drive
    ↓
Script detects new file (runs hourly via cron/LaunchAgent)
    ↓
Gemini extracts tasks with due dates
    ↓
Tasks auto-created in Asana/Notion/Linear
    ↓
Email notification sent (optional)
    ↓
You review and adjust as needed
```

**Time spent:** 0 minutes
**Manual steps:** 0

---

## Tech Stack

### Core
- **Python 3.8+**
- **YAML** for configuration
- **Plugin architecture** for extensibility

### Integrations
- **Google Drive API** - Transcript source
- **Gmail API** - Email monitoring
- **Slack SDK** - Team chat tracking
- **Google Gemini** - AI task extraction (free!)
- **Asana/Notion/Linear APIs** - Task creation

### Key Features
- Multi-account support (Google + Slack)
- Duplicate detection (difflib.SequenceMatcher)
- OAuth authentication with token caching
- Environment variables for secrets
- Configurable via single YAML file

---

## Code Walkthrough

### Plugin Architecture

Everything is built on base classes:

```python
# Base transcript source
class TranscriptSource(ABC):
    @abstractmethod
    def get_recent_transcripts(self, hours: int) -> List[Transcript]:
        pass

    @abstractmethod
    def test_connection(self) -> bool:
        pass
```

This makes it trivial to add new sources. Want to add Zoom Cloud? Just implement the interface:

```python
class ZoomCloudSource(TranscriptSource):
    def get_recent_transcripts(self, hours: int):
        # Your Zoom API logic here
        pass
```

### Smart Deduplication

The duplicate detection compares new tasks against anything created in the last 24 hours:

```python
def _is_duplicate_task(self, task_name: str, threshold: float = 0.85) -> bool:
    cutoff_time = datetime.now() - timedelta(hours=24)

    for transcript_id, info in self.processed_transcripts.items():
        processed_time = datetime.fromisoformat(info.get('processed_at', ''))
        if processed_time < cutoff_time:
            continue

        for created_task in info.get('tasks_created', []):
            existing_name = created_task.get('name', '')

            similarity = SequenceMatcher(
                None,
                task_name.lower().strip(),
                existing_name.lower().strip()
            ).ratio()

            if similarity >= threshold:
                return True

    return False
```

This prevents the same task from being created multiple times if it's mentioned in different places.

### Configuration

Everything is configured via `config.yml`:

```yaml
# Where your tasks come from
transcript_source:
  type: google_drive
  google_drive:
    accounts:
      - email: you@example.com
        folder_name: "meet recordings"
      - email: work@company.com
        folder_name: "meet recordings"

# Which AI to use
llm_provider:
  type: gemini
  gemini:
    api_key_env: GEMINI_API_KEY
    model: gemini-2.5-flash-preview-05-20

# Where to create tasks
task_manager:
  type: asana
  asana:
    api_key_env: ASANA_TOKEN
    project_id: "your-project-id"

# How often to check
automation:
  check_interval: 3600  # 1 hour
```

Environment variables keep secrets safe:

```bash
export GEMINI_API_KEY="your-key"
export ASANA_TOKEN="your-token"
```

---

## Real-World Impact

### Before
- 10-15 min per meeting
- 5 meetings per week
- **50-75 min/week wasted**
- Manual data entry errors
- Missed action items

### After
- 0 min per meeting
- Runs automatically every hour
- **3-4 hours back every month**
- No manual entry errors
- Never miss an action item

---

## Setup Guide

### 1. Clone & Install

```bash
git clone https://github.com/ashleyllouise/transcript-to-task-automation.git
cd transcript-to-task-automation
pip install -r requirements.txt
```

### 2. Configure

```bash
cp config.example.yml config.yml
# Edit config.yml with your settings
```

### 3. Get API Keys

- **Gemini**: https://ai.google.dev/
- **Google Drive/Gmail**: https://console.cloud.google.com
- **Asana**: https://app.asana.com/0/my-apps
- **Slack**: https://api.slack.com/apps

### 4. Test

```bash
python src/main.py --test
```

### 5. Run

```bash
python src/main.py
```

### 6. Automate (macOS)

Set up a LaunchAgent to run hourly:

```bash
cp automation/com.taskautomation.plist ~/Library/LaunchAgents/
launchctl load ~/Library/LaunchAgents/com.taskautomation.plist
```

(Linux/Windows instructions in the repo)

---

## Who This Is For

**Technical users** comfortable with:
- Command line / terminal
- API keys and environment variables
- Python
- Git

**Setup time:** ~15 minutes

**Not technical?** The repo includes a guide for using Claude Code to walk you through setup step-by-step.

---

## What's Next

v1.0 just launched with:
- ✅ 4 task sources (Drive, Gmail, Slack, text)
- ✅ 3 task managers (Asana, Notion, Linear)
- ✅ Smart deduplication
- ✅ Multi-account support
- ✅ Complete documentation

**Planned for future versions:**
- OpenAI/Claude provider options
- Todoist, ClickUp, GitHub Issues
- Zoom Cloud, Microsoft Teams sources
- Web UI (maybe v2.0)
- Docker container

---

## Contributing

The plugin architecture makes it easy to contribute:

**Want to add a new task manager?**

1. Copy `src/task_managers/base.py`
2. Implement the interface
3. Add config example
4. Submit PR

Templates are already provided for:
- Todoist
- ClickUp
- GitHub Issues

All the boilerplate is done. Just add your API logic.

---

## Lessons Learned

### 1. Free tier AI is good enough

I almost added OpenAI support first. But Gemini's free tier (1,500 req/day) is perfect for this use case. Task extraction doesn't need GPT-4.

### 2. Deduplication matters

Initially, I didn't have this. Same task would get created 3 times (email, Slack, Drive). Fuzzy matching solved it.

### 3. Multi-account is critical

Most people have multiple Google accounts and Slack workspaces. Supporting this from the start was the right call.

### 4. Privacy-first wins

Running locally vs hosted was a conscious choice. People are hesitant to send meeting transcripts to a third-party service.

### 5. Plugin architecture = sustainability

Instead of building a monolith, I built plugins. Now contributors can add integrations without touching core code.

---

## Try It Out

**Repo:** https://github.com/ashleyllouise/transcript-to-task-automation

**Quick Start:** 15-minute setup guide in the docs

**License:** MIT (use it however you want)

If this saves you time, please:
- ⭐️ Star the repo
- 📢 Share it with others
- 🤝 Contribute (templates ready!)
- 💬 Open issues with feedback

---

## Questions?

Drop them in the comments. I'm actively maintaining this and happy to help with setup or answer technical questions.

What task sources would be most useful to add next?

---

**Tags:** #opensource #python #productivity #automation #ai #taskmanagement #gemini #asana #notion #linear

---

## Where to Post This:

1. **Dev.to**
   - Tags: `opensource`, `python`, `productivity`, `ai`, `automation`
   - Canonical URL: Your blog if you have one

2. **Medium**
   - Publications: Better Programming, Towards Data Science, The Startup
   - Tags: Python, Productivity, Automation, Open Source, AI

3. **Hashnode**
   - Tags: Python, Open Source, Productivity, Automation
   - Can set canonical URL to Dev.to

4. **Your own blog**
   - Post here first, then syndicate to Dev.to/Medium/Hashnode
   - Set canonical URL back to your blog for SEO

---

## Promotion Checklist:

After publishing:
- [ ] Share on Twitter with thread
- [ ] Post to relevant subreddits (r/Python, r/productivity, r/SideProject)
- [ ] Share in relevant Slack/Discord communities
- [ ] Submit to Hacker News
- [ ] Add to your LinkedIn
- [ ] Email to your network
- [ ] Submit to newsletter curators (Console, TLDR, etc.)

---

**Time to write this post:** ~30 min
**Potential reach:** 1,000-10,000 developers
**ROI:** Worth it 😊
