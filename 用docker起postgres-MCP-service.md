# Internet Method

## Start by npx 

```
npx -y @modelcontextprotocol/inspector npx -y @modelcontextprotocol/server-postgres postgresql://postgres:postgres@localhost:5432/app_db
```

>>

```
Starting MCP inspector...
⚙️ Proxy server listening on localhost:6277
🔑 Session token: ...
   Use this token to authenticate requests or set DANGEROUSLY_OMIT_AUTH=true to disable auth

🚀 MCP Inspector is up and running at:
   http://localhost:6274/?MCP_PROXY_AUTH_TOKEN=...
```

## Expose MCP to internet 

```
ngrok http 6277
```

# Local Method
## Image Pull 

```bash
docker pull docker.io/acuvity/mcp-server-postgres:0.3.0
```


## Docker Run

```bash
docker run -it --rm --read-only \
  -p 8000:8000 \
  -e DATABASE_URI="postgresql://postgres:postgres@host.docker.internal:5432/app_db" \  
  docker.io/acuvity/mcp-server-postgres:0.3.0
```