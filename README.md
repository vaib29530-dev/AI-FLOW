name: Verify / Build

on:
  workflow_dispatch:
  push:
    branches:
      - verify/build

jobs:
  verify:
    runs-on: ubuntu-latest

    env:
      CI: "true"
      AI_PROVIDER: mock
      SEARCH_PROVIDER: mock
      STORAGE_DRIVER: local
      DATABASE_URL: file:./dev.db
      STORAGE_LOCAL_PATH: ./public/uploads

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Use Node.js 18
        uses: actions/setup-node@v4
        with:
          node-version: "18"

      - name: Install dependencies
        working-directory: ./ai-flow
        run: npm ci

      - name: Create environment file
        working-directory: ./ai-flow
        run: |
          if [ -f .env.example ]; then
            cp .env.example .env
          else
            cat > .env <<'EOF'
          DATABASE_URL="file:./dev.db"
          AI_PROVIDER="mock"
          SEARCH_PROVIDER="mock"
          STORAGE_DRIVER="local"
          STORAGE_LOCAL_PATH="./public/uploads"
          EOF
          fi

      - name: Prisma generate
        working-directory: ./ai-flow
        run: npx prisma generate

      - name: Prisma validate
        working-directory: ./ai-flow
        run: npx prisma validate

      - name: Prisma db push
        working-directory: ./ai-flow
        run: npx prisma db push --accept-data-loss

      - name: Build
        working-directory: ./ai-flow
        run: npm run build
