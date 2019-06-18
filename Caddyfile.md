```caddyfile
coper-files.sheiun.me {
    root /app
    proxy / app:8787 {
        transparent
        except /static
    }
}
```