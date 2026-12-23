# FarmTech API

![FarmTech API — Express routes, domain use cases, MongoDB and OpenAI adapters](docs/images/project-overview.png)

An agriculture management backend designed to connect farmers and agricultural engineers through shared land records, field reports, soil and leaf analyses, and purchase and refund records. A separate AI assistant endpoint accepts text and optional image input using OpenAI.

[Architecture](#architecture) · [API reference](#api-reference) · [Getting started](#getting-started) · [Testing](#testing)

## Overview

FarmTech provides an HTTP API for agricultural data and workflows. Its implementation organizes business operations into domain-oriented use cases and places the MongoDB and OpenAI integrations behind dedicated infrastructure and service modules.

| Domain | Implemented operations |
| --- | --- |
| Farmers and engineers | Create, retrieve, update, and delete records identified by phone number. |
| Shared lands | Maintain parcel, product, map, title, and associated phone-number information. |
| Reports and analyses | Store field reports, end-of-year reports, and soil and leaf analyses linked to land identifiers. |
| Purchases and refunds | Manage land-associated purchase and refund records. |
| AI assistant | Send text and optional base64-encoded PNG content to the configured GPT-4o model. |

## Technology stack

| Component | Technology |
| --- | --- |
| Runtime and web framework | Node.js, Express 4.19 |
| Data access | MongoDB, Mongoose 6.10 |
| AI integration | OpenAI Node.js SDK 4.48, GPT-4o |
| Configuration | dotenv |
| Automated API tests | Jest 29, Supertest, MongoDB Memory Server |
| Deployment configuration | Vercel configuration in [`vercel.json`](vercel.json) |

## Architecture

The application wires Express routes to controllers, injects use-case instances, and keeps data persistence inside Mongo repository classes. The AI path uses its own service adapter. The shared pattern lets controllers handle HTTP concerns while use cases coordinate domain operations.

```mermaid
flowchart LR
    Client[Client application] --> Server[Express server]
    Server --> Routes[Domain routes]
    Routes --> Controllers[HTTP controllers]
    Controllers --> UseCases[Domain use cases]
    UseCases --> Entities[Domain entities]
    UseCases --> Repositories[Mongo repositories]
    Repositories --> DB[(MongoDB)]
    Controllers --> GptUseCase[GetGptResponse]
    GptUseCase --> GptService[GPT service]
    GptService --> OpenAI[OpenAI API]
```

### Report creation flow

```mermaid
sequenceDiagram
    participant Client
    participant Route as Report route
    participant Controller as ReportController
    participant UseCase as CreateReport
    participant Repository as MongoReportRepository
    participant DB as MongoDB
    Client->>Route: POST /reports/:landId with report data
    Route->>Controller: createReportHandler
    Controller->>UseCase: execute land ID and payload
    UseCase->>Repository: Create report
    Repository->>DB: Persist document
    DB-->>Repository: Saved document
    Repository-->>UseCase: Report
    UseCase-->>Controller: Report
    Controller-->>Client: 201 Created with JSON
```

### Project structure

```text
farmtech/
├── index.js                 # Startup and route composition
├── routes/                  # Express routers and dependency wiring
├── controllers/             # Request handling and HTTP responses
├── use-cases/               # Domain-specific operations
├── entities/                # Domain data classes
├── infrastructure/
│   ├── database/            # MongoDB repositories
│   └── webserver/           # Express server adapter
├── services/                # OpenAI service adapter
├── __tests__/               # API integration tests
└── vercel.json              # Deployment configuration
```

## Domain model

The data model centers on shared lands. A land is associated with farmers or engineers through `numList`, while land-specific documents carry a land identifier. The persistence layer uses Mongoose schemas.

| Entity | Responsibility |
| --- | --- |
| `Farmer`, `Engineer` | Contact and participant records. |
| `SharedLand` | Parcel, crops/products, title, map URL, and associated phone numbers. |
| `Report`, `EndYearReport` | Field observations and annual reporting. |
| `SoilAnalysis`, `LeafAnalysis` | Agricultural analysis records. |
| `Purchase`, `Refund` | Land-related financial record data. |

## API reference

Base URL for local development `http://localhost:3000`. Paths below are taken from the actual Express routers.

### Participants and lands

| Method | Route | Operation |
| --- | --- | --- |
| `POST` | `/farmers`, `/engineers` | Create a participant. |
| `GET` | `/farmers/:phoneNumber?`, `/engineers/:phoneNumber?` | Retrieve participants, optionally by phone number. |
| `PUT`, `DELETE` | `/farmers/:phoneNumber`, `/engineers/:phoneNumber` | Update or remove a participant. |
| `POST` | `/sharedLands` | Create a land record. |
| `GET` | `/sharedLands/find/:landId?` | Retrieve lands by ID or list. |
| `GET` | `/sharedLands/:phoneNumber?` | Retrieve lands associated with a phone number. |
| `PUT`, `DELETE` | `/sharedLands/:landId` | Update or remove a land. |

### Land-related records

Each of `/reports`, `/endYearReports`, `/leafAnalyses`, `/soilAnalyses`, `/purchases`, and `/refunds` uses the following route pattern.

| Method | Route pattern | Operation |
| --- | --- | --- |
| `POST` | `/{resource}/:landId?` | Create a record for a land. |
| `GET` | `/{resource}/:landId?` | Retrieve records associated with a land. |
| `GET` | `/{resource}/find/:id?` | Retrieve records by document ID. |
| `PUT` | `/{resource}/:id` | Update a document. |
| `DELETE` | `/{resource}/:id` | Delete a document. |

### AI assistant

`POST /gpt-response` accepts a JSON object containing `text` and an optional `image` field. The use case transforms image data into a base64 PNG data URL and returns the model response in a `response` field.

```json
{
  "text": "Summarize the purpose of a soil analysis report."
}
```

The request invokes the configured external AI service and requires an OpenAI key.

## Getting started

### Prerequisites

- Node.js 18 or newer and npm
- A local or development MongoDB instance
- Your own OpenAI API key for the assistant endpoint

```bash
git clone https://github.com/itu-itis21-gursu20/farmtech.git
cd farmtech
npm ci
```

Create a local `.env` file.

```dotenv
PORT=3000
MONGODB_URI=mongodb://127.0.0.1:27017/farmtech_local
OPENAI_API_KEY=replace-with-your-own-key
```

The OpenAI client is initialized when its service module loads, so supply a local key before starting. Only use your actual key in the untracked local environment file.

```bash
npm start
```

Use the development API with a disposable database. For example, create a shared land using the fields exercised in the project's tests.

```bash
curl -X POST http://localhost:3000/sharedLands \
  -H "Content-Type: application/json" \
  -d '{"parcel":"Demo parcel","title":"Demo field","numList":["0000000000"]}'
```

## Testing

```bash
npm test -- --runInBand
```

The seven test files exercise create, retrieve, update, and delete operations for shared lands, reports, annual reports, leaf analyses, soil analyses, purchases, and refunds using Supertest and an ephemeral MongoDB Memory Server. The first run may need to download a MongoDB binary.

[Browse API tests](./__tests__/)

## Engineering notes

- Dependency injection between use cases, controllers, and repositories provides a clear boundary for data access and testing.
- The GPT service keeps model-specific request details outside the HTTP controller.
- The current API is a development implementation. Authentication/authorization, request validation, operational logging, and deployment verification are areas for continued engineering.

An additional backend implementation is available in [farmtech-backend](https://github.com/itu-itis21-gursu20/farmtech-backend).
