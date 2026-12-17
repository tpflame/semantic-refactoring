# Additional guidance for REBUILD / MIGRATE

## Design and cutover
1. Establish external contracts and legacy baselines; confirm target language, distribution environment and performance goals.
2. Separate language-independent specifications from target-specific constraints. Evaluate new dependencies for necessity and distribution requirements.
3. Build a candidate alongside the old implementation, preserving caller boundaries. Delete the old implementation only after validation and authorized cutover.
4. Run differential tests and clean builds in target environments. Check rollback procedures and required data migrations.

## Python → Rust
- Profile CPU work versus I/O wait; compare existing native libraries as well.
- Check integer ranges and overflow, floating-point behavior, NaN, rounding, Unicode, ordering, None versus missing values, exception types, timestamps and time zones.
- Design ownership, borrowing, concurrency and error types idiomatically. Avoid unnecessary cloning, unsafe code and excessive locking.
- For Python callers, compare compatibility wrappers, native extensions such as PyO3 and CLI/IPC approaches. Check boundary conversion costs, ABI, OS and CPU targets.
- For pure computation, use shared fixtures, property tests and differential tests. Include conversion and startup costs in performance measurements.

## Public release and environment migration
- Investigate hardcoded paths, IP addresses, usernames, secrets, local databases, GPUs, OS-specific features and implicit environment variables.
- Define a supported scope. Configure or abstract only necessary dependencies; document unsupported environments.
- Check configuration examples, dependency definitions, installation instructions, licensing and distribution conditions, and secrets in release artifacts. Obtain separate authorization for publication itself.
