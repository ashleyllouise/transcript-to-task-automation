# Contributing to Transcript to Task Automation

Thank you for your interest in contributing! 🎉

This project aims to support as many task managers and AI providers as possible. Contributions are welcome from developers of all skill levels.

---

## 🚀 Quick Contribution Ideas

### Easy (Great for First-Time Contributors!)

- **Add a new task manager integration** (Todoist template already provided!)
- **Improve documentation** (setup guides, examples, FAQs)
- **Add example config files** (for different use cases)
- **Report bugs** or suggest features
- **Share your use case** in Discussions

### Medium

- **Add OpenAI (ChatGPT) LLM provider**
- **Add Notion task manager integration**
- **Add local folder transcript source**
- **Improve error handling and logging**
- **Add tests**

### Advanced

- **Add Ollama (self-hosted LLM) support**
- **Add Zoom Cloud transcript source**
- **Build a simple web UI**
- **Docker containerization**

---

## 📝 How to Add a New Task Manager

The easiest contribution! We have templates ready for you.

### Example: Adding Todoist Support

1. **Start with the template:**
   - Open `src/task_managers/todoist.py`
   - It already has the structure set up!

2. **Implement three methods:**
   ```python
   def create_task(self, task: Task) -> Optional[Dict[str, Any]]:
       # Call Todoist API to create task
       # Return task info dict

   def get_project_info(self) -> Optional[Dict[str, Any]]:
       # Get project details from Todoist
       # Return project info dict

   def test_connection(self) -> bool:
       # Test if API key works
       # Return True/False
   ```

3. **Test it:**
   - Add your Todoist API key to environment
   - Update `config.yml` with Todoist settings
   - Run the script and verify tasks are created

4. **Submit PR!**
   - Include example config in `examples/config.todoist.yml`
   - Update README.md to change Todoist from 🚧 to ✅

### Task Manager APIs We Want:

- [Todoist](https://developer.todoist.com/rest/v2/) (template provided!)
- [Notion](https://developers.notion.com/)
- [Linear](https://developers.linear.app/docs/graphql/working-with-the-graphql-api)
- [ClickUp](https://clickup.com/api/)
- [Trello](https://developer.atlassian.com/cloud/trello/rest/api-group-actions/)
- [GitHub Issues](https://docs.github.com/en/rest/issues)
- [Jira](https://developer.atlassian.com/cloud/jira/platform/rest/v3/)

---

## 🤖 How to Add a New LLM Provider

Similar pattern to task managers!

1. **Create file:** `src/llm_providers/your_llm.py`

2. **Extend LLMProvider base class:**
   ```python
   from .base import LLMProvider

   class YourLLMProvider(LLMProvider):
       def extract_tasks(self, transcript_text: str) -> List[Dict[str, Any]]:
           # Send transcript to your LLM
           # Parse response into task list
           # Return list of task dicts

       def test_connection(self) -> bool:
           # Test API access
           # Return True/False
   ```

3. **Reference Gemini implementation** (`src/llm_providers/gemini.py`) as example

### LLM Providers We Want:

- OpenAI (ChatGPT) - gpt-4, gpt-3.5-turbo
- Anthropic Claude - claude-3-opus, claude-3-sonnet
- Ollama (self-hosted!) - llama2, mistral, etc.
- Cohere
- Hugging Face models

---

## 📁 How to Add a New Transcript Source

1. **Create file:** `src/transcript_sources/your_source.py`

2. **Extend TranscriptSource base class:**
   ```python
   from .base import TranscriptSource, Transcript

   class YourSource(TranscriptSource):
       def get_recent_transcripts(self, hours: int = 24) -> List[Transcript]:
           # Fetch transcripts from last N hours
           # Return list of Transcript objects

       def test_connection(self) -> bool:
           # Test if source is accessible
           # Return True/False
   ```

### Transcript Sources We Want:

- Local folder watcher
- Zoom Cloud recordings
- Otter.ai API
- Microsoft Teams transcripts
- Slack huddle transcripts

---

## 🧪 Testing Your Contribution

Before submitting:

1. **Test the happy path:**
   - Create a sample transcript
   - Verify tasks are extracted correctly
   - Verify tasks are created in task manager

2. **Test error cases:**
   - Invalid API key
   - Network timeout
   - Malformed transcript
   - Empty transcript

3. **Test with real data:**
   - Use an actual meeting transcript
   - Verify output makes sense

---

## 📤 Submitting a Pull Request

1. **Fork the repository**

2. **Create a branch:**
   ```bash
   git checkout -b feat/todoist-integration
   ```

3. **Make your changes:**
   - Write clean, commented code
   - Follow existing code style
   - Update relevant documentation

4. **Test thoroughly**

5. **Commit with clear message:**
   ```bash
   git commit -m "Add Todoist task manager integration"
   ```

6. **Push and create PR:**
   ```bash
   git push origin feat/todoist-integration
   ```

7. **In your PR description, include:**
   - What you added/fixed
   - How to test it
   - Any configuration needed
   - Screenshots if applicable

---

## 💬 Questions?

- **Bugs/Features:** Open an issue
- **General questions:** Start a Discussion
- **Quick questions:** Comment on relevant issue/PR

---

## 🎯 Code Style

- Use clear, descriptive variable names
- Add docstrings to classes and methods
- Follow existing patterns in the codebase
- Comment complex logic
- Keep functions focused and small

---

## 📜 License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

**Thank you for making this project better!** 🙌

Every contribution, no matter how small, is valuable and appreciated.
