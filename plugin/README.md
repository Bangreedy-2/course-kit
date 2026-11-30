# Coursekit

Say what you want to learn and get a whole course in your own Claude account. Coursekit publishes a private course player into your Claude account. Describe a goal and Claude plans a week-by-week programme around your time and deadline, writes lessons with checked practice, runs and tests your code in the page, drills you from memory and keeps your progress on every device. A tutor inside each lesson sees where you are and can reshape the course on request.

## Get started

In Claude Code you can add it with:

```
/plugin install coursekit --marketplace Bangreedy-2/course-kit
```

In Claude, open **Customize → Plugins** and install Coursekit. Then tell Claude: **Set up Coursekit for me.** Claude publishes your private player, adds Python, checks it and gives you the link. Open the player, press **New course** and say what you want to learn.

Requirements: a paid Claude plan, because artifact storage and Claude inside artifacts are not available on Free.

## What the plugin contains

Three skills and nothing else: `coursekit-setup` (one-step setup), `coursekit-player` (publish or update the player, install courses, act on it from a Claude project) and `coursekit-design` (the rules for writing and changing a course). The player page ships as text files that the skill publishes as an artifact in your account. The plugin adds no MCP server, no hooks and no commands, and runs nothing on your computer.

## Data handling

- **Personal data:** Coursekit does not collect personal data. The player uses only the anonymous user id that Claude artifacts provide, to keep each viewer's progress separate.
- **Data sent elsewhere:** none. Courses, progress and tutor chats are stored only in the database of the player artifact in your own Claude account. Nothing is sent to the publisher or to any other server. The tutor is Claude itself, through your own Claude account.
- **Retention:** the publisher does not receive or retain any of your data. What the player stores stays in your account until you delete the artifact.
- **Fetched content:** to run Python, setup copies a pinned runtime pack (Pyodide, checked by version and SHA-256) from a public Coursekit artifact into your player inside Claude. The page loads open-source libraries (KaTeX for maths, pdf.js for reading PDFs you import) and Google Fonts from public CDNs. These requests carry no course or personal data.
- **Audience:** Coursekit is not directed at children under 18.

## License

MIT. Source: https://github.com/Bangreedy-2/course-kit
