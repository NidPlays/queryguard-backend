# Bolt's Journal

## 2024-05-01 - [Pre-compiling Regex in SQLValidator]
**Learning:** The SQL validator runs on every query, and compiling the deny list regex in a loop was taking ~11x longer than using a pre-compiled, combined regex. Compiling regex patterns (`re.compile`) at the module level instead of within the function block significantly speeds up repeated matching operations.
**Action:** Always pre-compile regex patterns at the module level when they are reused, especially in high-throughput validation functions.
