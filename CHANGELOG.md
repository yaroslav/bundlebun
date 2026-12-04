## [0.5.3] - 2026-12-04

- Fixed a `NoMethodError` that broke Rails app boot since 0.5.1 [#21], reported by @denjamio.

## [0.5.2] - 2026-11-19

- Works with json 3.x.

## [0.5.1] - 2026-09-02

- bundlebun is now Ractor-ready.
- Zeitwerk is no longer a dependency.
- Bun binaries are now verified against the SHA256 checksums Bun publishes in `SHASUMS256.txt` while building the platform gems. A missing or mismatched checksum aborts the build, so a tampered or corrupted binary is never packaged into a released gem.

## [0.5.0] - 2026-04-30

- Now including Bun builds for `linux-musl` Linux variants [#16].
- Existing Linux variants are now labeled as `linux-gnu`
- No code changes.

## [0.4.2] - 2026-04-12

- It makes no sense to run Bun without arguments, so no-argument `Bundlebun.call` / `exec` / `system` calls now raise `ArgumentError`.
- `Bundlebun::Runner.binstub_path` and `full_binstub_path` are now memoized, matching the existing pattern used by `binary_path` and `full_directory`. Avoids redundant string and `File.expand_path` work on every integration command build.

## [0.4.1] - 2026-03-08

- Bun is now executed with argv-safe `exec` / `system` calls instead of flattening arguments into a single string to preserve values with spaces correctly.
- `rake bun:install:package` and `rake bun:install:procfile` no longer crash in non-interactive environments when stdin is closed.

## [0.4.0] - 2026-02-01

- `Bundlebun.system(args)` method: runs Bun as a subprocess and returns to Ruby. Returns `true` if Bun exited successfully. Use this when you need to continue executing Ruby code after Bun finishes.
- Default behaviour remains: `Bundlebun.()` / `Bundlebun.call` / `Bundlebun.exec` all replace the current Ruby process with Bun (never return). This is what binstubs and wrappers use.

- ActiveSupport::Notifications instrumentation added. `system.bundlebun` for  `Bundlebun.system` calls, `exec.bundlebun` for exec calls (binstubs, wrappers). Payload: `{ command: args }`.
- Added RBS type signatures for the public API

## [0.3.0] - 2026-01-29

- New `rake bun:install:package` task: automatically migrates `package.json` scripts to use `bin/bun`. Replaces calls to `bun`, `bunx`, `npx`, `npm run`, `yarn run`, `pnpm run`, and `pnpm exec` with their `bin/bun` equivalents. Asks for confirmation.
- New `rake bun:install:procfile` task: automatically migrates `Procfile` and `Procfile.*` files to use `bin/bun`. Same as above.
- Both tasks are automatically invoked by `rake bun:install` when the relevant files are detected.

## [0.2.3] - 2025-12-17

- Update dependencies
- Minor documentation changes

## [0.2.2] - 2025-12-07

- Bundler 4.0 spec fixes
- Update dependencies

## [0.2.1] - 2025-05-28

- Update dependencies

## [0.2.0] - 2025-01-30

- It is now recommended to include `gem bundlebun` after other existing frontend-related gems in your `Gemfile`. That removes the need to install one-liner initializer monkeypatches for most cases. The gem detects and loads all integrations when loaded. Alternatively, the developer can call integration monkey-patches (`Bundlebun::Integrations::Something.bun!`) directly.
- bundlebun now adds the bundled bun executable to `PATH`, both on Unix-like and Windows environments. This improves the support for other frontend-related libraries and gems: we don't have to monkey-patch libraries _all the time_, just when we need it.
- While there still might be some issues, I am trying to ensure proper Windows (non-WSL) support for this gem, for a plug&play experience for Windows Ruby developers.
- The vite-ruby integration is reworked. We don't touch the existing `bin/vite` binstub anymore. Instead, we install `bin/bun-vite` that will run Vite with Bun and use it with ruby-vite's `vite.json`. We modify the existing config file, or install a sample one.
- The `bun:install:rails` Rake task is now `bun:install:bundling-rails`, as it only activates from `bun:install` if Cssbundling or Jsbundling are detected, does not have to do a lot with Rails itself.
- For Windows, the gem now installs a `bin/bun.cmd` binstub, as well as `bin/bun-vite.cmd` for use with vite-ruby. If the integration was already installed, but there are no Windows binstubs in sight, run `rake bun:install` again.
- The ExecJS test is now a proper integration test, like the other integration tests.
- bundlebun is now properly tested on Windows (Windows Server 2025 on GitHub Actions).

## [0.1.2] - 2024-12-21

- Integration specs now test bundlebun + Bun against vite-ruby and cssbundling-rails + jsbundling-rails with positive real-world scenarios
- Minor internal task changes
- No major code changes

## [0.1.1] - 2024-12-17

- Switch to Yard documentation format from RDoc
- No major code changes

## [0.1.0] - 2024-12-15

- Initial release
