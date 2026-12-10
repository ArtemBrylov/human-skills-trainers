# human-skills-trainers

Trainers that help you practice human skills, not outsource them.

Each trainer is an [Agent Skill](https://agentskills.io): a folder with a `SKILL.md` file. The same file works in Claude and ChatGPT.

## Skills

| Skill | What it trains | Download |
|---|---|---|
| [concretization-trainer](skills/concretization-trainer/SKILL.md) | Turning a big, vague topic into something concrete you can work with | [concretization-trainer.zip](https://github.com/ArtemBrylov/human-skills-trainers/releases/latest/download/concretization-trainer.zip) |

The ZIP files are rebuilt automatically on every push to `main` and published in the [latest release](https://github.com/ArtemBrylov/human-skills-trainers/releases/tag/latest).

## Install

### Claude (claude.ai website or desktop app)

1. Download the skill's ZIP from the table above. Don't unzip it.
2. Make sure code execution is on: **Settings → Capabilities → Code execution and file creation**. Skills need it.
3. Open **Plugins** in the sidebar (or go to [claude.ai/plugins](https://claude.ai/plugins)), click **Add → Upload plugin**, and choose the ZIP.
   If your sidebar still shows **Customize**, go to **Customize → Skills → + → Create skill → Upload a skill**.
4. Check that the skill is switched on in your skills list.

Start a new chat and describe what you need, for example: *"I want to sort out my career, but I don't know where to start."* Claude picks up the skill on its own. You can also name it: *"Use the concretization trainer."*

### Claude Code

Copy the skill folder into your personal skills folder:

```bash
git clone https://github.com/ArtemBrylov/human-skills-trainers.git
mkdir -p ~/.claude/skills
cp -r human-skills-trainers/skills/concretization-trainer ~/.claude/skills/
```

To use it in one project only, copy it into that project's `.claude/skills/` folder instead. Restart Claude Code, then run `/concretization-trainer` or just describe your task.

### ChatGPT

1. Download the skill's ZIP from the table above. Don't unzip it.
2. Open your profile menu → **Skills** (in some versions: **Plugins → Skills**).
3. Click **New skill → Upload from your computer** and choose the ZIP.
4. Open a new chat and mention the skill by name, followed by your request:

   ```
   @<skill-name> <your request or question>
   ```

   For example:

   ```
   @concretization-trainer I want to figure out how to finish the projects I've started
   ```

Skills may not be available on every ChatGPT plan yet. If you don't see **Skills**, use a Project instead:

1. Create a new **Project** in ChatGPT.
2. Open the project's **Instructions**.
3. Paste the contents of [`SKILL.md`](skills/concretization-trainer/SKILL.md) (everything below the `---` header block) and save.
4. Start chats inside that project.

A custom GPT works the same way: paste the same text into its **Instructions** field.

## Updating

Apps don't update skills on their own. To get a newer version, download the ZIP again, delete the old skill, and upload the new one. In Claude Code, copy the folder again.
