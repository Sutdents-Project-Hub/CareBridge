# CareBridge

CareBridge is a trilingual, role-aware communication assistant for everyday dementia care. It helps caregivers find respectful words and helps families prepare a fact-based handoff.

[繁體中文](README.zh-TW.md) · [Try the live demo](https://carebridge-neon.vercel.app) · [WAICY presentation (PDF)](docs/LLM_High_CareBridge.pdf) · [editable slide source and assets](docs/waicy-deck-source/)

## Overview

Choose a caregiver role, response language, and level of detail; describe a situation; then review practical communication suggestions, a phrase to try, and any questions or reasons to seek human help. The family-summary tool organizes facts you enter into an English or Traditional Chinese draft and asks you to review it before copying.

CareBridge supports everyday communication. It is not a medical, diagnosis, medication, or emergency service. Do not enter real names or sensitive care details; use fictional examples in the public demo.

## Try the demo

- [Open the live demo](https://carebridge-neon.vercel.app) and choose a role and language.
- [Compare saved replies by role](https://carebridge-neon.vercel.app/compare). These are captured examples; **Try this role** opens an editable draft, and **Send** requests a new model reply.
- Try the family-summary form with fictional details. Check the draft before copying or exporting it.

The public demo was checked anonymously on November 27, 2026, including a ten-turn fictional conversation. This records an agent-operated demonstration, not field research or a reliability study. See [Section O of the evidence log](docs/evidence-log.md).

![CareBridge comparing suggestions for three care roles in the same fictional case](docs/waicy-deck-source/assets/shot-roles.png)

## Features

- Three distinct profiles: a new caregiver, an experienced caregiver, and a family member.
- English, Traditional Chinese, and Indonesian chat, with concise or detailed replies and scenario prompts.
- Follow-up questions, respectful phrasing, and reminders to contact an appropriate professional or local emergency service when a situation is urgent or beyond the assistant's role.
- A browser-based family summary that separates the reported event, observations, actions taken, outcome, and items to confirm. It preserves entered facts and marks missing information for review.
- User-initiated JSON and readable HTML conversation exports.
- A role-comparison page with saved model replies and links to try the same case interactively.

## How it works

The Next.js web app sends the chat context needed for a reply from its server route to the OpenAI Responses API. The API key stays in the server environment, and requests use `store: false`; the provider still receives the submitted chat content under its own service policies. Chat history exists in the browser session and is cleared on reload; CareBridge has no sign-in or care-record database. The family summary is generated in the browser from the fields you enter and is not automatically sent or shared. It can be used without model access.

The profiles shape response style; they do not verify identity or grant access. Model replies can be wrong, and the English and Indonesian content has not received native-speaker review. The app does not replace professional care. See [privacy and safety](docs/security-and-privacy.md) and [architecture](docs/architecture.md).

## Quick start

Use Node.js 24 and pnpm 10.33.0. Run the following commands from the repository root.

```bash
cd web
pnpm install --frozen-lockfile
pnpm dev --hostname 127.0.0.1 --port 3206
```

Open [http://127.0.0.1:3206](http://127.0.0.1:3206) or [the role comparison](http://127.0.0.1:3206/compare). For live replies, copy [`web/.env.example`](web/.env.example) to `web/.env.local`, set `OPENAI_API_KEY` and `OPENAI_MODEL` in that server-only file, and restart the app. `OPENAI_REASONING_EFFORT` is optional. Never put a real key in source control or client-side settings.

Run these checks from `web/`.

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

## Verification and limitations

Local automated tests cover request validation, mocked provider responses, fixed safety messages, timeouts, rate limits, and summary fields. Recorded browser and live-model checks use fictional cases. These checks do not establish clinical safety, broad model reliability, real-caregiver outcomes, or native-speaker quality. Clinical and Indonesian native-speaker review, physical-device testing, and real-world field validation remain pending. The public Vercel project currently runs Node.js 26.x; local development uses Node.js 24.x. Details and dated results are in the [evidence log](docs/evidence-log.md) and [deployment notes](docs/deployment.md).

## Documentation

- [Requirements](docs/requirements.md) · [User flows](docs/ux-flows.md) · [Project overview](docs/project-overview.md)
- [Architecture](docs/architecture.md) · [OpenAI integration](docs/integrations.md) · [Data and storage](docs/data-and-storage.md) · [Privacy and safety](docs/security-and-privacy.md)
- [Evaluation plan](docs/evaluation-plan.md) · [Fictional evaluation cases](docs/evaluation-cases.md) · [Iteration record](docs/waicy-iteration-record.md) · [Evidence log](docs/evidence-log.md)
- [Deployment notes](docs/deployment.md) · [Web component guide](web/README.md)
- WAICY materials: [public project report](docs/LLM_High_CareBridge.pdf) · [editable English report](docs/waicy-submission-draft.md) · [historical report draft](docs/source/waicy-submission/LLM_High_CareBridge_DRAFT.pdf) · [slide handoff](docs/waicy-deck-handoff.md) · [demo guide](docs/competition.md) · [English demo evidence](docs/source/waicy-submission/english-evidence-2026-11-23/CareBridge-WAICY-English-Visual-Evidence.pdf) · [agent-operated English transcript](docs/source/waicy-submission/english-evidence-2026-11-23/final-english-conversation.md) · [raw transcript JSON](docs/source/waicy-submission/english-evidence-2026-11-23/final-english-conversation.json) · [care references](docs/knowledge-sources.md) · [research notes](docs/waicy-research-notes.md) · [rubric map](docs/waicy-rubric-map.md) · [submission checklist](docs/waicy-submission-todo.md)
