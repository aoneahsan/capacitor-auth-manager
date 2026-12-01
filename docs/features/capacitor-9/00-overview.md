# Capacitor 9 release plan

## Scope and order

This run updates the published `capacitor-auth-manager` plugin from the Capacitor 8 line to a Capacitor 9-only major release. The existing 3.x line remains available for Capacitor 7/8 consumers. After package publication, update the private `test-consumer` and the separate docs site where version requirements and native setup are documented. Do not begin Native Update until the owner reviews this release.

1. Capture the current manifest, native configuration, issue queue, tarball and registry versions. Read Capacitor's 8-to-9 plugin and app guides and the package's Android/iOS instructions.
2. Update `package.json`, `yarn.lock`, `CapacitorAuthManager.podspec`, `android/build.gradle`, Android consumer R8 rules, and any active Java/Swift call sites affected by removed APIs. Keep `@trapezedev/configure`, `apps-config.yaml` and `sync:apps-config`. Check whether `googleid:1.2.1` passes debug plus minified release with AGP 9. Retain `play-services-auth:21.6.0` only while its fallback is required and the 22.x API cannot replace it.
3. Update the package's README, AI integration guide, changelog and `docs/PACKAGES.md` for the verified support range, iOS 16 floor and Android SDK/AGP requirements. Fix directly overlapping README issue ISSUE-014. Record a measured hold for any upstream package that cannot advance. Update existing issue entries rather than creating duplicates.
4. Build the candidate; run strict typecheck, ESLint, existing behavior tests, tarball smoke, Android native smoke with debug and minified release, podspec syntax and package content comparison against 3.2.2. Run the iOS native smoke on macOS if available; otherwise leave that specific gate unverified. Check the exported entry points from the packed archive and scan it for secrets and internal files.
5. Commit and push the public package to `o/main`, publish the major using the existing npm publishing gate, and verify the registry artifact. Then update the private test consumer and public docs site to describe the released version, run their relevant gates and push their own branches. Stop for owner review.

## Data, compatibility and security

No data schema or hosted service changes. The `signIn` credential shape, provider registry and Google-first behavior must remain stable. Do not print tokens, include Firebase in the plugin, weaken typecheck/lint/test gates, or hide R8 errors with broad `-dontwarn` rules. A package peer claim requires the clean Capacitor 9 consumer build; a native compile does not prove sign-in on a device. TypeScript stays at its supported 6.0.3 pin while the current parser and Capacitor CLI reject TypeScript 7.

## Success and rollback

Success means the published major declares Capacitor 9 peers, its Android debug and minified release consumer builds pass, all JS exports and CLI resolve from the npm archive, iOS metadata is on the v9 floor, and package/docs records agree. If a published version is broken, deprecate that exact npm version, fix forward with a patch, and keep the 3.x line intact. Do not force-push or unpublish.

## Owner verification

Real Google sign-in on Android and iOS, especially Play-installed fallback behavior, needs a configured device and is an owner check. The owner reviews this package after the published release before work starts on Native Update.

## Post-release Google API 22 check (2026-12-01)

Google removed `com.google.android.gms.auth.api.signin.*` in `play-services-auth:22.0.0` and directs Android authentication to Credential Manager. The package already implements `GetGoogleIdOption` and `GetSignInWithGoogleOption` in `GoogleCredentialManagerSignIn.java`, but version 3.0.0 using that path alone failed before showing an account picker in Play-installed apps. A detached trial worktree removes `GoogleLegacySignIn.java`, points `android/build.gradle` at 22.0.0 and routes the default to Credential Manager. Build a packed Capacitor 9 consumer in debug and R8-minified release to establish source compatibility. The trial changes stay out of the published branch until Play-installed device sign-in succeeds on Android 14+ with the Google credential provider enabled and disabled, and the result shape, sign-out and token-refresh behavior are checked. No data/schema change or secret logging is allowed. Then remove the legacy flow option and its docs together in a major release; update the consumer and docs after registry verification. If the device path fails, retain 21.6.0 and attach the redacted exception/path evidence to ISSUE-010; never ship a compile-only replacement. Rollback from a bad published release is a forward patch and exact-version npm deprecation, without unpublishing or rewriting history.
