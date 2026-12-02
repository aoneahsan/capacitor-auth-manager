# Package inventory

Last Updated: 2026-12-02. Version 4.0.0 targets Capacitor 9 only. The 3.x line remains available for Capacitor 7/8 applications.

Yarn 4.18.1 owns the lockfile. `tslib` is the sole runtime dependency; Capacitor and framework packages are consumer peers. This release uses Capacitor core, CLI, Android and iOS 9.0.0, Preferences 9.0.2, ESLint 10.16.0, Rollup 4.69.2 and typescript-eslint 8.74.0. Other direct development dependencies were updated to their current compatible stable releases in `package.json` and `yarn.lock`.

The 2026-12-02 direct dependency pass advanced Angular `common`, `core`, `platform-browser` and `router` from 22.3.0 to 22.3.2. No runtime dependency or published peer range changed; TypeScript remains on the measured 6.0.3 hold below. Forced typecheck, zero-warning lint, package build, 35 behavior tests and the packed ESM/CJS Node import passed. A clean Capacitor 9 consumer built Android debug and R8-minified release variants (206 Gradle tasks); this remains a compile check, not an OAuth sign-in result.

## Native dependencies and floors

Android uses Capacitor 9's AGP 9.4.1 toolchain with compile SDK 37 and minimum SDK 26. The plugin does not set a target SDK; the consuming app owns that setting. The clean consumer's debug and minified release builds both pass. `googleid` advances from 1.1.1 to 1.2.1; its previous Kotlin metadata failure under the Capacitor 8 toolchain did not recur under AGP 9. Credential Manager remains 1.6.0 and AppCompat remains 1.8.0. JDK 21 is used for native builds.

Gradle 9.8.2 reports one upstream deprecation while applying AGP 9.4.1: `Configuration.setVisible(boolean)`, scheduled for removal in Gradle 11. `--warning-mode all` locates it at the application plugin application line; the debug and minified release builds pass. Recheck on the next AGP/Gradle update and remove this note when the warning disappears.

iOS now requires deployment target 16 and Capacitor iOS 9. The CocoaPods dependency is `Capacitor >= 9, < 10`; GoogleSignIn remains 10.x. The podspec was checked on Linux, but an iOS compile and device OAuth flow require macOS and configured clients.

`com.google.android.gms:play-services-auth` stays at **21.6.0**. [Google's 22.0.0 release notes](https://developers.google.com/android/guides/releases) remove the legacy Google Sign-In API and name [Credential Manager](https://developer.android.com/identity/sign-in/credential-manager-siwg-implementation) as its replacement. That replacement already exists in this package, but Credential Manager alone failed before showing an account picker in Play-installed apps on 3.0.0. A detached trial of 22.0.0 with the legacy path removed passed a packed Capacitor 9 consumer's debug and R8-minified release builds on 2026-12-01; it did not test sign-in. A Play-installed Android 14+ device check of both credential-provider states, sign-out and token refresh gates the native behavior change. See ISSUE-010 and the post-release plan. Recheck when that evidence is available and on each stable Credential Manager or Play Services Auth release.

## Toolchain hold

TypeScript remains `~6.0.3`. Current typescript-eslint 8.74.0 declares `<6.1.0`, and the Capacitor CLI still calls TypeScript's removed JavaScript API. TypeScript 7 is not a valid upgrade while both tools reject it; dropping typescript-eslint would remove the existing typed lint rules and weaken the gate. Recheck both upstream releases, then require a clean forced typecheck, zero-warning ESLint, package tests and Capacitor 9 native smoke before removing the pin. No errors or warnings are suppressed.

The scoped `plist/@xmldom/xmldom` resolution selects patched 0.9.12 because plist 3.1.1 resolves vulnerable 0.9.10. The scoped `xcode/uuid` resolution selects patched CommonJS-capable 11.1.1 because xcode 3.0.1 resolves vulnerable uuid 7. Recheck when either parent updates; remove a resolution when the normal lockfile resolves a patched version and CLI/native smoke passes.

Trapeze's empty `apps-config.yaml` is intentional: this library has no application IDs to rewrite. Consumer apps maintain their own platform configuration. A native compile verifies compatibility of the build, not Google sign-in on a configured device.
