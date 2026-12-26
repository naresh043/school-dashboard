# School Dashboard

Full-stack school management dashboard combining a React client, a TypeScript Express + MongoDB API, and a Python recognition service.

- **Live Demo:** [school-dashboard-taupe-zeta.vercel.app](https://school-dashboard-taupe-zeta.vercel.app)
- **Author:** [Sanjeevappa Gari Naresh](https://github.com/naresh043)

## Repository Structure

```text
school-dashboard/
├── client/               # React, Vite, TanStack Query & Table, Recharts, MediaPipe Tasks Vision
├── server/               # Node.js (>=20.19), TypeScript, Express, MongoDB/Mongoose, JWT, bcryptjs, Helmet, Zod
└── recognition-service/  # Python service with Dockerfile, tests, and model license audit
```

## Tech Stack

- **Frontend (`client/`):** React, Vite, React Router, TanStack Query, TanStack Table, Recharts, Axios, MediaPipe Tasks Vision, Sonner, Lucide React
- **Backend (`server/`):** TypeScript, Express, MongoDB / Mongoose, JWT, bcryptjs, Helmet, CORS, Express Rate Limit, Cookie Parser, Zod
- **Recognition Service (`recognition-service/`):** Python, Docker (`Dockerfile`), automated tests (`test_service.py`), model license audit (`MODEL_LICENSE_AUDIT.md`)

## Getting Started

Each service includes its own README and environment example:

- Frontend: [`client/README.md`](client/README.md) (`client/.env.example`)
- Backend: [`server/README.md`](server/README.md) (`server/.env.example`)
- Recognition service: [`recognition-service/README.md`](recognition-service/README.md)

### Common Commands

```bash
# Client
cd client
npm install
npm run dev
npm run lint
npm run build

# Server (Node.js >= 20.19.0)
cd server
npm install
npm run dev
npm run typecheck
npm run test
npm run build
```

## License & Notices

- Project code is licensed under the [MIT License](LICENSE).
- See [`client/THIRD_PARTY_NOTICES.md`](client/THIRD_PARTY_NOTICES.md) and [`recognition-service/MODEL_LICENSE_AUDIT.md`](recognition-service/MODEL_LICENSE_AUDIT.md) for third-party and model notices.
