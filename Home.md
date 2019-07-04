# Configuration

Welcome to the 107-team18 wiki!

## docker-compose.yml

## Caddyfile

```caddyfile
coper-files.sheiun.me {
    root /app
    proxy / app:8787 {
        transparent
        except /static
    }
}
```