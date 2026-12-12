# SignalDeck initialization

Supply six independent 32-byte hexadecimal values for the database bootstrap, the Core, Finance, Notes and Temporal database roles, and the platform encryption key. Keep them with the instance data. [Initialization](../compose.yaml) creates missing roles rather than changing the passwords of existing roles.

If installation stops partway through, check the failed initialization task before [retrying on the same instance](../../../docs/operations.md#updates-and-recovery). Do not reset the Temporal schema or create another namespace just because the first creation is not visible yet.
