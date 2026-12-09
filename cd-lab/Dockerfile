FROM nginx:alpine

ARG APP_VERSION=1.0.0

LABEL org.opencontainers.image.title="Docker CD Lab"
LABEL org.opencontainers.image.version="${APP_VERSION}"

COPY index.html /usr/share/nginx/html/index.html

RUN printf '%s\n' "$APP_VERSION" \
    > /usr/share/nginx/html/version.txt

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
