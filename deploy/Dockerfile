# Planner 2027 : une seule application (interface + API + assistant) dans un petit serveur Node.
# Le dossier de travail est le dossier des données : la base SQLite (planner.db) et les archives
# des plans (plans/*.md) y sont écrites et conservées tant que le Space reste allumé.

# 1) Compilation de l'interface web (React + Vite)
FROM node:24-slim AS build
WORKDIR /src
COPY shared ./shared
COPY server ./server
COPY web ./web
RUN npm --prefix web ci && npm --prefix web run build

# 2) Serveur d'exécution
FROM node:24-slim
ENV NODE_ENV=production \
    PORT=7860 \
    DATA_DIR=/data
WORKDIR /app
COPY package.json ./
COPY shared/package.json ./shared/package.json
COPY shared/src ./shared/src
COPY server/package.json ./server/package.json
COPY server/src ./server/src
COPY --from=build /src/web/dist ./web/dist
# node:sqlite est fourni par Node 24, sans module natif à compiler.
RUN npm install --omit=dev -w server --no-audit --no-fund && npm cache clean --force
RUN mkdir -p /data && chown node:node /data
USER node
EXPOSE 7860
CMD ["node", "--experimental-sqlite", "--import", "tsx", "server/src/index.ts"]
