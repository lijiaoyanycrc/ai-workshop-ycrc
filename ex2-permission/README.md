# Exercise 2: Permission modes

Learn how Claude Code's permission modes control when the agent asks before editing files or running commands, and choose a mode that fits the task.

## Background

Claude Code asks for your approval before it takes actions such as editing a file or running a shell command. The **permission mode** sets how often it asks:

| Mode | What the agent does |
|---|---|
| Default | Asks before each file edit and each command that is not already allowed |
| Accept edits | Edits files without asking, but still asks before running commands |
| Plan mode | Only reads files and proposes a plan; makes no changes until you approve the plan |

Press **Shift+Tab** to cycle through the modes. The current mode is shown below the input box. Use `/permissions` to see which tools and commands are always allowed or always denied.

> **Caution:** Modes that skip approvals let the agent act without asking. Use them only in folders where mistakes are easy to undo, and never on data you cannot recreate.

## Task

1. Start Claude Code in this folder:

   ```bash
   cd ex2-permission
   claude
   ```

2. **Plan mode:** Switch to plan mode and ask:

   ```
   Write a Python script hello.py that prints the hostname and the current date, then run it.
   ```

   Read the plan. Notice that nothing has been created yet.

3. **Default mode:** Switch back to default mode and approve the plan. Notice that the agent asks before creating `hello.py` and again before running it.

4. **Accept edits:** Switch to accept edits mode and ask it to add the Python version to the output. Notice that the file changes without a prompt, but running the script still needs your approval.

5. Run `/permissions` and look at the rules. Discuss which actions you would allow permanently on the cluster and which you would always want to approve.

## What to check

- Which actions needed approval in each mode
- That plan mode made no changes to files
- Which commands you would never allow without approval (for example deleting files or submitting many jobs)
