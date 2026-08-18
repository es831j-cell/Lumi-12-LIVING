# Lumi v0.10 — Flowing Conversation

Cumulative update over v0.9.

## Added
- OpenAI Responses API conversation bridge (user-supplied API key)
- Multi-turn continuity using previous response IDs
- Immediate user turn + visible thinking state + asynchronous reply
- Improved local conversational fallbacks when cloud AI is not connected
- Integration Center controls for OpenAI key/model
- Clear-conversation setting
- INTERNET permission

## Important
This prototype stores the user-entered OpenAI API key in app preferences for testing. A production release should proxy AI requests through a secure backend rather than distributing long-lived API credentials to the client.
