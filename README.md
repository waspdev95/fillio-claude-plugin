# Fillio Forms for Claude

Create forms, surveys and RSVPs, publish them, read responses and summarize results in your [Fillio](https://fillio.so) account, from Claude.

This plugin connects Claude to Fillio's remote MCP server at `https://fillio.so/mcp` and adds a skill that helps Claude build and edit forms well.

## Install

In Claude Code:

```
/plugin marketplace add waspdev95/fillio-claude-plugin
/plugin install fillio-forms@fillio-forms
```

Or add only the MCP server:

```
claude mcp add --transport http fillio https://fillio.so/mcp
```

The first time a Fillio tool is used, Fillio's sign-in page opens: sign in with Google or an email code and choose **Allow**. You can disconnect at any time in Fillio's Settings, under Connected apps.

## What Claude can do

- Create forms from a description or from 200 templates, with follow-up questions, per-guest questions, limited places and custom end screens.
- Edit and publish forms; change their theme and settings (notifications, webhook, response limit, open and close dates).
- Read responses with filters, count answers, summarize results and export a CSV file.
- See visits, sources and drop-off (Pro plan).
- Duplicate, move and delete forms and responses. Deleting always asks first.

## Links

- Documentation: https://fillio.so/mcp
- Support: https://fillio.so/support
- Privacy policy: https://fillio.so/legal/privacy
- Terms: https://fillio.so/legal/terms

## License

MIT
