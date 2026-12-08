# Development and Release Guide

## TypeScript / Express Workflow

The npm scripts currently declared in `package.json` are:

```bash
npm install
npm run dev
npm run build
npm test
npm start
```

| Command | Defined action |
| --- | --- |
| `npm run dev` | Run `server.ts` through tsx |
| `npm run build` | Run `tsc --noEmit` |
| `npm test` | Run the storage-engine test file through tsx |
| `npm start` | Run `server.ts` through tsx |

## Python Desktop Release

On Windows, `build_release.bat`:

1. Installs the declared Python packaging/runtime dependencies.
2. Runs `download_vendor.py` to prepare offline UI assets.
3. Runs `generate_icon.py`.
4. Invokes PyInstaller with `server.py` as the entry point.
5. Produces `dist/StudyHub.exe` when packaging succeeds.

## Before Releasing

- Decide which runtime is intended for the release.
- Run the appropriate test/build commands for that runtime.
- Verify the application on a clean Windows machine.
- Confirm that user data is stored outside the source checkout.
- Do not publish a database or browser profile with the release.

This guide records the scripts currently in the repository. A successful build or test is not claimed by this documentation change.
