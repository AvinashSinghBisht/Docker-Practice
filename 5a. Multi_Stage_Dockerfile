FROM nginx:latest AS builder
WORKDIR /app

COPY index.html /app


FROM nginx:alpine

RUN rm -rf /usr/share/nginx/html/*
COPY --from=builder /app/index.html /usr/share/nginx/html/

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
