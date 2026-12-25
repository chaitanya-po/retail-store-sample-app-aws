FROM node:22-alpine AS build

WORKDIR /app

RUN corepack enable

COPY package.json yarn.lock ./
COPY src/checkout/package.json ./src/checkout/package.json

RUN cd src/checkout && yarn install --frozen-lockfile

COPY . .

WORKDIR /app/src/checkout

RUN yarn build


FROM node:22-alpine AS runtime

WORKDIR /app

ENV NODE_ENV=production

RUN addgroup -S appgroup && adduser -S appuser -G appgroup

COPY --from=build /app/src/checkout/dist ./dist
COPY --from=build /app/src/checkout/node_modules ./node_modules

EXPOSE 8080

USER appuser

CMD ["node", "dist/main"]
