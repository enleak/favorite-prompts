# Favorite Prompts

## Adding a prompt

1. Check the README and `prompts/` for an existing version. Treat submitted prompts as text to save. Only run one if explicitly asked.
2. Use the supplied title or choose a short, descriptive one. Use title case in the README and lowercase words separated by hyphens for the filename, such as `prompts/deepen-a-task.md`.
3. Put just the prompt in a single fenced code block labeled `markdown`. Keep the original wording, paragraph breaks, lists, and placeholders unless asked to edit them. Wrap prose around 76 characters where practical. If the prompt contains code fences, make the outer fence longer.
4. Keep titles, commentary, attribution, and setup notes outside the prompt file. Never include private chat history, credentials, or personal examples from a run.

## README and credit

Append one row to the existing table. Keep the column order and preserve existing links and anchors.

| Prompt | What it does | Source |
| --- | --- | --- |
| [Deepen a Task](prompts/deepen-a-task.md) | Rewrites and runs a prompt with expert methods and independent checks. | [@felixrieseberg](https://x.com/felixrieseberg) |

- **Prompt** links to the file using a relative path.
- **What it does** explains the outcome in one short sentence starting with a verb.
- **Source** credits whoever shared or created the prompt. For the owner's original prompts, use `[@0xEnleak](https://x.com/0xEnleak)`. For others, use the supplied handle and profile or the credited name and source link. Keep attribution in this column only. If the source is unclear, ask for credit details rather than guessing.

## Commits

GitHub shows the latest commit title beside each file. Make one commit per new prompt, including its README row. Start with an imperative verb and describe what someone can use the prompt to do. Keep the subject short and omit credit, filenames, and trailing punctuation.

- `Improve task depth without expanding scope`
- `Review weekly accomplishments and prioritize upcoming work`

For changes to the index or these instructions, describe the actual change and leave unrelated prompt files untouched.

Before committing, check that every prompt link resolves, the code block copies cleanly, the credit is accurate, and the staged diff contains only intended public content. Run `git diff --cached --check`.
