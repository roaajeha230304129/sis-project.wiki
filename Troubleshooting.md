Configured a custom Docker bridge network (sis-network) and named volume (sis-data) to ensure isolated inter-container communication and persistent PostgreSQL storage.


- Implemented pg_isready health checks and EXIT/ERR trap handlers in start.sh for safe, idempotent orchestration.
