# Local package inventory adapter

This isolated adapter invokes only `/usr/bin/pacman --config /dev/null --root /
--dbpath /var/lib/pacman --query` using fixed arguments, no shell, no inherited
environment, and C locale. It exposes `name` and the full uninterpreted
`version` string from Pacman's authoritative installed database. It does not
refresh, create a parallel database, verify signatures, change packages, or
access the network. Failed queries and malformed or over-limit output are
errors, not an empty list. A missing or invalid local database version file is
rejected before invoking Pacman so the query cannot initialize a new database.
The Pacman child is killed and reaped after a two-second deadline.

The standalone implementation is not registered with the workspace or daemon
yet. Native parser unit tests use synthetic data and do not call Pacman.
A future guest integration must handle the query off the D-Bus dispatch loop,
bound concurrency at the caller, and map failure to stable
SDK/IPC errors. Do not expose a caller-supplied root, arbitrary Pacman command,
argument list, or a host fallback.
