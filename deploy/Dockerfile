# syntax=docker/dockerfile:1
ARG NODE_VERSION=24.22.2

FROM node:${NODE_VERSION}-bookworm-slim AS dependencies
WORKDIR /workspace
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
COPY apps/finance-web/package.json ./apps/finance-web/package.json
COPY apps/finance-server/package.json ./apps/finance-server/package.json
COPY apps/platform-web/package.json ./apps/platform-web/package.json
RUN npm install --global "$(node -p 'require("./package.json").packageManager')"
RUN pnpm install --frozen-lockfile

FROM dependencies AS build
ARG APP
COPY apps ./apps
RUN pnpm --filter "@devflowops/${APP}" build

FROM nginx:stable-alpine AS web
ARG APP
COPY deploy/nginx/${APP}.conf /etc/nginx/conf.d/default.conf
COPY --from=build /workspace/apps/${APP}/dist /usr/share/nginx/html
EXPOSE 80

FROM build AS server-package
RUN pnpm --filter @devflowops/finance-server deploy --legacy --prod /out

FROM node:${NODE_VERSION}-bookworm-slim AS server
WORKDIR /app
ENV NODE_ENV=production
ENV FINANCE_HOST=0.0.0.0
ENV FINANCE_DB_PATH=/data/finance.db
RUN mkdir /data && chown node:node /data
COPY --from=server-package --chown=node:node /out/package.json ./package.json
COPY --from=server-package --chown=node:node /out/node_modules ./node_modules
COPY --from=build --chown=node:node /workspace/apps/finance-server/dist ./dist
COPY --from=build --chown=node:node /workspace/apps/finance-server/migrations ./migrations
USER node
EXPOSE 3001
CMD ["node", "dist/index.js"]
