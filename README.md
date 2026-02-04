## Tech Stack
React, Tailwind, Node, Express, MongoDB, JWT

## Setup
1. Clone repo
2. Backend: npm install → npm run dev
3. Frontend: npm install → npm run dev

## Demo Credentials
email: test@test.com
password: 123456

## Scaling for Production
- Dockerize services
- Use refresh tokens
- Enable rate limiting
- Add DB indexes
- Deploy on AWS / Render

### Scaling for Production
- Use Docker for consistent deployments
- Add refresh tokens + token rotation
- Enable rate limiting on auth routes
- Add DB indexes on userId & search fields
- Store secrets using env managers
- Deploy frontend on Vercel, backend on Render/AWS
- Enable CORS & HTTPS
