# Architecture and Execution Paths

## Python Desktop Path

The Python application uses:

- Flask for the local HTTP/API layer.
- pywebview to present the local web interface in a desktop window.
- SQLAlchemy and SQLite for local persistence.
- `graduation_study_hub.html` as the main interface document.
- Local directories for uploaded files, converted PDFs, backups, sounds, and other application data.

The Windows release script invokes PyInstaller with `server.py` as its entry point.

## TypeScript / Express Path

The repository also includes a TypeScript server:

- `server.ts` is the Express application entry point.
- `src/utils/storageEngine.ts` contains storage and recovery utilities.
- `src/utils/storageEngine.test.ts` contains the declared test target.
- `package.json` defines the development, start, build, and test commands.

The TypeScript server uses its own JSON state and backup directories as declared in `server.ts`.

## Important Integration Boundary

The Python desktop runtime and the TypeScript server are separate execution paths in the current source tree. The Python PyInstaller release script does not package `server.ts`; npm scripts do not build the Python desktop executable.

Before consolidating or changing either path, decide which runtime is authoritative and verify how the UI, persistence format, and release workflow are expected to align. This documentation records the current split and does not choose or modify an implementation.
