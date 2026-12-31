# SparkyFitness

Copy all three containers and the network. Match the database password in db.env and server.env. If you change the database name or user, update the health check too.

Generate independent values for the application database password, API encryption key (64 random hexadecimal characters) and authentication secret. Retain the encryption key with your backups. Keep the frontend URL identical in both application files.

Only the frontend publishes a port. The database health check reports readiness. Service ordering alone does not guarantee the database has finished initializing.
