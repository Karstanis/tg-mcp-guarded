# Bugs

## 2026-04-02 - Windows session registry test writes invalid JSON paths
- Symptoms: `tests/test_mcp_server_common_account_guard.py` failed on Windows, and live session conflict detection test returned `None`.
- Cause: the test wrote a Windows path into raw JSON text without escaping backslashes.
- Fix: switched the fixture payload to `json.dumps(...)`.
- How to verify: run `.\.venv_win\Scripts\python -m pytest tests\test_mcp_server_common_account_guard.py -q`.
- Status: fixed.

## 2026-04-02 - Architecture contract test scanned local Windows venv
- Symptoms: `tests/core/test_arch_contracts.py` failed after creating `.venv_win`, reporting `sys.path` hacks in local environment files.
- Cause: the test only ignored `venv/` with Unix-style separators and did not exclude `.venv*` directories.
- Fix: normalized path separators and excluded `venv`, `.venv`, and `.venv*` directories.
- How to verify: run `.\.venv_win\Scripts\python -m pytest tests\core\test_arch_contracts.py -q`.
- Status: fixed.
