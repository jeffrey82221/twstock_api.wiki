# 啟動資料庫

```bash
cd db_start
docker compose up
```

# 安裝 python 環境

```bash
python3 -m pip install virtualenv
python3 -m virtualenv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

# 建立 poc 資料流

```python
from pipeline import Pipeline
p = Pipeline()
p.create_views()
```

# 啟動資料抓取 API

```bash
source .venv/bin/activate
uvicorn app.main:app --host 0.0.0.0 --port 5002
```

# 實測 pop 實體資料流 爬取速度 

```python
from pipeline import Pipeline
p = Pipeline()
p.create_mat_views()
p.probe_all_throughput()
```

# 建立爬去 Cronjobs

```python
from pipeline import Pipeline
p = Pipeline()
p.setup_schedules()
```

# (Optional) 建立 MCP 

```
export DATABASE_URL='postgresql://mcp_reader:password@MCP@localhost:5432/app_db'
python server.py
ngrok http 8000
```

# (Optional) 試連 MCP from perplexity

URL: https://<ngrok-id>.ngrok-free.app/sse
Protocol: SSE