---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Tracing
topic: tracing-openai-agents-with-clickstack-clickhouse
ch_version_introduced: '3.13'
last_updated: '2026-11-30'
chunk_index: 6
total_chunks_in_doc: 11
---

span_data["model"] = str(item.span_data.response.model) 13 14 span_export = {**item.export(), "span_data": span_data} 15 print(span_export) 16 else: 17 print(item.export()) ``` Copy command If we rerun the agent, this time we can see that `span_data` on response spans contains the model name:

```
1{'object': 'trace.span', 'id': 'span_ebd0502f02da4c099c7aff51', 'trace_id': 'trace_7b50bba9027f41c1b948fd24d7b7f3fe', 'parent_id': 'span_8a896ba19e1e422a8cf7200d', 'started_at': '2025-10-24T14:16:51.219051+00:00', 'ended_at': '2025-10-24T14:16:58.164456+00:00', 'span_data': {'type': 'response', 'response_id': 'resp_05fec3bb8d3e90250068fb8a5361148198b8fcf8d35f3ec646', 'model': 'gpt-5-mini-2025-08-07'}, 'error': None}
```
Copy command
You can find the code for our initial exporter in [agent\_tracing\_base.py](https://github.com/ClickHouse/examples/blob/main/ai/mcp/openai-agents/agent_tracing_base.py).

## Exporting OpenAI agents tracing data to ClickHouse \#

Next, we need to import the data into ClickHouse. First, we’ll create a ClickHouse table that uses the same fields as the OpenAI agents framework:

```
1CREATE TABLE agent_spans_raw
2(
3    `trace_id` String,
4    `id` String,
5    `parent_id` String,
6    `started_at` String,
7    `ended_at` String,
8    `span_data` JSON,
9    `error` String
10)
11ORDER BY (id, trace_id);
```
Copy command
Let’s update our exporter to initialize a ClickHouse client and then insert the data:

```
1import clickhouse_connect
2
3class ClickHouseExporter(TracingExporter):
4    def __init__(self):
5        self.span_tbl = "agent_spans_raw"
6        self.client = clickhouse_connect.get_client(
7            host='localhost', port=8123, 
8            username="default", password=""
9        )
10    
11    def export(self, items: list) -> None:        
12        spans = []
13        for item in items:
14            if "Span" in type(item).__name__:                
15                span_data = {}
16                if hasattr(item, "span_data") and item.span_data:
17                    if hasattr(item.span_data, "export"):
18                        span_data = item.span_data.export()
19                    
20                    if hasattr(item.span_data, "response") and item.span_data.response:
21                        if hasattr(item.span_data.response, "model"):
22                            span_data["model"] = str(item.span_data.response.model)
23                
24                span_export = {**item.export(), "span_data": span_data}
25                
26                # Only include columns that exist in agent_spans_raw table
27                table_columns = {"trace_id", "id", "parent_id", "started_at", "ended_at", "span_data", "error"}
28                filtered_span = {k: (v if v is not None else "") for k, v in span_export.items() if k in table_columns}
29                
30                spans.append(filtered_span)
31        
32       try:
33            if spans:
34                column_names = list(spans[0].keys())
35                data = [[row[col] for col in column_names] for row in spans]                    
36                self.client.insert(table=self.span_tbl, data=data, column_names=column_names)
37        except Exception as e:
38            print(f"[ClickHouseExporter] Error: {e}")
39            import traceback
40            traceback.print_exc()
```
Copy command
You can find the complete code in [agent\_tracing.py](https://github.com/ClickHouse/examples/blob/main/ai/mcp/openai-agents/agent_tracing.py) in the ClickHouse examples GitHub repository.
We've pulled the ClickHouse exporter out into its own module, which you can find at [clickhouse\_processor.py](https://github.com/ClickHouse/examples/blob/main/ai/mcp/openai-agents/clickhouse_processor.py).

If we re\-run our script, we’ll see our ClickHouse table being populated:

```
1SELECT *
2FROM agent_spans_raw
3LIMIT 3;
```
Copy command
