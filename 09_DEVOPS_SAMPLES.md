# Code Samples: DevOps

## 1. Multi-stage Dockerfile for a Node.js App

This creates a small production image without build tools or dev dependencies.

```dockerfile
# 1. Builder Stage: Install dependencies and build the app
FROM node:20-alpine AS builder
WORKDIR /app

# Copy package files and install ALL dependencies (incl. dev)
COPY package.json pnpm-lock.yaml ./
RUN npm install -g pnpm && pnpm install

# Copy source code and build the TypeScript project
COPY . .
RUN pnpm run build

# 2. Pruner Stage: Remove dev dependencies
FROM node:20-alpine AS pruner
WORKDIR /app
COPY --from=builder /app ./
RUN npm install -g pnpm && pnpm prune --prod

# 3. Final Stage: The lean production image
FROM node:20-alpine
WORKDIR /app

# Copy only production dependencies and the built app
COPY --from=pruner /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist

# Expose port and define the command to run the app
EXPOSE 3000
CMD [ "node", "dist/server.js" ]
```

## 2. docker-compose.yml for Local Development

This sets up a backend, a database, and a volume for the database data.

```yaml
version: '3.8'

services:
  api:
    build:
      context: .
      target: builder # Use the builder stage for dev to have all tools
    volumes:
      - .:/app
      - /app/node_modules # Anonymous volume to prevent local node_modules from overwriting container's
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://user:password@db:5432/mydatabase?schema=public
      - NODE_ENV=development
    depends_on:
      - db
    command: pnpm run dev # Command with hot-reloading

  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=mydatabase
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

## 3. GitHub Actions CI Workflow

This workflow lints, tests, and builds on every push and pull request.

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Install pnpm
        run: npm install -g pnpm

      - name: Install dependencies
        run: pnpm install

      - name: Run linter
        run: pnpm run lint

      - name: Run tests
        run: pnpm test

      - name: Build Docker image
        run: docker build . -t my-app:${{ github.sha }}
```
