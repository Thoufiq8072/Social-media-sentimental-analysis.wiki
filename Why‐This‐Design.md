## Why This Design?

This project intentionally separates data engineering and ML workloads.

### Why ML outside Databricks?
- Free-tier compute constraints
- GPU availability in Colab
- Clear batch ML boundaries

### Why partitioned datasets?
- Parallelism
- Memory safety
- Production similarity

### Why Gold-only dashboards?
- Governance
- Data quality
- Consumer safety
