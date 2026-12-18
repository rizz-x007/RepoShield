# Deploy RepoShield to Vercel

1. Put the contents of this folder in a GitHub repository you control.
2. In Vercel, choose **New Project**, connect GitHub, and import that repository.
3. Keep the project root as the directory containing `vercel.json`. No build command or environment variables are required for this prototype.
4. Deploy, then open the generated URL and test the code scanner with synthetic examples.

`vercel.json` routes the static UI to `public/` and the `/api/*` requests to the Node function in `api/index.js`. The same request handler also powers local `npm start`.

## Hosted prototype limits

- Vercel Functions are stateless between invocations. The current scan history and finding workflow are held in process memory, so history may disappear or differ between requests and deployments. Persistent multi-user history needs a database.
- Hosted request bodies are capped at 4 MB to fit typical serverless request limits. Use small ZIPs or individual files.
- GitHub URL scans rely on the function runtime having `git` and outbound access to GitHub. If that scan fails in the deployed runtime, use ZIP upload or paste code; the local Git pre-push kit remains local-only.
- This prototype has no authentication or rate limiting. Treat the public deployment as a demonstration; do not expose it to untrusted traffic until access controls and abuse limits are added.
- Never upload real credentials for a demo. Scan results are heuristic and need human review.
