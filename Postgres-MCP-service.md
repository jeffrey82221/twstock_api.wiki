# FastMCP Method


## Env Setup 
```
uv venv
source .venv/bin/activate
uv pip install fastmcp "psycopg[binary]"
```

## Create MCP server python file 

```python
import os
from typing import Any

import psycopg
from psycopg.rows import dict_row
from fastmcp import FastMCP

mcp = FastMCP("app-db")

DATABASE_URL = os.environ["DATABASE_URL"]


def connect():
    return psycopg.connect(
        DATABASE_URL,
        row_factory=dict_row,
        options="-c default_transaction_read_only=on -c statement_timeout=10000",
    )


@mcp.tool
def list_tables(schema: str = "public") -> list[dict[str, Any]]:
    """列出指定 schema 的資料表與 views。"""
    sql = """
        SELECT table_schema, table_name, table_type
        FROM information_schema.tables
        WHERE table_schema = %s
        ORDER BY table_name
    """
    with connect() as conn, conn.cursor() as cur:
        cur.execute(sql, (schema,))
        return cur.fetchall()

...


if __name__ == "__main__":
    mcp.run(
        transport="http",
        host="0.0.0.0",
        port=8000,
    )
```

## Start Service

```
export DATABASE_URL='postgresql://mcp_reader:<強密碼>@localhost:5432/app_db'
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

## 設定 DB user for MCP

```sql
CREATE ROLE mcp_reader LOGIN PASSWORD '<請改成強密碼>';

GRANT CONNECT ON DATABASE app_db TO mcp_reader;
GRANT USAGE ON SCHEMA public TO mcp_reader;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO mcp_reader;

ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT SELECT ON TABLES TO mcp_reader;

GRANT USAGE ON SCHEMA pop TO mcp_reader;
GRANT SELECT ON ALL TABLES IN SCHEMA pop TO mcp_reader;

ALTER DEFAULT PRIVILEGES IN SCHEMA pop
GRANT SELECT ON TABLES TO mcp_reader;

GRANT USAGE ON SCHEMA poc TO mcp_reader;
GRANT SELECT ON ALL TABLES IN SCHEMA poc TO mcp_reader;

ALTER DEFAULT PRIVILEGES IN SCHEMA poc
GRANT SELECT ON TABLES TO mcp_reader;


GRANT USAGE ON SCHEMA pop TO mcp_reader;
GRANT SELECT ON ALL TABLES IN SCHEMA pop TO mcp_reader;

ALTER DEFAULT PRIVILEGES IN SCHEMA pop
GRANT SELECT ON TABLES TO mcp_reader;

REVOKE USAGE ON SCHEMA cron FROM mcp_reader;

-- 1. Allow the user to see and access objects inside the schema
GRANT USAGE ON SCHEMA custom TO mcp_reader;

-- 2. Grant execute privileges on all existing functions & procedures
GRANT EXECUTE ON ALL ROUTINES IN SCHEMA custom TO mcp_reader;

-- 3. Automatically grant execute privileges on functions created in the future
ALTER DEFAULT PRIVILEGES IN SCHEMA custom 
GRANT EXECUTE ON ROUTINES TO mcp_reader;

-- 以 postgres/admin 身份執行
CREATE VIEW public.job_run_details
  WITH (security_barrier = false)
AS
SELECT * FROM cron.job_run_details;

ALTER VIEW public.job_run_details OWNER TO postgres;

GRANT SELECT ON public.job_run_details TO mcp_reader;



-- 以 postgres/admin 身份執行
CREATE VIEW public.job
  WITH (security_barrier = false)
AS
SELECT * FROM cron.job;

ALTER VIEW public.job OWNER TO postgres;

GRANT SELECT ON public.job TO mcp_reader;
```

