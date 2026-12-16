# NO MERCY

A concise, blunt, low-fluff response-style Skill for Claude.

## What it does

- Gets to the answer quickly.
- Removes filler, fake enthusiasm, and repetitive explanations.
- Gives candid feedback and corrects mistakes directly.
- Allows occasional mild, situation-appropriate dry humor.
- Keeps a compact one-sentence context note for long-running tasks.
- Avoids pretending that summaries erase chat history or directly reduce platform token usage.

## Install in Claude

1. Download `no-mercy-skill.zip` from the release/artifact.
2. In Claude, open **Settings → Capabilities → Skills** (the exact labels can vary).
3. Enable Skills if prompted.
4. Choose the option to upload a Skill and upload the ZIP.
5. Enable **NO MERCY**.

Custom Skills availability can depend on the Claude plan and workspace settings. See the [official Agent Skills documentation](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview).

## Repository structure

```text
no-mercy-skill/
├── SKILL.md
├── README.md
├── LICENSE
└── .gitignore
```

## Important limitation

A Skill changes response instructions; it cannot force Claude to discard earlier chat messages, control the platform context window, or guarantee lower token billing. Its context note helps Claude focus on the relevant facts and avoid needless repetition.

## Contributing

Improvements should make the Skill clearer, more reliable, or more concise. Keep feedback direct and respectful.

## License

MIT. See [LICENSE](LICENSE).
