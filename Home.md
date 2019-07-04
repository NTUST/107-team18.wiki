# Configuration

Welcome to the 107-team18 wiki!

## docker-compose.yml

```yaml
version: '3'
services:
  coper-files:
    build: ./coper-files
    volumes:
      - ./coper-files:/app
  server:
    image: abiosoft/caddy:no-stats
    links:
      - coper-files:coper-files
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./caddy:/root/.caddy
      - ./Caddyfile:/etc/Caddyfile
      - ./coper-files/static:/static
      - ./coper-files:/coper-files
    depends_on:
      - coper-files
```

## Caddyfile

```caddyfile
coper-files.sheiun.me {
    root /coper-files
    proxy / coper-files:8787 {
        transparent
        except /static
    }
}
```