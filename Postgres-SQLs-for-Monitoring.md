# 檢查一個 近一個小時的 seed table insert 狀況
```sql
SELECT 
CASE WHEN return_message LIKE 'INSERT%' 
THEN split_part(return_message, ' ', -1)::integer
ELSE NULL::integer END AS insert_size, 
status, EXTRACT(SECOND FROM end_time - start_time) AS run_seconds
FROM cron.job_run_details
WHERE command LIKE '%pop.financial_year_list%'
AND start_time > NOW() - INTERVAL '1 hour'
ORDER BY start_time DESC
```