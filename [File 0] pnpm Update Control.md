# pnpm Update Management

A reminder on how to update dependencies **per project folder** (e.g. `template/`, `official/`), not from the repo root. Each folder has its own `package.json` and `pnpm-workspace.yaml`, so updates must run inside it.

`<dir>` = the project folder you want to update.

## Steps

### 1. Enter the project folder

```bash
cd "<dir>"
```

Quote the path — this repo lives under a directory containing a space (`Coding Project`).

### 2. Set `minimumReleaseAge: 0` in `pnpm-workspace.yaml`

This setting blocks packages published more recently than the given number of minutes. Set it to `0` so the newest releases are eligible:

```yaml
allowBuilds:
  esbuild: true
minimumReleaseAge: 0
```

If `pnpm-workspace.yaml` does not exist at `<dir>` (a project that has never been a workspace root has none), create it with exactly this content rather than relying on `pnpm` to generate one:

```yaml
allowBuilds:
  esbuild: true
minimumReleaseAge: 0
```

Add the key if missing; change it to `0` if set to a non-zero value. pnpm reads workspace settings from this file only when it sits in the folder you run the command from, which is why the update has to be scoped per project.

## Notes

- Repeat for each project folder — updating `template/` does not touch `official/`.
- `pnpm outdated` (inside `<dir>`) previews what would change.
