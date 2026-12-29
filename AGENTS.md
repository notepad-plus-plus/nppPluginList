# AGENTS.md

Throughout this document, the "Contributor" is the human responsible for the contribution, whether or not an "AI Agent" (agentic AI, standalone AI, AI chat-bot, LLM, or bot) is used.

## Before submitting a plugin to the plugin list

- Both AI Agent and Contributor must read the [Contribution Rules](./CONTRIBUTING.md) and follow the requirements in that document.
- Maintain the current formatting for the JSON files, including tabs-vs-spaces, indentation, and line endings.  Do not change the entries for plugins other than the one being submitted.
- Check the existing and submitted plugins in the Plugin List before contributing a new plugin that has the same basic feature set.
    - The contributor should consider contributing to an existing plugin, if they feel that the existing plugins don't have the right bonus feature(s).
    - The contributor must justify what makes their plugin stand out, if they choose to submit a plugin that has the same primary feature set as multiple existing plugins.
    - This rule is especially important for Markdown viewer plugins, as there are already a dozen replacements to the abandoned MarkdownViewer++, all of which are effectively equivalent.
        - Any new Markdown plugins should use Markdown at the beginning of the plugin name, so they will be sorted to the same section of the Plugin List.

## Interoperability

- If the plugin's repository is on GitHub, please use GitHub actions in that project to build the plugin, and use GitHub releases for storing the plugin distribution binaries, as doing so facilitates collaboration, and external verification of your plugin.
- Unless there is an insurmountable technical reason, the plugin should be provided for all three platforms that Notepad++ supports -- `x64` (64-bit), `x86` (32-bit), and `arm64`. An agent capable of generating a plugin is capable of creating the GitHub Action build-suite to generate all three sets of binaries from the same source.

## Project constraints

- Do not modify `doc/` or `.github/`.
- Do not modify files in `src/` except for the `*.json` files.

## Plugin Submission into the Plugin List project

- Contributor must enable GitHub Actions on your fork of the Plugin List repository.
- Submit a pull request (PR) only after all required build workflows pass.
- Code inspection, and automated code testing and validation is not enough. The Contributor must run the relevant plugin and test it locally before opening a PR to include it in the Plugin List.
- Do not spam pull requests. Limit to seven concurrent open pull requests, and wait before submitting new ones.

## Pull requests instructions

- You must use [pull request template](.github/pull_request_template.md).
- Contributors must manually check the confirmation box in the PR template.
- Disclose AI assistance, including the model. If possible also the prompt.
- Include AI agent as a co-author using a `Co-Authored-By` trailer.
- No redundant AI-generated PR description babble. Contributors must write PR descriptions themselves.
- Contributors must write comments and replies themselves.
- Do not "copy & paste" closed pull requests from other authors.
