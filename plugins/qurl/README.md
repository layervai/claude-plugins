# qURL plugin for Claude Code

Share an app running on your machine privately, straight from Claude Code, with
qURL™: no deploy, no account, no API key, no signup. Install the plugin with two
commands in a Claude Code session:

```text
/plugin marketplace add layervai/claude-plugins
/plugin install qurl@layerv
```

## Install or update the CLI yourself

Claude can use the qURL CLI but cannot install or update it. If you already
have a compatible CLI, skip this step. For publishing, use 4.0.0 or later.
The file guide requires 4.3.0 or later.

**macOS and Linux** — Run this block yourself in a terminal. It removes
group and other write access from the four directories listed in the
`chmod` command. It downloads and runs LayerV's installer over HTTPS.
The installer checks the binary against the release checksums.

```bash
(umask 022 && mkdir -p "$HOME/.local/bin" "$HOME/.local/state" "$HOME/.config") &&
  chmod go-w "$HOME/.local" "$HOME/.local/bin" "$HOME/.local/state" "$HOME/.config" &&
  installer=$(mktemp) &&
  curl -fsSL --retry 3 --proto '=https' -o "$installer" \
    https://raw.githubusercontent.com/layervai/qurl-integrations/main/scripts/install.sh &&
  INSTALL_DIR="$HOME/.local/bin" sh "$installer" &&
  rm -f "$installer" &&
  export PATH="$HOME/.local/bin:$PATH" &&
  qurl --version
```

**Windows** — Download the [latest release](https://github.com/layervai/qurl-integrations/releases/latest)
for your CPU. Extract `qurl.exe` and add its folder to your user `PATH`.

Check `qurl --version` in the terminal where you start Claude Code. If needed,
add `~/.local/bin` to your shell profile and restart Claude Code.
Then ask Claude to share your app with a named recipient.

## Remove the optional workflow note

Claude saves this note only if you ask. To remove it, ask Claude to
“forget the saved qURL workflow.” You can also delete only the
`qurl-workflow.md` note and its link in the memory index yourself.
Preserve other memory and app records. Verify that both the note and
the link are gone. You do not need the CLI to remove the note.

## What it adds

| Command | What it does |
|---|---|
| `qurl` skill (`/qurl:qurl`) | The qURL agent skill. Claude uses it on its own whenever you want to share, publish or open something with qURL. |
| `/qurl:share [who]` | Share the app you're working on privately: email invitations, email sign-in, review, approved passkeys or a contract. Asks who it's for. |
| `/qurl:approve [who or what] [CRID]` | Decide a waiting request: a verified email (review), a passkey's approval details, a contract entitlement from your backend, or a six-digit code. Never by name. |
| `/qurl:access [change] [CRID]` | See who is invited and who has access; invite more addresses, resend, remove someone, or change the mode. |

The commands load only when you type them, so they add almost nothing to a
session's context.

### Private access modes

| Mode | Who can open it |
|---|---|
| `invite_only` | Only the email addresses you invite. Strangers can't ask. |
| `email_capture` | Anyone who verifies an email address; you receive each one. |
| `review` | People verify an email and ask; you approve each one. |
| `keys` | Passkeys you approve one by one. |
| `contract` | People your own backend entitles (a purchase, a subscription). |

Email verification proves control of a mailbox, not who someone is. The modes
need a `qurl` CLI whose `qurl publish --help` lists `--access`, and a qURL
service with private access turned on. Where either is missing, Claude says so
and shares nothing; it never falls back to a public share or six-digit codes.

## Updates

Claude Code installs a new copy only when the plugin's version changes. Third-party
marketplaces don't update on their own by default: run
`/plugin marketplace update layerv`, or turn on auto-update for `layerv` under
**Marketplaces** in `/plugin`.

## Keeping the bundled skill current (maintainers)

`skills/qurl/SKILL.md` is a copy of the skill served at
<https://layerv.ai/skills/qurl/SKILL.md>, with the reviewed `scripts/directory-skill.patch` applied. The patch removes
runtime instruction downloads and CLI installation steps. It adds instructions for removing the saved note. The served file is the
source of truth: never edit the copy here. The `check` workflow compares the two every day
and fails while they differ. To
update it:

1. Copy the served skill, policy reference and file-sharing guide, apply `scripts/directory-skill.patch`
   in a temporary directory, then copy all three patched files into the plugin:

   ```bash
   source_dir="$(mktemp -d)"
   mkdir -p "$source_dir/references"
   curl -fsSL https://layerv.ai/skills/qurl/SKILL.md -o "$source_dir/SKILL.md"
   curl -fsSL https://layerv.ai/skills/qurl/references/access-policies.md -o "$source_dir/references/access-policies.md"
   curl -fsSL https://layerv.ai/guides/share-a-file-from-the-terminal.md -o "$source_dir/references/share-a-file-from-the-terminal.md"
   git -C "$source_dir" apply < scripts/directory-skill.patch &&
     cp "$source_dir/SKILL.md" plugins/qurl/skills/qurl/SKILL.md &&
     cp "$source_dir/references/access-policies.md" plugins/qurl/skills/qurl/references/access-policies.md &&
     cp "$source_dir/references/share-a-file-from-the-terminal.md" plugins/qurl/skills/qurl/references/share-a-file-from-the-terminal.md
   ```

2. Raise `version` in `.claude-plugin/plugin.json` in the same PR, or people who
   installed the plugin keep the old copy (the `check` workflow refuses a PR that
   changes the plugin without a higher version). Use a patch version for a new
   copy of the skill or a wording change, a minor version for a new command, and a
   major version when a command is removed or renamed. The version lives only in
   `plugin.json`, never in the marketplace entry.
3. If the skill's rules changed, check that `/qurl:share`, `/qurl:approve` and
   `/qurl:access` (in `skills/share`, `skills/approve` and `skills/access`) still
   agree with them.
4. Run `claude plugin validate --strict .` from the repository root.

Any other change to the plugin's files also needs a new version to reach people.

## Requirements and data handling

Sharing a local app requires local command execution on the computer running
that app. You install the CLI yourself. The computer and app must stay running while shared.
A cloud session cannot reach an app on your computer through this plugin alone.

The plugin bundles the main skill, private policy reference and file guide.
For file sharing, you must already have a server that serves only the
selected file on 127.0.0.1. The plugin does not start a file server.
Updates to those instructions arrive through plugin releases; the installed
plugin does not download behavioral instructions at runtime. CLI setup
downloads the official installer from `raw.githubusercontent.com/layervai/`
and release binaries and checksums from `github.com/layervai/qurl-integrations`.

The CLI creates a device identity on the publisher computer. It sends resource
and access-management requests to LayerV. Email modes send the recipient email
addresses the publisher supplies; verification and access records are processed
by LayerV. Email capture and review disclose the consumer's verified email to
the publisher. Public app names must contain no secrets or recipient details.
Access records, including verified email addresses and enrolled invitations,
can be retained longer than 30 days; they have no fixed automatic deletion
deadline. Expiry of access does not mean deletion of its records.
Access links and invitation tokens are credentials; do not put them in public
messages or logs. The plugin has no MCP server.

Read LayerV's [privacy policy](https://layerv.ai/privacy) and
[terms](https://layerv.ai/terms). For support, use
[LayerV support](https://layerv.ai/contact).
