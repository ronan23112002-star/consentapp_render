FROM node:20-slim AS base
WORKDIR /app
COPY package.json package-lock.json* .npmrc* ./
COPY apps ./apps
COPY packages ./packages
RUN npm ci
RUN npx prisma generate --schema packages/db/prisma/schema.prisma
RUN npm --workspace apps/api run build
FROM node:20-slim AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=base /app/apps/api/dist ./apps/api/dist
COPY --from=base /app/apps/api/package.json ./apps/api/package.json
COPY --from=base /app/packages ./packages
COPY --from=base /app/node_modules ./node_modules
ENV PORT=4000
EXPOSE 4000
CMD ["node", "apps/api/dist/server.js"]
