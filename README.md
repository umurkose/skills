# skills

AI skills for frontend codebases. Each skill is a folder with a `SKILL.md` file, so it works with any agent that supports skills.

## Skills

### [organize](organize/SKILL.md)

Cleans up a codebase's structure while keeping its stack and folder names.

- Merges helpers, constants and hooks that are split across files
- Flattens folders that hold only one or two files
- Removes layers that only pass props through
- Deletes dead exports, unused files and comments that restate the code
- Extracts a component only when the same UI repeats in three or more places

### [design-token](design-token/SKILL.md)

Moves hardcoded styles into design tokens without changing the design.

- Raw hex and rgb colors → semantic tokens
- Arbitrary values like `mt-[13px]` → the nearest scale step
- Class chains repeated across components → one shared utility
- Package CSS pasted into local files → an import

## Install

```sh
git clone https://github.com/umurkose/skills.git
```

Copy the skill folders you want into the folder your agent loads skills from, then restart the agent.

## Usage

```text
/organize src
/design-token src
```

The skill reads the folder, reports a numbered plan and stops. Nothing changes until you apply items by number: `apply 1` or `apply 1 2`.

## License

[MIT](LICENSE)
