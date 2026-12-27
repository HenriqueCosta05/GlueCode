<h1 align="center">GlueCode</h1>
<h3 align="center">Define data pipelines and run them as queued jobs</h3>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Redis-FF4438?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/BullMQ-D0021B?style=for-the-badge" alt="BullMQ" />
  <img src="https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white" alt="Socket.IO" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white" alt="Jest" />
</p>

GlueCode is a NestJS service for integration pipelines. A pipeline is a list of steps. You manage pipelines over REST or Socket.IO, start an execution, and a BullMQ worker runs the steps and records the result in MongoDB.

**Status:** unfinished. The pipeline and queue flow works as described below, but an execution always starts with an empty payload, so there is no way yet to feed input data into a pipeline.

## Execution flow

![Sequence: the API saves an execution and queues it in Redis, a worker runs the steps and saves status and logs in MongoDB](.github/assets/execution-flow.svg)

## Step types

| Step | What it does today |
| --- | --- |
| receive | Passes the payload through unchanged |
| validate | Checks that the required keys are present |
| transform | Maps the payload to a new shape |
| dispatch | Sends the payload with `fetch` |
| log | Writes through the application logger |

## API

| Area | Routes |
| --- | --- |
| Pipelines | `POST`, `GET /integrations`, `GET`, `PATCH`, `DELETE /integrations/:id` |
| Executions | `POST`, `GET /executions`, `GET /executions/:id` |
| Logs | `POST`, `GET /logs`, `GET`, `DELETE /logs/:id` |
| Socket.IO, namespace `integrations` | `integration:create`, `getAll`, `getById`, `update`, `delete` |

There is no authentication, and the Socket.IO namespace accepts any origin.

## Run

With Docker (starts the app, MongoDB 7 and Redis 7):

```bash
docker compose up
```

Locally, with MongoDB and Redis already running:

```bash
cp .env.example .env
npm install
npm run start:dev
```

`./scripts/bootstrap.sh` installs, runs the checks and starts the app in watch mode.

## Test

```bash
npm test          # unit
npm run test:e2e  # end to end
```
