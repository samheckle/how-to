# How to Export a genAI Chatlog

1. Make a file in your project folder or in your documentation called `chatlog.md`. `.md` is a type of file called "Markdown" that formats the file is a nice readable way, similar to HTML.
2. Copy and paste the below prompt to export your chat log into copy-able text.
3. Copy the output into your `chatlog.md` file.

It might be useful to continuously build this file as you are working on your project, similar to how you would with documentation, to receive full credit. 

## Prompt: 

```
Export our entire conversation from the very first message up to right before this prompt as a single raw Markdown code block so I can easily copy and paste it.

Rules:
1. Start the export with a header line linking to this chat session:
**Chatlog Link:** [Insert exact URL of this chat session, or [URL Unavailable] if not accessible in your system context]

---

2. Number each turn sequentially starting at 1, and follow this exact Markdown heading structure for every turn in chronological order:

# User Question [question #] [timestamp]:
[Insert exact user message]

# Response [question #] [timestamp]:
[Insert exact assistant response]

---

3. Format timestamps as YYYY-MM-DD HH:MM (or include timezone if known). If exact message timestamps are unavailable in your system context, use [Timestamp Unavailable] instead of guessing.
4. Preserve all original formatting, code blocks, lists, and text verbatim—do not summarize, paraphrase, or omit anything.
5. Use a 4-backtick outer fence (````markdown) so any standard 3-backtick code blocks inside our conversation do not break the export block.
6. Exclude this export prompt from the output, and do not include any conversational text before or after the code block.
```
