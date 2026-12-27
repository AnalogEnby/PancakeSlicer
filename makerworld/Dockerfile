ARG BASE
FROM golang:1.27-trixie AS server
ARG REVISION
WORKDIR /src
COPY server/ ./
RUN CGO_ENABLED=0 go build -trimpath -mod=vendor -ldflags "-s -w -X main.buildRevision=${REVISION}" -o /orca-webapp-server .

FROM ${BASE}
ARG REVISION
ARG IMAGE
ARG SOURCE_URL
COPY --from=server /orca-webapp-server /app/engine/orca-webapp-server
ENV ORCA_WEB_SOURCE_URL=${SOURCE_URL} ORCA_BUILD_IMAGE=${IMAGE}
LABEL org.opencontainers.image.source="${SOURCE_URL}" org.opencontainers.image.revision="${REVISION}"
