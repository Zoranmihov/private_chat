# Minimal runtime that executes the PREBUILT binary mounted at /app
FROM alpine:3.20

# certs for HTTPS, add a non-root user (optional)
RUN apk add --no-cache ca-certificates && adduser -D -H app

WORKDIR /app
EXPOSE 80
EXPOSE 443

USER app
# Ensure binary is executable inside the container and run it
CMD ["sh","-lc","chmod +x /app/pchat-server && exec /app/pchat-server"]
