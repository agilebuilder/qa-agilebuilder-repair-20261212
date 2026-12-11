# AgileBuilder QA fixture — 2026-12-12

This repository exists only for the AgileBuilder repair regression tests dated 2026-12-12.
It is disposable test data, not a production application or a production template.

The fixture renders an `appName` variable into a text filename and its contents.
Its optional `after_write` hook only writes `qa-hook.txt` in the generated test directory.
Hooks remain disabled unless the tester explicitly enables them.

No credentials or user information belong in this repository.

This test branch covers continue. The optional after_write hook intentionally exits with code 7.
