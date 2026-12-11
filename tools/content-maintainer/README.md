# Content Maintainer setup prerequisites

The setup script validates prerequisites and installs the four-hour Codex
automation. It does not install operating-system tools or Python packages.

## Required tools

- Git
- Python 3.10 or newer with a repository-local `.venv` (Requests 2.33.0 requires Python 3.10+)
- `jq`
- Codex CLI, logged in with `codex login`
- `glab`, authenticated to `cd.splunkdev.com`
- Codex with local automations and this repository opened as a project

On macOS, install the command-line dependencies and create the Python
environment:

```bash
brew install jq glab python@3.11
"$(brew --prefix python@3.11)/bin/python3.11" -m venv --clear .venv
.venv/bin/python -m pip install -r requirement.txt
glab auth login --hostname cd.splunkdev.com
codex login
```

Ghost CLI and Jira CLI are not required.

## Required service access

- Codex Atlassian connection authenticated to `https://splunk.atlassian.net`
  with access to the configured Jira project and linked Confluence content
- Jira permission to read the configured project and Confluence. Jira write
  permission is needed only when `jira.read_only` is `false`.
- GitLab permission to read the content-discovery project, push branches, create
  merge requests, and assign the configured reviewers
- A Master SignalBuddy `us0` token with permission to read, create, update, and
  export supported content objects; remote deletion is not supported

## Required local files

Create and review the ignored local configuration:

```bash
cp configs/content-maintainer.example.yaml configs/content-maintainer.local.yaml
```

Put the Master SignalBuddy token on one line in the ignored repository-root
`.token` file, then restrict access to it:

```bash
chmod 600 .token
```

Do not commit either local file or place credentials in YAML configuration.

## Configure and verify

Open the repository as a local Codex project and configure the Atlassian
connection in Codex. From the repository root, run:

```bash
./tools/scripts/configure-content-maintainer --check-only
./tools/scripts/configure-content-maintainer
```

The first command performs read-only prerequisite checks. The second command
also configures the tracked pre-commit hook and creates or updates one active
`Content Maintainer` Codex automation for this project. The automation runs
every four hours.

Set `jira.read_only: true` in the ignored `configs/content-maintainer.local.yaml`
to keep Jira reads enabled while suppressing every Jira comment, transition, or
other Jira write. The maintainer can still process tickets and deliver GitLab
merge requests under the separate GitLab write policy.

Run the setup command again after pulling changes to the repository-owned
automation definition. Unique run logs and the non-overlapping run lock are
stored under `tools/content-maintainer/.state/` and remain ignored by Git. The
workflow does not store per-ticket lifecycle or processed-ticket state locally.
