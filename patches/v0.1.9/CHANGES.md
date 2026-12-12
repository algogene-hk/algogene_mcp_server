# v0.1.9 patch spec — unblocks all marketplace listings (dev applies to the package repo)

## Why (3 P0 bugs in 0.1.8, verified by inspecting the wheel)

1. `install_requires=['mcp-server']` — **wrong package**. PyPI `mcp-server` is an unrelated
   "Math Calculator" server by a third party. `main.py` imports `from mcp.server.fastmcp import
   FastMCP`, which needs the official `mcp` SDK → fresh `pip install algogene-mcp-server` is
   broken, and security scanners will flag the dependency.
2. Credentials read from `config/__init__.py` (utils.py: `from config import ...`) — agents can't
   inject credentials; also a top-level import that only works when the package dir is on sys.path.
3. No console-script entry point → no `uvx algogene-mcp-server` one-liner (the install path every
   client README and directory listing prefers). README also says `python main.py`, which doesn't
   exist for pip-installed users.

## Patch 1 — pyproject/setup.py

```python
# setup.py (or pyproject.toml equivalent)
setup(
    name='algogene_mcp_server',
    version='0.1.9',                      # keep in sync with released version!
    packages=find_packages(exclude=['algogene_mcp_server.setup']),  # stray setup.py inside pkg: remove
    install_requires=[
        'requests>=2.31.0',
        'mcp>=1.2.0',                     # official MCP Python SDK — replaces 'mcp-server'
    ],
    entry_points={
        'console_scripts': [
            'algogene-mcp-server=algogene_mcp_server.main:main',
        ],
    },
    # keep existing url/classifiers/python_requires
)
```
- Delete `algogene_mcp_server/setup.py` from the shipped package (packaging artifact, and its
  version says 0.1.0 while the release is 0.1.8).
- Also add `license='MIT'` / LICENSE file if not present.

## Patch 2 — config/__init__.py (env vars with file fallback)

```python
import os

BASE_URL = os.environ.get('ALGOGENE_BASE_URL', 'https://algogene.com/rest')
ALGOGENE_USER = os.environ.get('ALGOGENE_USER', 'YOUR_ALGOGENE_USER_ID')
ALGOGENE_API_KEY = os.environ.get('ALGOGENE_API_KEY', 'YOUR_ALGOGENE_API_KEY')
```

## Patch 3 — utils.py import fix

```python
# from config import BASE_URL, ALGOGENE_USER, ALGOGENE_API_KEY   # OLD (breaks installed use)
from algogene_mcp_server.config import BASE_URL, ALGOGENE_USER, ALGOGENE_API_KEY   # or relative: from .config import ...
```
(adjust `validate_configuration()` in main.py if it inspects the config module — it should now
treat placeholders as invalid and accept env vars; its error message already mentions env vars.)

## Patch 4 — README.md

- Replace config-file instructions with:
  ```
  export ALGOGENE_USER=...      # or setx on Windows
  export ALGOGENE_API_KEY=...
  ```
- Replace `python main.py` with either:
  - `algogene-mcp-server` (console script, after this patch), or
  - `python -m algogene_mcp_server.main`
- Add one-liner client configs:
  - Claude Desktop/Cursor/Cline: `{"mcpServers":{"algogene":{"command":"uvx","args":["algogene-mcp-server"]}}}` (env vars via client env config)
  - pip fallback: `"command":"python","args":["-m","algogene_mcp_server.main"]`

## Definition of done

- [ ] `pip install algogene-mcp-server==0.1.9` in a clean venv → `algogene-mcp-server --help` runs
- [ ] `ALGOGENE_USER=x ALGOGENE_API_KEY=y algogene-mcp-server` starts STDIO and answers `initialize`
- [ ] No dependency on PyPI `mcp-server` anywhere (grep the repo)
- [ ] `uvx algogene-mcp-server` works
- Then: bump `algogene-mcp-publish/server.json` versions to 0.1.9 and publish to the registry.
