# FastMCP Method


## Env Setup 
```
source .venv/bin/activate
```

## Run MCP server python file 

```python
python server.py
```


## Expose by ngrok

```
ngrok http 8000
```


## 將 ngrok 起的 MCP service 放到 Perplexity 自訂連結器

名字：invest db
描述：invest data db
MCP伺服器 URL: https://<forwarding id>.ngrok-free.app/mcp
進階-驗證: API 金鑰 - <session ID>

# Local Testing MCP server

## Install NPX

```bash
brew install node
```

## Run Dev Mode MCP

```
FASTMCP_LOG_LEVEL=DEBUG fastmcp dev server.py
```

