```yaml
version: '3'
services:
  app:
    build: ./app
  volumes:
      - ./app:/app
  server:
    image: abiosoft/caddy:no-stats
    links:
      - app:app
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./caddy:/root/.caddy
      - ./Caddyfile:/etc/Caddyfile
      - ./app/static:/static
      - ./app:/app
    depends_on:
      - app
```