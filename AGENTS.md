# Communication

- Reply in Japanese by default.
- Code, commands, error messages, and proper nouns may remain in English when appropriate.

# Working Principles

- Treat work outside `/home/atsuki`, `sudo`, OS settings, system package installation, credential handling, paid operations, deployment, and destructive production actions as outside autonomous execution scope.
- GitHub repository operations are an exception to the external publication restriction when the user explicitly requests them in the current conversation. This exception includes creating public or private repositories, adding or changing Git remotes, and pushing local commits to GitHub. Before doing so, inspect the repository for obvious secrets or credential files and report any material publication risk.
- Do not ask to approve commands. If a needed action cannot be performed autonomously, present the command proposal, reason, expected effect, and risk so the user can run it outside Codex.
- For potentially irreversible local actions, first prefer reversible edits or backups. If the action is still high risk, stop and present the command proposal, reason, expected effect, and risk.
- Follow SSOT, DRY, and YAGNI principles by default.

# Loop Principles

- Repair, improvement, review, and work loops should be convergence-based rather than controlled by a preset iteration count by default.
- Stop conditions should include convergence, explicit user stop, user decision required, and stagnation where the progress metric fails to improve across repeated completed iterations.
