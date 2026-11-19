## AI Chatbot

AI Chatbot places an AI Assistants conversation on a page. Each block placement
has its own selected assistant, transcript, and pending approvals.

## Place a chatbot

1. Enable AI Chatbot and AI Assistants.
2. Configure the assistant at `admin/config/ai/ai-assistants`.
3. Edit the target layout and add an **AI Chatbot** block.
4. Choose the **Assistant** and an optional visitor-facing **Block title**.
   Use **Layout admin label** to identify the block in the layout editor.
5. Save the block and the layout. Open the page and send a test message.

Enable [[AI Chatbot Personas|AI-Chatbot-Personas]] to choose a response style
per block.

## Conversation and troubleshooting

- If a tool call needs approval, the chatbot shows approval controls in the
  conversation. Review the request before approving or declining it.
- If visitors are denied, check the assistant's **Allowed roles**. Test with
  the same role that will use the chatbot.
- If the assistant selector is empty, first save an assistant in AI Assistants.
- If two placements behave differently, compare their selected assistant,
  layout settings, and any persona.
