# Parade

[![CI](https://github.com/akabekobeko/parade/actions/workflows/ci.yml/badge.svg)](https://github.com/akabekobeko/parade/actions/workflows/ci.yml)

Cross-platform music player powered by Electron

**Website:** <https://akabekobeko.github.io/parade/> ([日本語](https://akabekobeko.github.io/parade/ja/)) · **Download:** <https://akabekobeko.github.io/parade/download/>

## Getting Started

### Prerequisites

This project uses [mise](https://mise.jdx.dev/) to manage tool versions (Node.js, pnpm, etc.).

Install mise by following the official guide: [Getting Started - mise](https://mise.jdx.dev/getting-started.html)

### Setup

First, create a new project from this template using one of the following methods:

```sh
# Using npx
npx tiged akabekobeko/electron-starter my-app

# Using pnpm
pnpm dlx tiged akabekobeko/electron-starter my-app
```

Then install dependencies and run the interactive setup:

```sh
cd my-app
mise install
pnpm install
pnpm run init
```

`pnpm run init` interactively sets your app's package name, product name, description, app ID, and LICENSE copyright.

After setup, start the development server:

```sh
pnpm run dev
```

## File Structure

```
/
├── scripts/                     # Development tools
├── web/                         # Official website (Astro, GitHub Pages)
├── src/
│   ├── main/
│   │   ├── main.ts              # Main process entry point
│   │   └── vite.config.ts
│   ├── preload/
│   │   ├── preload.ts           # Preload script entry point
│   │   └── vite.config.ts
│   └── renderer/
│       ├── components/
│       │   ├── app/             # Application-specific components
│       │   └── ui/              # shadcn/ui components
│       ├── libs/                # Shared libraries
│       ├── App.css
│       ├── App.tsx
│       ├── index.html
│       ├── renderer.tsx         # Renderer process entry point
│       ├── vite-env.d.ts
│       └── vite.config.ts
├── biome.json
├── components.json              # shadcn/ui configuration
├── electron-builder.yml
├── tsconfig.json
├── tsconfig.node.json           # main / preload
├── tsconfig.scripts.json        # scripts (type-check only)
├── tsconfig.web.json            # renderer
└── vitest.config.ts
```

## Scripts

| Script         | Description                                                |
| -------------- | ---------------------------------------------------------- |
| `init`         | Initialize the project with your app name, ID, and license |
| `dev`          | Start the development server                               |
| `demo`         | Start the development server on the demo data              |
| `demo:assets`  | Generate the demo data again (macOS only)                  |
| `build`        | Build all processes (main, preload, renderer)              |
| `typecheck`    | Run TypeScript type checking                               |
| `package`      | Build and package the app with electron-builder            |
| `icons`        | Rasterise `build/icon.svg` into the app icons (macOS only) |
| `sync-targets` | Sync tsconfig targets with the installed Electron version  |
| `shadcn`       | Run the shadcn CLI against the renderer tsconfig           |

## Website

The official website (<https://akabekobeko.github.io/parade/>) lives in `web/` as a separate package of the pnpm workspace, built with Astro. It is not part of the app build or package. Run its scripts from the root with the workspace filter:

```sh
pnpm --filter parade-web dev      # http://localhost:4321/parade/
pnpm --filter parade-web build    # web/dist/
pnpm --filter parade-web preview
pnpm --filter parade-web check    # astro sync + tsc (content mapper)
pnpm --filter parade-web format   # Prettier for .astro files
```

Pushing changes under `web/` to `main` publishes the site through `.github/workflows/pages.yml`. See [web/README.md](web/README.md) and the specification in [docs/specs/web](docs/specs/web/README.md) (Japanese).

## Development userData Directory

When running in development (`pnpm run dev`), the app runs on the shared Electron binary, so Electron's `userData` path would default to a generic `Electron` directory shared by every Electron app in development. To make development use the same data (library DB, settings, artwork) as the packaged app, `src/main/main.ts` redirects `userData` to the directory named after the `productName` field in `package.json`, which is the same directory electron-builder gives the packaged app:

- macOS: `~/Library/Application Support/<productName>`
- Windows: `%APPDATA%\<productName>`
- Linux: `~/.config/<productName>`

The product name is injected into the main process at build time via Vite's `define` option (`src/main/vite.config.ts`).

Notes:

- **Packaged builds are not affected.** The redirect only applies when `app.isPackaged` is `false`. This is a runtime check on purpose: a production bundle started unpackaged (`pnpm build && electron .`) must still use the shared directory rather than the stale `Electron` one.
- Keep `productName` in `package.json` and `electron-builder.yml` identical. If they differ, development and the packaged app end up with separate directories.
- Development and the packaged app share one library DB, so running a development build with newer migrations upgrades that DB for the packaged app as well.

## Demo Mode

`pnpm demo` starts the development environment on a fictional library, for taking screenshots without real artists or songs. The demo data is not kept in the repository: it is generated into a versioned `demo-N` directory under the userData directory above (macOS only, needs the network) and reused until `DEMO_ASSETS_VERSION` in `scripts/demo/assets/generateDemoAssets.ts` changes. `userData` is redirected there through the `PARADE_USER_DATA_DIR` environment variable, so the regular library is never read or changed. The variable is only honoured by unpackaged runs. See [docs/demo/README.md](docs/demo/README.md) (Japanese) for the data and how to regenerate it.

## Development-only Code

Diagnostics that help while developing but must not ship (request logs, `console.warn` details that the UI already reports in its own words) are wrapped in `if (import.meta.env.DEV) { ... }`. Vite replaces `import.meta.env.DEV` with a literal at build time and the bundler removes the dead branch, so the production bundle carries neither the code nor its strings. Vite ties `import.meta.env.DEV` to `NODE_ENV`, not to `--mode`, and honours a `NODE_ENV` already present in the environment, so the main and preload vite configs derive `NODE_ENV` from the mode themselves: `scripts/dev.ts` builds in development mode (`true`), `pnpm build` / `pnpm package` build in production mode (`false`), whatever the caller's shell exports; vitest runs with `true`, so tests still exercise those branches. Use this for code that only exists for diagnosis. Facts about the running process, such as the userData redirect above, stay on runtime checks like `app.isPackaged`.

## Startup Trace

`pnpm build:trace` builds the app with a startup timeline printed to stdout: the elapsed time since the OS created the process at each milestone of the main process (first JS line, `ready`, DB open, window creation), the page load, and the Renderer (module evaluation, settings, first React commit, the Artist view's queries and their first paint).

```sh
pnpm build:trace
./node_modules/.bin/electron dist-trace/main/main.js
```

The script runs the regular production builds with `--mode trace`, which defines the build-time constant `__STARTUP_TRACE__` as `true` in the main and Renderer bundles (`src/main/vite.config.ts`, `src/renderer/vite.config.ts`) and writes them to `dist-trace/` instead of `dist/`, so electron-builder (which packages `dist/`) can never pick up a trace build. `pnpm build` / `pnpm package` define the constant as `false`, so the bundler removes the trace logic (`src/main/startupTrace.ts`, `src/renderer/startupMark.tsx`) together with the mark calls spread through the app; at most a few short label strings remain in the shipped bundles. The trace mode is still a production build in every other respect, so the numbers describe what ships. The Renderer emits its marks as `console.info` messages that the main process prints on the same time axis, once per label. Add `PARADE_USER_DATA_DIR` (see Demo Mode) to measure against the demo library instead of the real one.

The Renderer marks are also User Timing marks (`performance.mark`), and the trace build writes a source map, so the time between two marks can be broken down with a Chromium trace of the same run. The JSON trace loads into the DevTools Performance panel or Perfetto; the `disabled-by-default-v8.cpu_profiler` category adds a sampling profile of the JavaScript, whose minified positions map back to the sources through `dist-trace/renderer/assets/*.js.map`:

```sh
./node_modules/.bin/electron \
  --trace-startup="devtools.timeline,disabled-by-default-devtools.timeline,blink,blink.user_timing,v8,disabled-by-default-v8.cpu_profiler" \
  --trace-startup-format=json --trace-startup-file=/tmp/parade-startup.json --trace-startup-duration=6 \
  dist-trace/main/main.js
```

## Adding shadcn/ui Components

shadcn/ui components live in `src/renderer/components/ui/` and use the `@/*` path alias defined in `tsconfig.web.json`. Use the `shadcn` script to add components:

```sh
pnpm shadcn add button
```

The script wraps the `shadcn` CLI with `TS_NODE_PROJECT=tsconfig.web.json` so the CLI loads the renderer's path alias from `tsconfig.web.json` instead of the root `tsconfig.json` (which only orchestrates project references). Without this, the CLI cannot resolve `@/*` and rewrites external imports such as `@base-ui/react/<name>` into broken local paths.

After the CLI finishes, the wrapper runs `biome check --write src/renderer` to format and tidy the generated files. The env var is applied via `scripts/shadcn.ts` so the script works on Windows without `cross-env`.

> **Note:** Run `pnpm shadcn ...` rather than `pnpm dlx shadcn@latest ...` so the wrapper (and the post-add formatting) is applied.

## Updating Electron

After upgrading the Electron version in `package.json`:

```sh
pnpm install
pnpm run sync-targets
mise install
```

`sync-targets` detects the Chrome and Node.js versions bundled with the installed Electron, then updates the following files:

- `tsconfig.node.json` / `tsconfig.web.json` — `target` and `module`
- `src/main/vite.config.ts` / `src/preload/vite.config.ts` — `build.target` (`node{major}`)
- `src/renderer/vite.config.ts` — `build.target` (`chrome{major}`)
- `mise.toml` — `node` version (matching the bundled Node.js version)

If the Node.js major version changed, `mise install` installs the new version.

## Updating pnpm

Node.js is pinned to the version bundled with Electron, but pnpm can be updated independently. Use `mise` to update only pnpm in `mise.toml`:

```sh
mise up --bump pnpm
```

The `--bump` flag rewrites the pinned version in `mise.toml` to the latest available release. Without it, `mise up` only upgrades within the existing range, so a fully-pinned version (e.g. `10.33.0`) is left unchanged. Add `--dry-run` to preview the change before applying it.
