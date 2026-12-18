# RepoShield

RepoShield is a local-first secret-scanning prototype for source code and GitHub repository snapshots. It helps developers find credential-like values, review redacted findings, and follow a practical response workflow before secrets spread through Git history.

> **Prototype notice:** RepoShield uses pattern matching and heuristics. A finding does not prove that a credential is valid, and a clean scan does not prove that a repository contains no secrets. Review results manually and rotate any real exposed credential.

**Live demo:** [reposhield-five.vercel.app](https://reposhield-five.vercel.app/)  
**GitHub:** [rizz-x007/RepoShield](https://github.com/rizz-x007/RepoShield)

## What it does

- Scan pasted source code, selected files, ZIP snapshots, and public GitHub repository URLs.
- Detect common token, password, database connection string, private-key, cloud credential, and high-entropy patterns.
- Show file paths and line numbers, classify findings by severity, and redact matched values in results.
- Track findings through a response workflow: contain the credential, remove it from source, clean Git history, and verify rotation.
- Review scan history and download JSON reports.
- Download a local Git pre-push protection kit for scanning added lines before they are pushed.

Detection is based on configured rules and context. High-entropy strings are heuristic signals and can be false positives. RepoShield does not verify credentials with providers, revoke them, or replace GitHub secret scanning, branch protections, or code review.

## Requirements

- Node.js 20 or later
- npm (included with Node.js)
- Git installed if you want to use public GitHub repository scanning locally or install the pre-push kit

## Run locally

### Windows: Command Prompt or PowerShell

```powershell
git clone https://github.com/rizz-x007/RepoShield.git
cd RepoShield
npm start
```

### macOS or Linux

```bash
git clone https://github.com/rizz-x007/RepoShield.git
cd RepoShield
npm start
```

Then open [http://localhost:4173](http://localhost:4173). Keep the terminal window open while using the app. Press `Ctrl+C` in that window to stop the server.

This project currently has no external npm packages to install. `npm start` runs `node server.js` directly.

## Use RepoShield

1. Open the app at `http://localhost:4173`.
2. Choose a scanner from the left navigation.
3. For a code scan, paste source or load the synthetic demo, then select **Scan code**.
4. For a repository snapshot, enter a public GitHub URL or choose source files / a ZIP archive, then start the scan.
5. Review file, line, category, severity, and redacted evidence. Treat every result as a lead to investigate.
6. Use the finding workflow to record remediation steps. Rotate real credentials with the issuing provider and remove them from Git history where needed.
7. Export a JSON report or review scan history where available.

Do not use live credentials for demonstrations. Use synthetic examples instead.

## GitHub repository scanning

RepoShield supports public repositories only; it does not access private repository credentials. Repository scans may be limited by GitHub API quotas, repository size, network availability, and the hosting runtime. If a GitHub URL scan does not complete, try a small ZIP snapshot or scan selected files instead.

The Vercel demo is a prototype. Hosted GitHub scanning depends on the currently deployed API code and runtime behavior; the live deployment may not include the latest changes from this repository.

## Git pre-push protection

The **Git Protection** page provides a downloadable kit and setup instructions. The hook runs on your machine and checks added lines in outgoing commits. Test it in a disposable repository with synthetic values before relying on it. Git hooks can be bypassed, so pair them with server-side secret scanning and branch protection for important repositories.

## Project structure

```text
RepoShield/
├── api/
│   └── index.js        # Vercel API entry point
├── public/
│   ├── fonts/          # Self-hosted interface fonts
│   ├── app.js          # Browser interface and client behavior
│   └── index.html      # Application page and styles
├── server.js           # Local Node.js server and scan routes
├── vercel.json         # Vercel routes and build configuration
├── package.json        # Node version and npm start script
└── DEPLOY.md           # Deployment notes and hosted limitations
```

## Deployment on Vercel

1. Push the project files to a GitHub repository.
2. In Vercel, select **Add New → Project** and import the repository.
3. Set the **Root Directory** to the folder containing `vercel.json`.
4. Keep the Node preset and the repository's `vercel.json` routing configuration. No build command or environment variables are currently required.
5. Deploy and verify the app with synthetic code and a small public repository or ZIP.

See [`DEPLOY.md`](DEPLOY.md) for deployment details and limitations.

## Privacy and deployment limitations

- The local server binds to `127.0.0.1`; local scans run on your computer.
- Scan history and workflow state are held in memory. They are not durable storage and may disappear when the process restarts or a serverless request reaches a different instance.
- The hosted API limits request bodies. Use small ZIP files or individual source files.
- The hosted prototype has no authentication or rate limiting. Treat a public deployment as a demonstration and avoid sending sensitive source code or real credentials to it.
- RepoShield does not execute scanned files.
- Do not commit `.env` files, tokens, passwords, or private keys to this repository.

## Troubleshooting

### `npm` is not recognized

Install Node.js 20 or later, close and reopen the terminal, then check:

```powershell
node --version
npm --version
```

### Port 4173 is already in use

Stop the other process using that port, then run `npm start` again.

### GitHub scan fails

Confirm that the URL is a public GitHub repository and that Git/network access is available. GitHub rate limits and serverless runtime limits can also prevent a scan. Try a ZIP snapshot or individual files.

### The deployed app does not match the latest code

Confirm the latest commit is on the branch connected to Vercel, then trigger a new deployment from that commit.

## Contributing

Issues and pull requests are welcome. For a substantial change, open an issue first to discuss the proposed behavior. Use synthetic credentials in examples and tests, and never submit real secrets in an issue or pull request.

## License

See [`LICENSE`](LICENSE) for the license terms.
