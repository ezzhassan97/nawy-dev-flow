# dev-flow.json

One file per workspace, at `<workspace>/dev-flow.json`, written by /dev-setup and read by every command. The
workspace is the folder holding the main clones, `scripts/dev-flow.mjs`, `.worktrees/` and this file;
`~/.nawy-dev-flow` holds its path so commands find it from any session.

```json
{
  "product": "CRM",
  "you": "Jane Doe",
  "github": { "account": "jane-company" },
  "branches": {
    "base": "main",
    "pr": "staging",
    "uat": "staging",
    "protected": ["main", "staging", "prod"],
    "pattern": "{KEY}-{n}-{Title-Words}"
  },
  "repos": [
    {
      "name": "frontend",
      "github": "Company/crm-frontend",
      "clone": "crm-frontend",
      "install": "yarn install",
      "start": "yarn dev --port {port} --strictPort",
      "port": 9000,
      "preview": true,
      "env": { "VITE_API_URL": "http://localhost:{port:backend}", "VITE_REDIRECT_URI": "http://localhost:{port}/authorize" },
      "checks": ["yarn lint", "yarn build"],
      "deployWorkflow": "deploy-staging.yml"
    },
    {
      "name": "backend",
      "github": "Company/crm-backend",
      "clone": "crm-backend",
      "install": "yarn install",
      "start": "yarn start:dev",
      "port": 3000,
      "health": "/health",
      "env": { "PORT": "{port}" },
      "checks": ["npx tsc --noEmit", "yarn lint", "yarn test"],
      "deployWorkflow": "build-staging.yml"
    },
    {
      "name": "mobile",
      "github": "Company/crm-mobile",
      "clone": "crm-mobile",
      "pr": "main",
      "checks": ["yarn lint"]
    },
    {
      "name": "migrations",
      "github": "Company/crm-db",
      "clone": "crm-db",
      "onDemand": true
    }
  ],
  "tunnels": [
    { "name": "staging MySQL", "port": 3308, "via": "ec2-user@bastion.example.com", "to": "db.internal.example.com:3306" }
  ],
  "localDb": { "name": "local MySQL", "port": 3307, "start": "brew services start mysql@8.4" },
  "startGuards": [
    { "name": "cron locks", "run": "sh scripts/hold-cron-locks.sh" }
  ],
  "migrations": {
    "repo": "migrations",
    "dir": "src/database/migrations",
    "up": "yarn migration:run",
    "down": "yarn migration:revert",
    "reviewers": ["db-owner-login"]
  },
  "health": { "out": "../product-workspace/outputs/health" },
  "db": {
    "repo": "backend",
    "driver": "mysql2",
    "env": { "host": "DB_HOST", "port": "DB_PORT", "user": "DB_USERNAME", "password": "DB_PASSWORD", "database": "DB_NAME" }
  },
  "jira": {
    "site": "https://company.atlassian.net",
    "cloudId": "…",
    "project": "CRM",
    "me": "<your Jira account id>",
    "codeReviewerField": "customfield_…",
    "developmentField": "customfield_…",
    "statuses": {
      "start": "To Do",
      "review": "Code Review",
      "uat": ["Product UAT", "Ready for Re-test"],
      "passed": "Ready for Deployment",
      "returned": "Returned for Fix"
    }
  },
  "review": {
    "github": ["lead-login"],
    "removeAutoReviewers": true,
    "jira": "<the reviewer's Jira account id>",
    "slack": { "userId": "U…", "name": "Lead Name" }
  },
  "staging": {
    "app": "https://app.staging.example.com",
    "health": "https://api.staging.example.com/health",
    "access": "How to get access when it answers 403, e.g. the IP whitelist tool and who to ask"
  },
  "rules": [
    "Database schema changes: stop and ask me, then the tech lead, before writing one."
  ]
}
```

| Key | Read by | Meaning |
|---|---|---|
| `github.account` | all | the `gh` login that sees the company's repos; every GitHub command runs with `GH_TOKEN=$(gh auth token --user <account>)` in the same shell |
| `branches.base` | script | new branches start from the latest `origin/<base>` |
| `branches.pr` | dev-end | PRs go into this branch (a repo's own `pr` wins) |
| `branches.uat` | script, uat | what the staging deploy runs; UAT copies are made from it |
| `branches.protected` | dev-end | never pushed to, never merged into |
| `branches.pattern` | dev-start | `{KEY}` the Jira project key, `{n}` the story number, `{Title-Words}` the title, hyphenated |
| `repos[].name` | all | short name; copies are `.worktrees/<folder>-<name>` |
| `repos[].base`, `repos[].pr` | script, dev-end | this repo's own start branch and PR branch when they differ from `branches` (e.g. a mobile app whose PRs go to `main`) |
| `repos[].onDemand` | script | not copied at /dev-start; `node scripts/dev-flow.mjs add <folder> <name>` adds it when the work needs it (e.g. the repo that owns the migrations) |
| `repos[].clone` | script | the main clone's folder in the workspace; never switch its branch (other sessions use it) |
| `repos[].install` | script | run once in each new copy |
| `repos[].start` | script, dev-start | starts the app; `{port}` is filled in |
| `repos[].port` | script | base port; copies get base+1, base+2, … |
| `repos[].preview` | script | gets a start button in `.claude/launch.json` (the app's browser pane) |
| `repos[].envFile` | script | default `.env`; copied from the main clone into each copy |
| `repos[].env` | script | keys rewritten in a copy's env file; `{port}` this repo's port, `{port:<name>}` another's |
| `repos[].checks` | dev-end | must pass before pushing |
| `repos[].health` | dev-start | a path that answers 200 when the app is up |
| `repos[].deployWorkflow` | uat-start | the GitHub Actions workflow that deploys `branches.uat`; optional |
| `tunnels` | script | SSH tunnels the local apps need: local `port`, through `via`, to `to`. Bastion unreachable and the host routed through the VPN → the script forwards the same local port straight through the VPN (`"vpn": false` turns that off) |
| `localDb` | script, dev-start | optional: a database on this computer that new copies use (point the backend's DB keys at it in `repos[].env`); `start` is how to start it when it is down |
| `startGuards` | script | optional: commands run at every /dev-start before the apps start, e.g. holding the scheduled jobs' locks so a local backend never runs them against shared data; a failure means don't start the backend |
| `migrations` | dev-start, dev-end | optional: the repo (one of `repos`, usually `onDemand`) and folder where schema changes are written, the commands that apply and undo them on the **local** database only, and who reviews that PR. No `migrations` → a schema change stops the work and goes to the tech lead |
| `health.out` | dev-health | where /dev-health writes its reports (default `<workspace>/outputs/health`) |
| `jira.developmentField` | dev-end | the story's Development field (the branches and PRs GitHub for Jira links); null if the site has none |
| `db` | script `sql` | optional; read data for UAT with the main clone's driver (`mysql2` or `pg`) and env keys |
| `jira.*` | dev-start, dev-end, uat | the site, project, you, the Code Reviewer field (null if the project has none), the statuses each step moves to |
| `review.*` | dev-end | who reviews: GitHub logins, whether to remove CODEOWNERS auto-added reviewers, their Jira id, their Slack DM |
| `staging.*` | uat | the deployed app, a health URL, and what to do when access is blocked |
| `rules` | all | the user's own rules, in plain sentences; every command follows them |
