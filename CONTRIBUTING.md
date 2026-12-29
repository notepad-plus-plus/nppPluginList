# CONTRIBUTING.md

Notepad++ welcomes your submission to the Notepad++ Plugin List.

Any Notepad++ plugin is welcome to be submitted here, but please test it locally before doing your PR.  Your PR to submit a new or updated plugin to the list should just edit the `src/pl.x64.json`, `src/pl.x86.json`, and `src/pl.arm64.json`, without editing other files in this repository.

Instructions for how to test to make sure that your JSON submission works with your plugins, see the [User Manual > Plugins > Plugin List](https://npp-user-manual.org/docs/plugins/#plugins-admin).

Throughout this document, the "Contributor" is the human responsible for the contribution, whether or not an "AI Agent" (agentic AI, standalone AI, AI chat-bot, LLM, or bot) is used.

## Before submitting a plugin to the plugin list

- Read [Contribution Rules](./CONTRIBUTING.md) and follow its requirements.
    - If using AI Agent to generate a plugin that is being submitted to the Notepad++ Plugin List, and/or to add a plugin to the Plugin List, the Contributor must read and understand [AGENTS.md](./AGENTS.md), and is responsible for ensuring that the AI
- Check the relevant documentation before editing.
- Check the existing and submitted plugins in the Plugin List before contributing a new plugin that has the same basic feature set.
    - The Contributor should consider submitting an Issue or Feature request to an existing plugin, and providing a PR for the implementation, if they feel that the existing plugins don't have the right bonus feature(s).
    - The Contributor must justify what makes their plugin stand out, if they choose to submit a plugin that has the same primary feature set as multiple existing plugins.
    - This rule is especially important for Markdown viewer plugins, as there are already a dozen replacements to the abandoned MarkdownViewer++, all of which are effectively equivalent.
        - Any new Markdown plugins should use Markdown at the beginning of the plugin name, so they will be sorted to the same section of the Plugin List.
- Contributor must follow the instructions in [User Manual > Plugins > Plugin List](https://npp-user-manual.org/docs/plugins/#plugins-admin) to ensure that the JSON edits will work in conjunction with the Notepad++ Plugins Admin using the modified Plugin List.


## Interoperability

- If the plugin's repository is on GitHub, it is highly recommended to use GitHub actions in that project to build the plugin, and use GitHub releases for storing the plugin distribution binaries, as this facilitates collaboration (and external verification of your plugin).
- Unless there is an insurmountable technical reason, the plugin should be provided for all three platforms that Notepad++ supports -- `x64` (64-bit), `x86` (32-bit), and `arm64`.

## Project constraints

- Do not modify `doc/` or `.github/`.
- Do not modify files in `src/` except for the `*.json` files.

## Plugin Suggestions

- Contributor must enable GitHub Actions on your fork.
- Submit a pull request only after all required build workflows pass.
- Code inspection, and automated code testing and validation is not enough. Run the relevant plugin and test it locally before opening a PR to include it in the Plugin List.
- Do not spam pull requests. Limit to seven concurrent open pull requests, and wait before submitting new ones.

## Pull requests instructions

- You must use [pull request template](.github/pull_request_template.md).
- Contributors must manually check the confirmation box in the PR template.
- Disclose AI assistance, including the model. If possible also the prompt.
- Include AI agent as a co-author using a `Co-Authored-By` trailer.
- No redundant AI-generated PR description babble. Contributors must write PR descriptions themselves.
- Contributors must write comments and replies themselves.
- Do not "copy & paste" closed pull requests from other authors.
