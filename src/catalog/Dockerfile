# Build stage
FROM golang:1.24.5-alpine AS builder

WORKDIR /app

RUN apk add --no-cache gcc musl-dev

COPY go.mod go.sum ./

RUN go mod download

COPY . .

RUN CGO_ENABLED=1 GOOS=linux go build -trimpath -ldflags="-s -w" -o /catalog .
# Runtime stage
FROM alpine:3.24

RUN apk add --no-cache ca-certificates \
    && adduser -D -u 10001 appuser

WORKDIR /app

COPY --from=builder /catalog ./catalog

ENV PORT=8080

EXPOSE 8080

USER 10001

CMD ["./catalog"]
