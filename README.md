<p align="center">
  <strong>SWEny E2E</strong>
</p>

<p align="center">
  Agent-driven end-to-end browser tests against a deployed app — no Playwright scripts. The agent figures out the DOM.
</p>

---

This is the **agentic E2E preset** for [SWEny](https://github.com/swenyai/sweny). It runs an E2E workflow YAML against a deployed environment, with [`agent-browser`](https://www.npmjs.com/package/agent-browser) pre-installed and a screenshot artifact uploaded after every run (success or failure).

For the generic engine wrapper that runs any workflow YAML, see [`swenyai/sweny@v5`](https://github.com/swenyai/sweny). For the SRE triage preset, see [`swenyai/triage@v1`](https://github.com/swenyai/triage).

## How it differs from a Playwright suite

- **No selectors, no fixtures, no test files.** You write a workflow YAML describing what to test in natural language. The agent reads the live DOM (via `agent-browser`'s accessibility tree) and decides what to click.
- **Self-healing.** When the UI changes, the agent adapts. There's nothing to keep in sync with `data-testid` attributes.
- **Screenshots are first-class.** The action uploads everything in `screenshots-path` after the run, even on failure, so you always have a visual trail.

## Usage

```yaml
name: E2E UAT

on:
  workflow_run:
    workflows: ["Deploy to Staging"]
    types: [completed]

jobs:
  e2e:
    runs-on: macos-latest
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v4
      - uses: swenyai/e2e@v1
        with:
          workflow: .sweny/e2e/uat.yml
          base-url: https://staging.example.com
          claude-oauth-token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
        env:
          # Anything your test workflow needs for provisioning, auth, cleanup, etc.
          AUTH0_M2M_CLIENT_ID: ${{ secrets.AUTH0_M2M_CLIENT_ID }}
          AUTH0_M2M_CLIENT_SECRET: ${{ secrets.AUTH0_M2M_CLIENT_SECRET }}
```

Generate a starter workflow with `sweny e2e init` (in a checkout of your repo with the SWEny CLI installed) and commit it under `.sweny/e2e/`.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `workflow` | yes | — | Path to the E2E workflow YAML file. |
| `claude-oauth-token` | one of these | — | Claude Code OAuth token. Doesn't consume API credit. |
| `anthropic-api-key` | one of these | — | Anthropic API key for Claude. |
| `base-url` | no | — | Base URL of the app under test. Exposed to the workflow as `BASE_URL`. |
| `cli-version` | no | `latest` | Version of `@sweny-ai/core` to install. |
| `agent-browser-version` | no | `latest` | Version of `agent-browser` to install. |
| `node-version` | no | `24` | Node.js version. |
| `working-directory` | no | `.` | Working directory to run the workflow from. |
| `screenshots-path` | no | `results/` | Path (relative to `working-directory`) where the workflow writes screenshots. Uploaded after the run. |
| `artifact-name` | no | `e2e-screenshots` | Name of the uploaded artifact. The job's run id is appended for uniqueness. |
| `artifact-retention-days` | no | `14` | How long to retain the screenshots artifact. |

You must provide either `claude-oauth-token` or `anthropic-api-key`.

## What the action does

1. Sets up Node.js (default `24`).
2. Installs `@sweny-ai/core` (which ships the `sweny` CLI) and `agent-browser`.
3. Runs `agent-browser install` to set up the browser binaries.
4. Sets `BASE_URL` (and your auth token) in the environment.
5. Executes `sweny workflow run <workflow>`.
6. After the run — **always**, even on failure — uploads anything under `screenshots-path` as a workflow artifact.

## Writing your test workflow

Inside your workflow YAML, agent nodes drive the browser by shelling out to `agent-browser` (`start`, `click`, `type`, `screenshot`, `key`, `evaluate`, …). The agent reads the accessibility tree to figure out which element to interact with, so you describe the test in natural language and let the agent translate.

A minimal example:

```yaml
id: smoke-test
name: Smoke Test
entry: login

nodes:
  login:
    name: Sign in
    instruction: |
      Open the app at $BASE_URL/login. Sign in with the test credentials in
      $TEST_USER_EMAIL / $TEST_USER_PASSWORD. Verify the dashboard loads.
      Take a screenshot named "01-dashboard.png" in the results/ directory.

  create-thing:
    name: Create a thing
    instruction: |
      From the dashboard, click "New thing". Fill in the form with sensible
      values. Submit it. Verify the thing appears in the list.
      Take a screenshot named "02-thing-created.png".

edges:
  - from: login
    to: create-thing
```

See the [SWEny docs](https://docs.sweny.ai) for full E2E workflow patterns and guidance on prompt engineering for agentic browser drivers.

## Runner choice

E2E browser-driving workflows generally need a runner with a working desktop environment. `macos-latest` and `ubuntu-latest` both work — pick whichever matches your app's expected target. We default examples to `macos-latest` because it gives you a closer-to-real Safari/Chrome rendering surface.

## Passing extra environment variables

Anything in the calling job's `env:` block (or step `env:`) is visible to the workflow. Use this to pass auth tokens, feature flags, M2M client credentials, or anything else your test scenarios need:

```yaml
- uses: swenyai/e2e@v1
  with:
    workflow: .sweny/e2e/uat.yml
    base-url: https://staging.example.com
    claude-oauth-token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
  env:
    TEST_USER_EMAIL: ${{ secrets.E2E_USER_EMAIL }}
    TEST_USER_PASSWORD: ${{ secrets.E2E_USER_PASSWORD }}
    AUTH0_M2M_CLIENT_ID: ${{ secrets.AUTH0_M2M_CLIENT_ID }}
    AUTH0_M2M_CLIENT_SECRET: ${{ secrets.AUTH0_M2M_CLIENT_SECRET }}
```

## See also

- **[`swenyai/sweny@v5`](https://github.com/swenyai/sweny)** — generic engine wrapper. Run any SWEny workflow YAML on CI.
- **[`swenyai/triage@v1`](https://github.com/swenyai/triage)** — autonomous SRE triage preset.
- **[`agent-browser`](https://www.npmjs.com/package/agent-browser)** — accessibility-tree based browser automation that agents drive via shell.
- **[docs.sweny.ai](https://docs.sweny.ai)** — full documentation.
- **[marketplace.sweny.ai](https://marketplace.sweny.ai)** — community workflow catalog.

## License

[MIT](LICENSE)
