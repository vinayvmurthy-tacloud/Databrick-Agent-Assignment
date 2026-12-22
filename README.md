# Databricks Mosaic AI Tool-Calling Agent Lab

Web-browser-only lab built on **Databricks Free Edition** (`workspace.agent_lab`) using Unity Catalog SQL tools, `ChatDatabricks` with `bind_tools`, MLflow 3 tracing, and Unity Catalog model registration.

## Workspace Artifacts (`workspace.agent_lab`)
- **Tables:** `store_policies`, `agent_monitor_logs`
- **SQL Functions:** `calculate_discount`, `lookup_policy`
- **Registered Model:** `workspace.agent_lab.store_assistant_agent` (v1, logged via MLflow models-from-code)

## Notebooks
- `01_first_tool_agent`
- `02_multi_tool_agent`
- `03_agent_evaluation`
- `04_tracing_root_cause`
- `05_deploy_and_monitor`

## Evidences
- Assignment1-PartA.png
- Assignment1-PartB.png
- Assignment2-multi-tool-tests-1.png
- Assignment2-multi-tool-tests.png
- Assignment3-Eval-scores-and-failure.png
- Assignment4-mlflow-trace-root-cause.png
- Assignment5-Registered-Model-and-Monitoring-Part1.png
- Assignment5-Registered-Model-and-Monitoring-Part2.png
- Assignment5-Registered-Model-and-Monitoring-Part3.png
- Assignment5-Registered-Model-and-Monitoring-Part4.png
- Assignment5-Registered-Model-and-Monitoring-Part5.png
- Assignment5-Registered-Model-and-Monitoring-Part6.png
- Assignment5-Registered-Model-and-Monitoring-Part7.png

## Key Engineering Notes & Workarounds
- **Orchestration:** Bypassed `langgraph.prebuilt` (`ExecutionInfo` import conflict) in favor of a direct `ChatDatabricks.bind_tools(...)` loop.
- **Policy retrieval:** Added keyword/word fallback handling for multi-word and typo queries against `lookup_policy`.
- **Evaluation & edge cases:** Tracked 12 cases with LLM-judge scoring, including malformed tool-JSON `400` retries and missing-policy / invalid-input checks.
- **Tracing & root-cause:** Decorated the underlying SQL helper with `@mlflow.trace` (avoiding `@tool` + `@mlflow.trace` stacking errors) to isolate a corrupted `calculate_discount` return (`discount_amount=999.0`, `final_price=-50.0`), then restored the function.
- **Deployment & monitoring:** Used MLflow 3 models-from-code (`store_assistant_agent.py`) to register v1 in Unity Catalog and logged latency/trace metadata to `agent_monitor_logs`. Endpoint serving is noted as Free Edition / quota-dependent.