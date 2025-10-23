# Quick Start Guide

Get up and running in 15 minutes!

---

## ✅ Prerequisites

- Python 3.9 or higher
- Google account(s) with Meet transcripts
- Asana account (or Todoist, Notion, etc. when supported)
- Gemini API key (free tier available)

---

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/ashleyllouise/transcript-to-task-automation.git
cd transcript-to-task-automation
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Setup

### 3. Get your API keys

**Gemini API Key (FREE!):**
1. Go to: https://aistudio.google.com/apikey
2. Click "Create API key"
3. Copy the key

**Asana Personal Access Token:**
1. Go to: https://app.asana.com/0/my-apps
2. Click "Create new token"
3. Give it a name like "Transcript Automation"
4. Copy the token

**Get your Asana IDs:**
- Workspace ID: Visit https://app.asana.com/api/1.0/workspaces
- Project ID: Visit https://app.asana.com/api/1.0/projects?workspace=YOUR_WORKSPACE_ID

### 4. Set up Google Drive API

**Create OAuth credentials:**
1. Go to: https://console.cloud.google.com/projectcreate
2. Create a project named "Transcript Automation"
3. Enable Google Drive API: https://console.cloud.google.com/apis/library/drive.googleapis.com
4. Create OAuth credentials:
   - Go to: https://console.cloud.google.com/apis/credentials
   - Click "Create Credentials" → "OAuth client ID"
   - Configure consent screen (External, add your email)
   - Application type: "Desktop app"
   - Download the JSON file
   - Save it as `client_secret.json` in the project directory

**Add test users:**
1. Go to: https://console.cloud.google.com/apis/credentials/consent
2. Click "EDIT APP"
3. Scroll to "Test users"
4. Add your Gmail address(es)
5. Save

### 5. Configure

```bash
cp config.example.yml config.yml
# Edit config.yml with your settings
```

**Minimal config.yml:**
```yaml
transcript_source:
  type: google_drive
  google_drive:
    accounts:
      - email: you@example.com
        label: main
        folder_name: "meet recordings"
    client_secret_file: client_secret.json

llm_provider:
  type: gemini
  gemini:
    api_key_env: GEMINI_API_KEY
    model: gemini-2.5-flash-preview-05-20

task_manager:
  type: asana
  asana:
    api_key_env: ASANA_TOKEN
    workspace_id: "YOUR_WORKSPACE_ID"
    project_id: "YOUR_PROJECT_ID"

notifications:
  enabled: false  # Optional: set to true to enable email

automation:
  check_interval: 3600
```

### 6. Set environment variables

```bash
export GEMINI_API_KEY="your-gemini-key"
export ASANA_TOKEN="your-asana-token"
```

Or add to your `~/.zshrc` or `~/.bashrc`:
```bash
echo 'export GEMINI_API_KEY="your-gemini-key"' >> ~/.zshrc
echo 'export ASANA_TOKEN="your-asana-token"' >> ~/.zshrc
source ~/.zshrc
```

---

## 🧪 Test Your Setup

```bash
python src/main.py --test
```

This will:
- Test Google Drive connection
- Test Gemini API connection
- Test Asana connection
- Show you which project tasks will be created in

**Expected output:**
```
🔧 Testing Setup...

1. Testing transcript source connection...
   ✅ Transcript source connected

2. Testing LLM provider connection...
   ✅ LLM provider connected

3. Testing task manager connection...
   ✅ Task manager connected
   ✓ Project: My Project
   ✓ Workspace: My Workspace

✅ All tests passed! Ready to process transcripts.
```

---

## 🎬 Run It!

### One-time manual run

```bash
python src/main.py
```

This checks for transcripts from the last 24 hours.

### Check last 7 days

```bash
python src/main.py --hours 168
```

---

## 🔄 Automate It (macOS)

### Create LaunchAgent

```bash
# Create plist file
cat > ~/Library/LaunchAgents/com.transcript-automation.plist << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.transcript-automation</string>

    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/python3</string>
        <string>/FULL/PATH/TO/transcript-to-task-automation/src/main.py</string>
    </array>

    <key>WorkingDirectory</key>
    <string>/FULL/PATH/TO/transcript-to-task-automation</string>

    <key>EnvironmentVariables</key>
    <dict>
        <key>GEMINI_API_KEY</key>
        <string>your-api-key-here</string>
        <key>ASANA_TOKEN</key>
        <string>your-token-here</string>
    </dict>

    <key>StartInterval</key>
    <integer>3600</integer>

    <key>StandardOutPath</key>
    <string>/FULL/PATH/TO/transcript-to-task-automation/automation.log</string>

    <key>StandardErrorPath</key>
    <string>/FULL/PATH/TO/transcript-to-task-automation/automation_error.log</string>
</dict>
</plist>
EOF

# Load it
launchctl load ~/Library/LaunchAgents/com.transcript-automation.plist
```

**IMPORTANT:** Replace `/FULL/PATH/TO/` with your actual path!

### Verify it's running

```bash
launchctl list | grep transcript
```

---

## 🎉 You're Done!

Now whenever you have a Google Meet call with transcript enabled:

1. Call happens
2. Transcript saves to Drive
3. Within 1 hour, tasks appear in Asana automatically
4. (Optional) You get an email notification

**No manual work required!**

---

## 🐛 Troubleshooting

**"Config file not found":**
- Make sure you copied `config.example.yml` to `config.yml`

**"Gemini API error":**
- Check your API key is set: `echo $GEMINI_API_KEY`
- Verify the key at: https://aistudio.google.com/apikey

**"Asana connection failed":**
- Check your token is set: `echo $ASANA_TOKEN`
- Verify workspace_id and project_id in config.yml

**"No transcripts found":**
- Check your Google account has a "meet recordings" folder
- Try running with `--hours 168` (7 days) to look back further
- Verify OAuth authentication worked (browser should have opened)

**"OAuth error 403: access_denied":**
- Make sure you added your email as a test user in Google Cloud Console
- Go to: https://console.cloud.google.com/apis/credentials/consent

---

## 📚 Next Steps

- [Full Documentation](./README.md)
- [Contributing Guide](./CONTRIBUTING.md)
- [Report Issues](https://github.com/ashleyllouise/transcript-to-task-automation/issues)

---

**Questions?** Open an issue on GitHub!
