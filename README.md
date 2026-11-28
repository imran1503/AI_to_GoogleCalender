AI Calendar Assistant

An automated AI workflow that connects an LLM (OpenAI) to Google Calendar using n8n. The agent interprets natural language chat inputs and schedules calendar events dynamically.
Features

    AI Agent Integration: Utilizes OpenAI to parse natural language requests (e.g., "Book a meeting for tomorrow at 2 PM").

    Google Calendar API: Automatically creates and manages events based on AI outputs.

    Context Management: Uses system messages to inject the current date/time into the AI's context to prevent hallucination.

    Dynamic Expressions: Solves the "time overlap" and "wrong date" issue by using dynamic JSON expressions ({{ $fromAI('start_time') }}) instead of hardcoded values.

Technologies Used

    OpenAI API (GPT Models)

    Google Calendar API

    n8n (Workflow Automation)

Key Takeaways & Troubleshooting

During development, I encountered an issue where the AI would schedule events at the exact current time rather than the requested future time. I resolved this by shifting from static date variables to dynamic outputs from the AI agent, and by using a system message to provide the AI with the current date context.
Future Improvements

To scale this to a production-ready application (outside of an automation tool), the next step would be to build a custom backend using Node.js/FastAPI to handle the OAuth2 flow and API calls directly, paired with a Next.js frontend.
