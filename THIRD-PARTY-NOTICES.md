# Third-Party Notices

This repository is licensed under the Apache License, Version 2.0 (see `LICENSE`).
It relies on third-party components distributed under their own licenses. This
file records notable dependencies whose license differs from Apache-2.0. The
components below are pulled from upstream package registries at build/run time
and are **not** vendored or redistributed in this repository's source.

## psycopg / psycopg-pool (LGPL-3.0-or-later)

The Python benchmark agent (`agents/python`) depends on:

- **psycopg** (`psycopg[binary]`) — PostgreSQL adapter for Python 3
- **psycopg-pool** — connection-pool implementation for psycopg

Both are licensed under the **GNU Lesser General Public License v3.0 or later
(LGPL-3.0-or-later)**, which is compatible with Apache-2.0 for this use. They are
installed from PyPI as external runtime dependencies; no psycopg source is copied
into this repository.

Upstream: https://github.com/psycopg/psycopg (https://www.psycopg.org/)
