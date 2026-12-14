# Same nginx the mirror stack already pins; config is baked in, so a new image
# digest is the only way config changes and compose recreates the container.
FROM nginx:1.31.11-alpine@sha256:25a0ee122bb000ec1286aa01f6dd34c8e01fb1a2c730e723398c513093cdc2c8

RUN install -d -o 101 -g 101 /cache
COPY nginx.conf /etc/nginx/nginx.conf

USER 101:101
EXPOSE 8080
VOLUME /cache
HEALTHCHECK --interval=30s --timeout=5s CMD wget -qO- http://127.0.0.1:8080/healthz || exit 1
ENTRYPOINT ["nginx", "-g", "daemon off;"]
