# Study Hub — Development Workspace

Study Hub is a local desktop study utility with a web-based interface. This repository contains the application sources and the tooling used to run or package the desktop application.

## Current Repository Layout

The current branch contains two application entry paths:

| Entry point | Role |
| --- | --- |
| `server.py` | Python desktop runtime using Flask and pywebview; also used by the Windows PyInstaller release script |
| `server.ts` | TypeScript/Express server entry point |
| `src/utils/` | TypeScript storage and recovery utilities, including tests |
| `graduation_study_hub.html` | Main HTML interface |
| `package.json` | npm scripts and TypeScript/Express dependencies |
| `build_release.bat` | Windows packaging workflow for the Python desktop entry point |
| `download_vendor.py` | Prepares offline UI libraries |
| `generate_icon.py` | Generates the desktop application icon |
| `vendor/` | Downloaded frontend assets used by the packaged application |

**Execution-path note:** `npm run dev`, `npm start`, and the TypeScript test/build scripts operate on the TypeScript/Express path. The Windows `build_release.bat` script packages `server.py` instead. These are distinct paths in the current repository and should not be assumed to be interchangeable.

## Development Commands

The commands below are defined in `package.json`:

```bash
npm install
npm run dev
npm run build
npm test
```

- `npm run dev` starts `server.ts` through tsx.
- `npm run build` runs the TypeScript compiler in no-emit mode.
- `npm test` runs the storage-engine test file.
- `npm start` starts the TypeScript server entry point.

For a Windows Python desktop package, run `build_release.bat` from the repository root. That path uses PyInstaller and `server.py`.

## Local Data and Privacy

Study Hub creates local state, backups, SQLite databases, uploaded/exported files, and an embedded browser profile. These are runtime data and must not be committed as source.

**Repository hygiene warning:** this repository currently contains tracked runtime/build artifacts, including application state, a database, packaged output, Python cache, and WebView profile files. Some WebView files are associated with browser history, cookies, and login storage. The repository is public. Consider restricting repository access while these files are reviewed and cleaned. Preserve needed local data before removing tracked runtime artifacts, and review Git history if sensitive browser/session data was committed. Revoke or rotate any real credentials or sessions that may have been exposed.

The `.gitignore` added here blocks future additions; it does not remove already tracked files or erase previous commits.

## Documentation

- [Architecture and execution paths](docs/ARCHITECTURE.md)
- [Development and release guide](docs/DEVELOPMENT.md)
- [Data and repository safety](docs/DATA_AND_REPOSITORY_SAFETY.md)
