# Gmail AI Assistant

An email automation service that monitors a Gmail inbox, retrieves relevant context for each incoming message, and generates and sends a reply using an LLM. Built with the Gmail API and OpenAI's `gpt-4o-mini`.

## How it works

1. **Poll** — checks the inbox on a configurable interval for unread mail, excluding promotions and social categories.
2. **Filter** — skips automated senders (no-reply, newsletters, notifications, bounces) so the bot never replies to machines.
3. **Retrieve context** — two layers of context are assembled before generating a reply:
   - a keyword-matched knowledge base covering topics such as meetings, pricing, deadlines, and collaboration, and
   - the last five messages of the email thread, so replies stay aware of the prior conversation.
4. **Generate** — the context, thread history, and incoming email are combined into a structured prompt with persona, tone, and grounding rules (no fabricated facts or commitments, concise replies, clear next step). If the model call fails, a safe fallback reply is used.
5. **Send and track** — the reply is sent in the same Gmail thread, the message is marked read, and replied message IDs are persisted to disk so restarts never cause duplicate replies.

## Tech stack

- Python
- Gmail API (`google-api-python-client`, OAuth 2.0 via `google-auth` / `google-auth-oauthlib`)
- OpenAI API (`gpt-4o-mini`)
- `python-dotenv` for configuration

## Setup

```bash
pip install openai google-api-python-client google-auth google-auth-oauthlib python-dotenv
```

1. Create a Google Cloud project, enable the Gmail API, and download OAuth client credentials as `credentials.json` in this folder.
2. Generate your access token:

   ```bash
   python generate_token.py
   ```

3. Create a `.env` file:

   ```env
   OPEN_API_KEY=your_openai_api_key
   CHECK_INTERVAL=60
   YOUR_NAME=Your Name
   YOUR_ROLE=Your Role
   REPLY_TONE=professional and friendly
   ```

4. Run the bot:

   ```bash
   python gmail_ai_bot_rag.py
   ```

`credentials.json`, `token.json`, and `.env` are git-ignored and must never be committed.

## Project structure

```
gmail_ai_bot_rag.py   # Main service: polling, retrieval, prompt building, reply generation
generate_token.py     # One-time OAuth flow that produces token.json
output.png            # Sample output screenshot
```

## Notes

The knowledge-base retrieval is intentionally lightweight (keyword matching over curated context chunks) — it keeps the service dependency-free while demonstrating the retrieval-then-generate pattern. A natural next step is embedding-based retrieval over a larger document set.

---

**Author:** Subhika S — [GitHub](https://github.com/subhika-ai) · [Portfolio](https://subhika-ai.github.io/)
