# Synthetix Docs (AWS AI for Bharat Hackathon)

Synthetix Docs is a hackathon prototype built for the **AWS AI for Bharat Hackathon** (Phase 2 shortlist). It pairs a React web workspace, an AWS Serverless backend, and a VS Code extension to generate architecture documentation, security findings, multilingual chat answers (14 Indian languages), and audio walkthroughs for source code.

> **Deployment status:** This project is **not deployed publicly**. Live AI generation, audio synthesis, authentication, and persistence require deploying to your own AWS account.

## Security Notice

Earlier commits in this repository's git history contained `.env` files. Those files are no longer tracked in the current tree, and build artifacts (`node_modules/`, `.serverless/`, `out/`, `*.vsix`) have been removed from tracking and ignored. Before using this repository with any active account or making further public releases:

1. **Rotate/revoke** any AWS credentials that were previously committed in `.env`.
2. Purge the historical commits separately (e.g., with `git filter-repo` or BFG) after rotation.

## Architecture

- `frontend/` — React 19 + Vite 7 SPA with Monaco Editor, Mermaid/`@xyflow/react` diagrams, localization (`frontend/src/utils/translations.js`), Bhasha-Chat, Security/Governance panels, and optional Cognito auth via AWS Amplify.
- `serverless-backend/` — AWS Lambda handlers (`handler.js`) managed by Serverless Framework (`serverless.yml`) and a local HTTP shim (`local-runner.js`). Calls Amazon Bedrock (`amazon.nova-pro-v1:0`, `amazon.nova-lite-v1:0`), Amazon Polly, Amazon Translate, Amazon Comprehend, DynamoDB, S3, and Lambda.
- `vscode-extension/` — TypeScript VS Code extension (`synthetix-docs-maker`) that calls a local backend at `http://localhost:8000/api/generate-wiki`.
- `docs/` — Hackathon presentation, PDF, protocol notes, and project blueprint (`PROJECT_BLUEPRINT.md`).

## What Works Locally vs. Requires AWS

| Capability | Locally (no AWS account) | Requires your own AWS account |
| --- | --- | --- |
| Build `frontend`, compile `vscode-extension`, syntax-check `serverless-backend` | Yes | No |
| Browse UI, editor, localization, and mock fallbacks in `frontend` | Yes | No |
| Live wiki generation, Bhasha-Chat, security scan, orchestration | No | Yes (Amazon Bedrock, Comprehend) |
| Audio walkthrough synthesis | No | Yes (Amazon Translate, Polly) |
| Cognito login and DynamoDB profile/history persistence | No | Yes (Cognito, DynamoDB, S3) |
| VS Code extension AI doc generation | Calls `localhost:8000` | Yes (backend needs AWS credentials) |

## Local Setup

### Prerequisites

- Node.js 20 or 22 (and `npm`)
- Optional: AWS account with access to Bedrock, Polly, Translate, Comprehend, DynamoDB, S3, and Cognito in `us-east-1`

### 1. Frontend

```bash
cd frontend
cp .env.example .env.local
npm ci
npm run dev
```

For a production bundle:

```bash
npm run build
```

See `frontend/.env.example` for `VITE_API_URL`, `VITE_COGNITO_USER_POOL_ID`, and `VITE_COGNITO_CLIENT_ID`. `frontend/src/components/BhashaChat.jsx`, `WikiViewer.jsx`, and `AudioPlayer.jsx` read `VITE_API_URL` and default to `http://localhost:8000`.

### 2. Serverless Backend (Local Runner)

```bash
cd serverless-backend
cp .env.example .env
# Fill in your own AWS credentials in .env (do not commit .env)
npm ci
node local-runner.js
```

Note: `local-runner.js` exposes `/api/chat`, `/api/audio`, `/api/generate-wiki`, and `/api/scan` on `PORT` (default `8000`). The remaining handlers in `handler.js` (`getProfile`, `saveProfile`, `orchestrator`, `contentAdapter`, `governanceHandler`, `webhookHandler`) are wired for API Gateway/Lambda via `serverless.yml`.

See `serverless-backend/.env.example` for all environment variables referenced in the code (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, `AWS_REGION`, `PORT`, `SLS_STAGE`, `STORAGE_BUCKET_NAME`, `AWS_LAMBDA_FUNCTION_NAME`, `GITHUB_WEBHOOK_SECRET`).

### 3. VS Code Extension

```bash
cd vscode-extension
npm ci
npm run compile
```

Open `vscode-extension/` in VS Code and press `F5` to launch the Extension Development Host. See `vscode-extension/README.md` for usage.

## Documentation

- [docs/PROJECT_BLUEPRINT.md](docs/PROJECT_BLUEPRINT.md)
- [docs/AWS_AI for Bharat.pdf](docs/AWS_AI%20for%20Bharat.pdf)
- [docs/AWS_AI for Bharat.pptx](docs/AWS_AI%20for%20Bharat.pptx)
- [docs/The Synthetix Protocol and the Futu.txt](docs/The%20Synthetix%20Protocol%20and%20the%20Futu.txt)

## License

MIT — see [LICENSE](LICENSE).
