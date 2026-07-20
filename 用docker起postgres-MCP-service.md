# Image Pull 

```bash
docker pull docker.io/acuvity/mcp-server-postgres:0.3.0
```


# Docker Run

```bash
docker run -it --rm --read-only \
  -p 8000:8000 \
  -e DATABASE_URI="postgresql://postgres:postgres@host.docker.internal:5432/app_db" \  
  docker.io/acuvity/mcp-server-postgres:0.3.0
```