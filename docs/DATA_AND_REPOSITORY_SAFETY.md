# Data and Repository Safety

## Runtime Paths

The source code uses local data directories for application state, backups, uploaded documents, converted output, sounds, and WebView storage. The current Git tree also includes a SQLite database and Python build/runtime artifacts.

## Public Repository Warning

This repository is publicly accessible and currently tracks runtime and generated files. The tracked paths include application-state JSON and backup files, database files, packaged output, Python bytecode, and WebView browser-profile data. The WebView profile includes files named for browser cookies and login storage.

Do not inspect, share, or redistribute those files as project examples. They may contain personal application state or browser/session data.

## Recommended Remediation

1. Restrict repository access while cleanup is in progress.
2. Preserve any required local app data separately before removing runtime artifacts from Git.
3. Remove database, backup, WebView, cache, Python bytecode, and build-output paths from the current repository tree.
4. Review Git history and rewrite it if browser/session data or other sensitive material was committed.
5. Revoke or rotate credentials and sessions that may have been exposed.
6. Keep the updated `.gitignore` in place to prevent recurrence.

The ignore file added in this update protects future commits only. It does not remove the tracked files or erase previous history.
