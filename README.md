# LinguaFlow Monorepo

LinguaFlow is a scalable language-learning platform designed to compete directly with Duolingo, with strong AI conversation capabilities and social-first learning.

## Core Product Differentiators

- AI 1:1 conversational practice in free tier.
- Deep grammar explanations inline.
- Multiple learning paths (travel, business, exam, casual).
- Social clans and friend groups.
- Gamification with external value (certificates and tutor discounts).
- No aggressive heart paywall for core lessons.

## Architecture

- Frontend: Next.js 14 (App Router), TypeScript, Tailwind, Framer Motion, NextAuth.
- Backend: FastAPI + SQLAlchemy.
- Data: PostgreSQL + Redis.
- AI: OpenAI GPT-4o + TTS, Hugging Face for difficulty scoring.
- Storage: S3-compatible (Cloudflare R2).
- Infra: Docker Compose local, Kubernetes-ready split services.

## Repository Layout

- frontend/: web app, auth, UI, App Router pages.
- backend/: API, domain logic, AI integrations, database access.
- infra/: reverse-proxy and deployment-oriented configs.
- docker-compose.yml: local stack orchestration.

## Quick Start

1. Copy environment template:
   cp .env.example .env
2. Fill required secrets in .env.
3. Build and start:
   docker compose up --build
4. Open:
   - Frontend: http://localhost:3000
   - API docs: http://localhost:8000/docs

## Scale-Ready Notes

- Stateless frontend/backend containers enable horizontal scale.
- Redis centralizes session/cache/leaderboard state.
- PostgreSQL tuned as primary source of truth.
- Nginx can be replaced by ingress in Kubernetes.
- Keep background jobs (scoring, analytics, notifications) in dedicated workers as next step.
