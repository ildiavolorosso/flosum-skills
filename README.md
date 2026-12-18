# Flosum DevOps skills

These skills give AI assistants repeatable workflows for working with Flosum DevOps. Each skill lives in its own directory and uses a `SKILL.md` file for instructions and metadata.

The skills in this repository follow the open [Agent Skills format](https://agentskills.io/home) and are compatible with any CLI or web interface that supports it. Running the workflows requires a connection to the Flosum DevOps MCP server.

- [Generate release notes](skills/generate-release-notes/SKILL.md) summarizes changes in a Salesforce deployment or branch using deployment history, work items, commits, and metadata changes.
- [Retrieve deployment logs](skills/retrieve-deployment-logs/SKILL.md) builds the direct link to the logs of a validation or deployment, which are available at a URL but not in the Flosum UI.
- [Skills directory](skills/) contains the installable skills.
- [Skill template](templates/) provides a starting point for writing a skill.

## Contributing

Make all repository changes on a separate branch created from `main`. Open a pull request and merge the changes into `main` through that pull request.

### Skill structure

Create new skills only under `skills/`. Give each skill its own directory, `skills/<skill-name>/`, and follow the [skill template](templates/SKILL.md).

- Put `SKILL.md` at the root of the skill directory. Start it with YAML front matter containing `name` and `description`. Match `name` to the directory name and explain in `description` what the skill does and when to use it.
- In the body of `SKILL.md`, describe when to use the skill, the workflow, output rules and requirements, and how to handle errors. List the MCP tools the skill needs and explain when to use each one.
- Keep any supporting files inside the skill directory, for example in `templates/`, `references/`, `examples/`, `assets/`, or `scripts/`. If the skill includes supporting files, document their purpose and reference them using paths relative to the skill directory.

### Publishing a release

After the pull request is merged into `main`, run the [Release workflow](.github/workflows/release.yaml) in GitHub Actions.

1. Open **Actions → Release → Run workflow**.
2. Select `main`, enter a new release tag such as `v1.2.0`, and click **Run workflow**.
3. Once the workflow succeeds, open the GitHub release for that tag and verify that its **Assets** include one ZIP archive per skill.

The workflow builds the ZIP archives from `skills/`, tags the selected commit, creates a GitHub release, and attaches the archives.

## Before you start

Get the full MCP server URL for your Flosum environment, including any required path. If your environment uses a pre-registered OAuth client, configure a Connected App in Flosum **Global Settings** for the authorization code flow and allow refresh tokens. Register the redirect URL for your client using the instructions below.

## Install as a plugin

This repository is also a Claude plugin marketplace. The plugin `flosum` contains every skill under `skills/`, so new skills ship with it automatically.

- **claude.ai and Claude Code on the web**: add `ildiavolorosso/flosum-skills` as a plugin marketplace in your Claude settings, then install the `flosum` plugin. Its skills then load in every session, including project threads.
- **Claude Code CLI**:

  ```bash
  /plugin install flosum --marketplace ildiavolorosso/flosum-skills
  ```

Skills from the plugin are named with the plugin prefix, for example `/flosum:retrieve-deployment-logs`. Bump `version` in `.claude-plugin/plugin.json` when you release changes.

## Codex CLI

1. If you are registering a fixed redirect URL, add these top-level settings to `~/.codex/config.toml` and register `http://127.0.0.1:43123/callback` in the Flosum Connected App. You can use a different free port if you update both settings and the Connected App.

   ```toml
   mcp_oauth_callback_port = 43123
   mcp_oauth_callback_url = "http://127.0.0.1:43123/callback"
   ```

2. Register the MCP server and complete OAuth sign-in if prompted. Use `codex mcp login flosum` if you still need to sign in.

   ```bash
   codex mcp add flosum --url '<flosum-mcp-url>'
   codex mcp login flosum
   ```

   For a pre-registered client, pass `--oauth-client-id` to `codex mcp add`. Pass `--oauth-client-secret` if the Connected App issued a secret.

3. With Node.js and npm installed, run this command from your project directory to install the release-notes skill. Add `-g` to install it for your user account.

   ```bash
   npx skills add https://github.com/flosumhub/flosum-skills.git -a codex --skill generate-release-notes
   ```

4. In Codex, run `/mcp` to check the connection, then ask for release notes for a specific Flosum deployment or branch.

## Claude on the web

1. Open **Customize → Connectors → Add → Add custom connector**. Enter a name and your full Flosum MCP server URL.
2. If you use your own OAuth client, register `https://claude.ai/api/mcp/auth_callback` in the Flosum Connected App, then enter the Client ID and the Client Secret if one was issued. Complete sign-in and enable the connector in your conversation. [Claude connector setup](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
3. Download `generate-release-notes.zip` from the **Assets** section of a [GitHub release](https://github.com/flosumhub/flosum-skills/releases).
4. Open **Customize → Skills → + → Create skill → Upload a skill** and select the ZIP. Enable the skill and ask Claude for release notes for a specific Flosum deployment or branch. [Claude skill setup](https://support.claude.com/en/articles/12512180-use-skills-in-claude)
