# Transactions
Database operations use libpqxx. A write transaction commits after a successful SQL operation. An exception before commit causes rollback.
