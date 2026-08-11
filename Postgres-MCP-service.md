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


@mcp.tool
def describe_table(table_name: str, schema: str = "public") -> list[dict[str, Any]]:
    """取得資料表欄位、型別與 nullable 資訊。"""
    sql = """
        SELECT
            column_name,
            data_type,
            is_nullable,
            column_default
        FROM information_schema.columns
        WHERE table_schema = %s
          AND table_name = %s
        ORDER BY ordinal_position
    """
    with connect() as conn, conn.cursor() as cur:
        cur.execute(sql, (schema, table_name))
        return cur.fetchall()


@mcp.tool
def select(sql: str) -> list[dict[str, Any]]:
    """執行唯讀 SELECT 或 WITH 查詢，最多回傳 1,000 筆。"""
    normalized = sql.lstrip().lower()

    if not (normalized.startswith("select") or normalized.startswith("with")):
        raise ValueError("Only SELECT or WITH queries are allowed.")

    if ";" in sql.rstrip().rstrip(";"):
        raise ValueError("Only one SQL statement is allowed.")

    wrapped_sql = f"SELECT * FROM ({sql.rstrip(';')}) AS mcp_query LIMIT 1000"

    with connect() as conn, conn.cursor() as cur:
        cur.execute(wrapped_sql)
        return cur.fetchall()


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


GRANT USAGE ON SCHEMA cron TO mcp_reader;
GRANT SELECT ON ALL TABLES IN SCHEMA cron TO mcp_reader;

ALTER DEFAULT PRIVILEGES IN SCHEMA cron
GRANT SELECT ON TABLES TO mcp_reader;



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

