# AppSpike CLI

Manage a project's AppSpike Remote Config template from the terminal and CI. For macOS and Linux. Windows `Soon`

[Docs](https://appspike.dev/docs/cli/) · [Latest release](https://github.com/pydetech/appspike-cli-dist/releases/latest)

## Install

With Homebrew, on macOS and Linux:

```bash
brew install pydetech/appspike/appspike
```

Without Homebrew, download the file for your system from the [latest release](https://github.com/pydetech/appspike-cli-dist/releases/latest). The program is one file and needs nothing else installed. The [install steps](https://appspike.dev/docs/cli/#install) say how to check the file and put it on your path.

To update:

```bash
brew upgrade appspike
```

Without Homebrew, download the latest release again.

## First steps

1. Sign in, with the Google account you use for the dashboard. Your browser opens to approve it.

   ```bash
   appspike login
   ```

2. Choose the project, at the root of your repo.

   ```bash
   appspike init
   ```

   It writes `appspike.json` and offers to save the project's template to a file. Answer `y`. Enter alone means no, and `appspike remoteconfig:publish` then has no file to publish.

3. Print a summary of the template.

   ```bash
   appspike remoteconfig:get
   ```

4. Edit the template file, then publish it.

   ```bash
   appspike remoteconfig:publish
   ```

The [docs](https://appspike.dev/docs/cli/#commands) list the Remote Config commands and their flags.

## CI

A CI job uses a CLI token instead of a sign-in. An Owner or Admin creates it on the dashboard's Projects page, for Remote Config. Choose the level **Publish** when the job publishes or rolls back, and **Read** when it only reads. Keep the token in your CI system's secrets, never in the repo, and give it to the job as `APPSPIKE_TOKEN`.

This GitHub Actions job publishes the template file when it changes on `main`:

```yaml
name: Publish Remote Config
on:
  push:
    branches: [main]
    paths: [remoteconfig.template.json]
jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install the AppSpike CLI
        run: |
          curl -fL -o appspike https://github.com/pydetech/appspike-cli-dist/releases/latest/download/appspike_linux_amd64
          chmod +x appspike
      - name: Publish
        run: ./appspike remoteconfig:publish
        env:
          APPSPIKE_TOKEN: ${{ secrets.APPSPIKE_TOKEN }}
```

The repo must hold both `appspike.json` and the template file it names. `appspike remoteconfig:publish` takes no file name and stops without them.

A job has no terminal to ask in, so a command that would ask stops and changes nothing, unless you pass `--force`. A rollback always needs it. A publish needs it only when it would lose unpublished changes made in the dashboard, remove every parameter or change a published parameter's type.

## Coming from the Firebase CLI

| Firebase CLI | AppSpike CLI |
|---|---|
| `firebase login`, `firebase logout` | `appspike login`, `appspike logout` |
| `firebase init` | `appspike init` |
| `firebase use`, `--project` | The project in `appspike.json`, `--project` |
| `firebase remoteconfig:get` | `appspike remoteconfig:get` |
| `firebase remoteconfig:versions:list` | `appspike remoteconfig:versions:list` |
| `firebase remoteconfig:rollback` | `appspike remoteconfig:rollback` |
| `firebase deploy --only remoteconfig` | `appspike remoteconfig:publish` |
| A service account, or a `firebase login:ci` token, in CI | A CLI token in `APPSPIKE_TOKEN` |
| `firebase remoteconfig:rollouts:…`, `firebase remoteconfig:experiments:…` | No command |

Some of these work differently. Read [what works differently](https://appspike.dev/docs/cli/#firebase-differences) before you move a CI job.

## Privacy

The CLI sends AppSpike:

- **When you sign in:** your computer's name, its operating system and the CLI's version.
- **When a command ends:** which command ran and how it ended, the organization and project, whether it used a sign-in or a CLI token, the CLI's version, the operating system, and whether you or an AI assistant ran it.
- **When an AI assistant uses `appspike mcp`:** one record when it connects and one for each tool it calls, with the name of the assistant's program. For a publish, the record also says where the template came from and, if it was held back, why.

These records never contain your name, your files, your template or your conversation with the assistant.

At most once a day, and only when it runs in a terminal, the CLI asks GitHub for the latest release. GitHub then sees your computer's IP address. This never happens in CI.

The [Privacy Policy](https://appspike.dev/privacy/#cli) has the details.

## License

The AppSpike CLI is proprietary and free to use with AppSpike. See [LICENSE](LICENSE).
