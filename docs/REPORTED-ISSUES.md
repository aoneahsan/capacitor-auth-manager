# Reported issues

Open entries below. Resolved entries remain in [RESOLVED-ISSUES.md](./RESOLVED-ISSUES.md).

### ISSUE-015 — The privacy page and a docs card name only Credential Manager; a card says "secure by default"

**Status:** OPEN · **Reported:** 2026-11-27 from the product PDF series (point-of-view batches 2–11) · **Affects:** the docs site's privacy page (Android row) and home cards

**Symptom.** The privacy page's Android row and a docs home card name only Android Credential Manager, but since 3.1.0 the GoogleSignIn flow runs first and Credential Manager is the fallback. Another home card says "secure by default", a claim the Story Bible bars without evidence.

**Suggested fix.** Describe both Android flows in their real order on the privacy page and the card; replace "secure by default" with the specific behaviour (what is stored, where, under which keys).

### ISSUE-014 — The README's persistence value and getIdToken type are wrong

**Status:** OPEN · **Reported:** 2026-11-27 from the product PDF series · **Affects:** `README.md` (configuration and API reference)

**Symptom.** The README gives persistence `'none'`, but the config type takes `'memory'`; it types `getIdToken` as returning `string | null`, while the docs say `string`. A developer copying the README gets a type error or the wrong expectation.

**Suggested fix.** Generate (or check) the README's option and return types against `src/` types, and make the docs and README agree.

### ISSUE-013 — The docs site has no comparison pages, and the comparison data is past its refresh

**Status:** OPEN · **Reported:** 2026-11-27 from the product PDF series · **Affects:** `capacitor-auth-manager-docs` (`/compare` answers 404, rechecked 2026-11-27), `docs-data/comparison-hub/competitors.json` (14 rivals, `lastChecked` 2026-11-07)

**Symptom.** The data for 14 rivals exists, but no page renders it, so `/compare` is a 404; the data is also 20 days old, past the 14-day refresh.

**Suggested fix.** Refresh the data, then build the comparison hub pages from it (with both sitemaps), as the Comparison Hub standard asks.

### ISSUE-012 — The docs, README and brand kit still show the old shield mark

**Status:** OPEN · **Reported:** 2026-11-27 from the product PDF series · **Affects:** the docs site header, favicon and social card (`static/img`), the README logo, `brand-kit/README.md`

**Symptom.** The kit was redrawn on 9 Nov 2026 as an arch of bars, but the docs header, favicon, social card and the package README still show the earlier shield, and the kit's own README still describes it.

**Suggested fix.** Export the arch-of-bars set from the kit masters to the docs' `static/img` and the README, update `brand-kit/README.md`, redeploy the docs and publish the README with the next patch.

### ISSUE-009 — docs site: wrong web token claim, stale Android FAQ, theme and font not applied
- **Found:** 2026-11-03, LinkedIn card captures (docs build `main.85291707.js`).
- `/providers/overview` line 40 says `result.credential.idToken` is populated on web; the web popup returns no ID token.
  The `/platforms/android` Firebase snippet passes only `idToken`.
- FAQ line 16 says the package uses Credential Manager; since 3.1.0 Android tries GoogleSignIn first.
- The dark theme renders Infima's `#1b1b1d`, not the `#0b1220` declared in `custom.css:44-45`.
- `custom.css:23` names Inter but the font is never loaded, so pages render in the system font.
- **2026-11-09 progress:** Corrected token, peer, Android-flow and CI copy. Changed the dark selector to
  `html[data-theme='dark']` so it wins over Infima's equally targeted rule, and bundled Inter's Latin
  weights 400/500/600/700. The docs build passes; browser preview and live verification are still due.
- **2026-11-10:** the corrected copy is live with the 3.2.0 docs deploy (gh-pages `8674675`, bundle
  `main.81fd5662.js` = local). Still due: a live check of the dark theme colour and the Inter font.
- **Priority:** medium for the two content errors (developers copy them), low for theme and font.

### ISSUE-010 — Android build prints a deprecated-API note from `GoogleLegacySignIn.java`
- **Found:** 2026-11-04, the November package release pass; reported downstream in every consumer's Android build.
- **Where:** `android/src/main/java/com/aoneahsan/capacitor_auth_manager/GoogleLegacySignIn.java:7-14` imports
  `com.google.android.gms.auth.api.signin.*` from `play-services-auth:21.6.0` (`android/build.gradle`). Google
  deprecated that API, and 22.0.0 removed it.
- **Why it was not removed:** it is the FIRST path of the default `androidFlow: 'auto'`
  (`GoogleAuthProvider.java:14-24`). 3.0.0 used Credential Manager alone, and Play-installed production builds were
  refused before any account picker appeared (RESOLVED-ISSUES, the 3.1.0 fix). Dropping the legacy path brings
  that failure back. Hiding the note with `@SuppressWarnings` would be suppression, not a fix.
- **Fix plan:** (1) add device-side telemetry for which path signed the user in (`legacy` vs `credential-manager`) and
  the Credential Manager exception class when it fails, through the existing `AuthLogger`/result mapper; (2) on
  Play-installed builds of two production apps, test Android 14+ devices with Google enabled and disabled as the
  credential provider; (3) if Credential Manager passes, flip `auto` to Credential Manager first with the legacy
  fallback (minor), then remove `GoogleLegacySignIn` and `play-services-auth` in the next major. If it still
  fails without UI, keep the legacy path until Google ships a supported silent ID-token API, and re-check on every
  `play-services-auth` and `androidx.credentials` release.
- **2026-11-09 progress:** Release-build logcat now records the successful path and the Credential Manager
  exception class without account identifiers or token values. The packed package built in a clean Capacitor 8
  consumer for debug and minified release (281 Gradle tasks). The deprecated-API note remains. Play-installed
  device results are still needed before changing the default path or removing the legacy API.
- **2026-12-01 progress:** The 4.0.0 candidate builds in a clean Capacitor 9 consumer for Android debug and
  R8-minified release. GoogleSignIn remains the default path; the device check is still required before
  replacing it with a supported API. `play-services-auth` 22.x still removes the classes this path uses.
- **Priority:** low (build note only; sign-in works). Needs the owner for the Play-installed device test.

### ISSUE-011 — One Tap uses FedCM-unsupported status methods and draws an inline style under strict CSP
- **Found:** 2026-11-10 while finishing NetCage `/complete-project` run `2026-11-06-0101`; consumer package `capacitor-auth-manager` 3.2.0.
- **Where:** `src/providers/web/google-provider.ts:409-414` reads `isNotDisplayed()` and `getNotDisplayedReason()`; `getSkippedReason()` is read in the same callback. Google's [FedCM migration guide](https://developers.google.com/identity/gsi/web/guides/fedcm-migration) says to remove those calls because display moments no longer arrive and detailed skip reasons are unavailable. The guarded `catch` avoids a thrown error but leaves the automatic popup fallback dependent on callbacks FedCM may omit.
- **CSP symptom:** in a consumer with `style-src` restricted to self, hashes and `https://accounts.google.com/gsi/style`, Google's One Tap UI attempts an inline style that the policy refuses. The external stylesheet allowance does not authorize a style attribute. Reproduce by choosing One Tap on a strict-CSP web origin, opening DevTools and checking for a `style-src` refusal while the prompt starts. This is a consumer integration report; a successful credential return on that origin remains unverified.
- **Expected fix:** migrate the callback to FedCM-supported moments and make the `auto` fallback deterministic without a display-moment signal; test the browser-managed prompt under a strict CSP and document the narrow CSP requirement or a compliant button/popup path. Preserve the package's current popup flow as the workaround for a consumer that needs a usable sign-in control now. Do not relax a consumer's whole `style-src` to `unsafe-inline`.
- **Priority:** medium. Source task: NetCage run `2026-11-06-0101`, finding F9-3. Recheck against Google's [JavaScript API reference](https://developers.google.com/identity/gsi/web/reference/js-reference) when changing it.
