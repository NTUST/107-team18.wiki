```caddyfile
coper-files.sheiun.me {
    proxy / app:8787 {
        transparent
    }
}
```