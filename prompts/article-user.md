# Article User Prompt — T2b

- Role: user message paired with `article-system.md` in the same AI request.
- The workflow (T3c) replaces `{{ARTICLE_INPUT_JSON}}` with the `article_input` object (`../docs/data-contract.md`).

## User prompt (paste into the AI node)

Write the karaoke blog article for the data below. Follow the system instructions exactly. Output only the HTML.

<article_input>
{{ARTICLE_INPUT_JSON}}
</article_input>
