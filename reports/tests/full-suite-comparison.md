# Full suite: tabs/overlay against origin/main

Same machine (Linux, Python 3.13.18, Qt offscreen), same command in each checkout:

    PYTHONPATH=tools/ui_audit/shims QT_QPA_PLATFORM=offscreen python -m pytest -q -p no:cacheprovider -n auto -rfE tests/

| Branch | Commit | Passed | Failed | Errors | Skipped | xfailed |
|---|---|---|---|---|---|---|
| tabs/overlay | 3eb88a4 | 5852 | 277 | 700 | 349 | 1 |
| origin/main | e7bae8f | 4720 | 277 | 700 | 349 | 0 |

The 977 failing or erroring test ids are the same set on both branches (compared id by id: none new, none gone). They are Windows-only tests (registry, winreg, Windows paths and the launcher log) that fail on Linux before and after. The branch adds 1132 passing tests and one strict xfail (`test_a_bare_tab_leaves_a_tab_hotkey_box`, the open HotkeyEdit finding in spec §10).

Logs: `full-suite-tabs-overlay.txt`, `full-suite-origin-main.txt`.
