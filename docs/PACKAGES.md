# Package inventory

Last Updated: 2026-11-22 (Angular 22.3.0, Rollup 4.68.8, Trapeze 7.1.13, typescript-eslint 8.73.0 (minimatch 11, recursive audit clean), Vue 3.5.46; TypeScript still ~6.0.3, typescript-eslint 8.73.0 peers <6.1.0). Earlier 2026-11-16 (Node 26.13.1 fleet pass: dev `.nvmrc` 24 → 26.13.1, consumer `engines.node >=24.0.0` unchanged; Capacitor 8.6.2, Angular 22.2.6, ESLint 10.15, Prettier 3.10.1, Rollup 4.68.3, typescript-eslint 8.72.2, Vue 3.5.45; no majors). Earlier 2026-11-04 (Capacitor 8.6, `tslib` 2.9.1, ESLint 10.14, Rollup 4.67, typescript-eslint 8.72, Angular 22.2.4)

Package manager: Yarn 4.18.1. The committed lock resolves the current compatible patch releases inside the
declared ranges; the production package version remains 3.0.0 because this pass changes development tooling
and dependency resolution only. The recursive package audit reports zero advisories.

| Dependency | Range | Purpose |
|---|---|---|
| `tslib` | `^2.9.1` | TypeScript runtime helpers |
| `@angular/common` | `^22.3.0` | Angular adapter templates/module dependency |
| `@angular/core` | `^22.3.0` | Angular adapter injection and decorators |
| `@angular/platform-browser` | `^22.3.0` | Required Angular router peer for build/smoke |
| `@angular/router` | `^22.3.0` | Angular route guards |
| `@capacitor/android` | `^8.6.2` | Native Android compile consumer |
| `@capacitor/cli` | `^8.6.2` | Native consumer setup and sync |
| `@capacitor/core` | `^8.6.2` | Plugin bridge; required runtime peer |
| `@capacitor/ios` | `^8.6.2` | Native iOS compile consumer |
| `@capacitor/preferences` | `^8.0.1` | Optional metadata storage peer |
| `@rollup/plugin-json` | `^6.1.0` | JSON import support |
| `@rollup/plugin-node-resolve` | `^16.0.3` | Bundled module resolution |
| `@trapezedev/configure` | `^7.1.13` | Required native configuration tooling |
| `@types/node` | `^26.6.6` | Build/test Node declarations |
| `@types/react` | `^19.3.0` | React adapter declarations |
| `eslint` | `^10.15.0` | Static lint checks |
| `prettier` | `^3.10.1` | Formatting |
| `react` | `^19.3.1` | Optional React adapter peer and smoke checks |
| `rimraf` | `^6.1.4` | Clean generated artifacts |
| `rollup` | `^4.68.8` | IIFE and CommonJS output |
| `rxjs` | `^7.8.2` | Angular observables; optional peer |
| `typescript` | `~6.0.3` | Compiler; pin ~6.0.3 because TS7 removes toolchain JS APIs |
| `typescript-eslint` | `^8.73.0` | ESLint TypeScript parser/rules |
| `vue` | `^3.5.46` | Optional Vue adapter peer |

## Native dependencies

Android uses play-services-auth 21.6.0 (GoogleSignIn, the default path since 3.1.0), Credential Manager 1.6.0, googleid 1.1.1, AppCompat 1.8.0, JDK 21, and SDK 36. The Gradle plugin stays on the Capacitor 8 template-compatible 8.13.0 line; moving independently to AGP 9 is not supported by that host template. Recheck when Capacitor's stable Android template adopts AGP 9. GoogleSignIn 10.x requires iOS 15. The package removed security-crypto: credentials remain in memory instead of using its deprecated encrypted-preferences API.

## Toolchain pin and temporary transitive fixes

TypeScript remains ~6.0.3: typescript-eslint still peers below 6.1 and Capacitor CLI needs the TypeScript JS API. Recheck TS7 after both support it; remove the pin after typecheck/lint/cap sync and consumer tests pass. No warnings are suppressed.

The latest plist 3.1.1 pins vulnerable xmldom 0.9.10; the scoped `plist/@xmldom/xmldom` resolution uses patched 0.9.12. The latest xcode 3.0.1 uses vulnerable uuid 7; the scoped `xcode/uuid` resolution uses the patched CommonJS-capable 11.1.1 release. These are development-tool dependencies, not this library's runtime dependencies. Recheck when either parent updates; remove each scoped resolution when the normal lockfile resolves a patched release and native/CLI smoke checks pass.

Runtime dependency is tslib only. Framework/Capacitor peers belong to the consuming application; its lockfile and security audit remain its responsibility. Trapeze's empty apps-config.yaml is intentional: this library has no application IDs or native application targets to rewrite. Consumer apps maintain their own platform configuration.

Googleid remains 1.1.1: 1.2.1 carries Kotlin 2.4 metadata which the current Capacitor 8 AGP 8.13 lint cannot parse. Debug compilation passed with 1.2.1, but minified release validation exposed the mismatch. Recheck when Capacitor adopts a compatible lint/R8 toolchain; update googleid after clean debug and minified-release builds without metadata errors. The stable pin is explicit; no lint suppression is used.

play-services-auth is pinned to **21.6.0**: 22.0.0 removed `com.google.android.gms.auth.api.signin.*` (verified 2026-10-29 by listing the classes in both AARs), and GoogleSignIn is the default Android path since 3.1.0 because Credential Manager alone refused Play-installed builds. `credentials-play-services-auth` 1.6.0 pulls 21.1.1, so Gradle resolves the pin. Recheck when Google ships a supported 22.x replacement for silent ID-token sign-in; then the legacy path and this pin go together.
