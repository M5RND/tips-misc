# Bash Shebang Portability: Linux/macOS

### POSIX-compliant shell: `#!/bin/sh`

Invokes the system’s default **POSIX-compliant shell**.
Maybe `bash` in POSIX mode. **Portability** is High. Strict
POSIX `sh` scripts will run on almost any Unix-like system.

### Explicitly call: `#!/usr/bin/bash`

Explicitly calls the Bash binary at `/usr/bin/bash`.
**Linux**: Often works, but some distros install Bash at `/bin/bash`.
**macOS**: Bash is at `/bin/bash`. Will **fail** by default.
**Portability** is Low. Breaks on macOS unless you adjust the path.
Full Bash features, if found at that path :)

### The Cross-Platform Fix: `#!/usr/bin/env bash`

Searches in `PATH` for `bash` and executes it.
**Linux**: Finds `/bin/bash` or `/usr/bin/bash`.
**macOS**: Finds `/bin/bash` or Homebrew’s `/usr/local/bin/bash`.
Works on both Linux and macOS.

### Summary Table

|------------------------------------------------------------------------|
| Shebang               | Portability | Bash Features  | Fails on macOS? |
|-----------------------|-------------|----------------|-----------------|
| `#!/bin/sh`           | High        | No (POSIX only)| No              |
| `#!/usr/bin/bash`     | Low         | Yes            | **Yes**         |
| `#!/usr/bin/env bash` | High        | Yes            | No              |
|------------------------------------------------------------------------|

