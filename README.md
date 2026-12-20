# Learn GitHub Copilot, Codespaces, and VS Code

Welcome! This repository is a starting point for learning how three tools work
together:

- **GitHub Codespaces** provides a cloud development environment for a repository.
- **Visual Studio Code (VS Code)** is the editor you use to work in that environment.
- **GitHub Copilot** can help explain code, suggest changes, and generate code from
  your instructions.

## Get started

You’ll need a GitHub account and access to GitHub Codespaces and GitHub Copilot.
Availability and usage limits depend on your account or organization.

1. Open this repository on GitHub.
2. Select **Code**, then create a codespace on the branch you want to explore.
3. Wait for the codespace to finish starting. You can work in VS Code in your
   browser or connect to it from the VS Code desktop app.
4. Open a file and try asking Copilot to explain what it does. Review the answer
   against the code rather than assuming it is correct.

## A beginner learning path

1. **Explore VS Code:** Open files from the Explorer, search for text, and use
   the integrated terminal.
2. **Understand the project:** Ask Copilot to summarize a file or explain an
   unfamiliar function. Follow up with questions about terms you don’t know.
3. **Make a small change:** Describe one specific change to Copilot. Read the
   proposed diff and adjust it if needed.
4. **Run and check your work:** Ask Copilot how to run the project’s existing
   checks, then use the terminal to run them yourself.
5. **Practice Git:** Inspect your changes, make a commit when you’re ready, and
   use the repository’s normal workflow to share them.

## Prompts to try

- “Explain this file in beginner-friendly language. Don’t change anything.”
- “What should I read next to understand how this function is used?”
- “Suggest a small improvement and explain the trade-offs before editing.”
- “What existing checks can I run to verify this change?”

## Work thoughtfully

Copilot suggestions can be incomplete or incorrect. Check generated code,
especially when it handles private information, security-sensitive behavior, or
important data. Don’t paste secrets into prompts, and run the project’s tests or
other checks before relying on a change.

Codespaces are cloud environments, so save and commit work you want to keep.
Stop a codespace when you’re finished to avoid using more of your available
compute time than necessary.
