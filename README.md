# claude-skill-summarize-transcript

Claude Code skill that turns meeting transcripts into an executive summary and a detailed timeline, then has a verification agent check the result against the sources.

## Install

Copy or clone this repository into `~/.claude/skills/summarize-transcript/`.

## Usage

```text
/summarize-transcript path/to/transcript-or-directory-or-google-doc-url [output-file-path]
```

The input can be a single file, a directory of transcript files (Gemini transcripts, Google Meet closed captions, chat logs; combined into one summary) or a Google Docs URL (fetched with `gws`).

## Contents

- [SKILL.md](SKILL.md): the skill instructions
- [agents/verifier.md](agents/verifier.md): verification agent prompt
- [references/google-doc-fetch.md](references/google-doc-fetch.md): Google Doc fetch and conversion
- [references/source-formats.md](references/source-formats.md): transcript source formats
