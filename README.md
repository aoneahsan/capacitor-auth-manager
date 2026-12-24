<div align="center">

<img src="https://capacitor-auth-manager-docs.aoneahsan.com/img/logo.svg" alt="Capacitor Auth Manager logo" width="120" />

<h1>capacitor-auth-manager</h1>

<p><strong>Firebase-agnostic Google sign-in for Capacitor and the web: one call, same result on every platform. Typed React, Vue and Angular adapters.</strong></p>

[![npm version](https://img.shields.io/npm/v/capacitor-auth-manager.svg)](https://www.npmjs.com/package/capacitor-auth-manager)
[![downloads](https://img.shields.io/npm/dm/capacitor-auth-manager.svg)](https://www.npmjs.com/package/capacitor-auth-manager)
[![license](https://img.shields.io/npm/l/capacitor-auth-manager.svg)](https://github.com/aoneahsan/capacitor-auth-manager/blob/main/LICENSE)
[![types](https://img.shields.io/npm/types/capacitor-auth-manager.svg)](https://www.npmjs.com/package/capacitor-auth-manager)
[![bundle size](https://img.shields.io/bundlephobia/minzip/capacitor-auth-manager.svg)](https://bundlephobia.com/package/capacitor-auth-manager)
[![node](https://img.shields.io/node/v/capacitor-auth-manager.svg)](https://nodejs.org)

[Docs](https://capacitor-auth-manager-docs.aoneahsan.com) · [npm](https://www.npmjs.com/package/capacitor-auth-manager) · [GitHub](https://github.com/aoneahsan/capacitor-auth-manager) · [Changelog](https://github.com/aoneahsan/capacitor-auth-manager/blob/main/CHANGELOG.md) · [AI Guide](https://github.com/aoneahsan/capacitor-auth-manager/blob/main/AI-INTEGRATION-GUIDE.md) · [Support](https://github.com/aoneahsan/capacitor-auth-manager/issues)

</div>

<a id="available-on"></a>
## 📦 Available on&nbsp;[#](#available-on)

| Where | Link |
|---|---|
| npm | [`capacitor-auth-manager`](https://www.npmjs.com/package/capacitor-auth-manager) |
| Docs | [capacitor-auth-manager-docs.aoneahsan.com](https://capacitor-auth-manager-docs.aoneahsan.com) |
| Everything | [All apps](https://capacitor-auth-manager-docs.aoneahsan.com/apps) |

> [!IMPORTANT]
> - **Google is the only enabled provider in `4.x`.** The other fourteen are present in the source but
>   un-registered — calling one throws `AuthErrorCode.PROVIDER_NOT_ENABLED`. They are re-enabled one at a
>   time, each verified on a device first.
> - **`@capacitor/core` is a required peer** as of `3.0.0` — the native bridge imports Capacitor core
>   even for a web-only build. Bare Node ESM and server-side imports work since `3.0.0`.

Capacitor Auth Manager gives a Capacitor app one Google sign-in call that behaves the same on web, iOS and
Android, and hands back a Google ID token or web popup access token to use as you like. It pulls in no `firebase` dependency, so it fits
apps built on Firebase Auth and apps built on their own backend equally well. Typed React, Vue and Angular
adapters ship with it, so the sign-in button is a few lines in whichever framework you already use.

| | |
|---|---|
| **Version** | `4.0.1` |
| **License** | MIT |
| **Node** | `>=24.0.0` |
| **Platforms** | Web · iOS · Android |
| **Install size** | See the npm tarball and bundle-size badge for current measurements |
| **Types** | Bundled `.d.ts` (ESM + CJS) |
| **Status** | Google enabled; verify OAuth setup and runtime sign-in in your app |

<a id="table-of-contents"></a>
## 🧭 Table of Contents&nbsp;[#](#table-of-contents)

- [📦 Available on](#available-on)
- [💡 Why capacitor-auth-manager](#why-capacitor-auth-manager)
- [✨ Features](#features)
- [📱 Platform Support](#platform-support)
- [📋 Requirements](#requirements)
- [📦 Installation](#installation)
- [🚀 Quick Start](#quick-start)
- [🛠️ Usage](#usage)
- [⚙️ Configuration](#configuration)
- [🔧 API Reference](#api-reference)
- [🧩 Types](#types)
- [💻 Command Line](#command-line)
- [🎛️ Advanced Features](#advanced-features)
- [🚑 Recovery & Troubleshooting](#recovery-troubleshooting)
- [🚧 Limitations](#limitations)
- [❓ FAQ](#faq)
- [📚 Documentation](#documentation)
- [🔄 Changelog](#changelog)
- [🗺️ Roadmap](#roadmap)
- [🤝 Contributing](#contributing)
- [💬 Support](#support)
- [📄 License](#license)
- [👤 Author](#author)
- [🔗 Links](#links)
- [🏷️ Keywords](#keywords)

<a id="why-capacitor-auth-manager"></a>
## 💡 Why capacitor-auth-manager&nbsp;[#](#why-capacitor-auth-manager)

Google sign-in in a Capacitor app is normally two implementations wearing one button. On the web you open a
Firebase popup; inside the native webview that popup is unreliable, so you add a native plugin and a second
code path with a different result shape. The branch then leaks into your UI, your tests and your error
handling.

This package collapses that into `auth.signIn(AuthProvider.GOOGLE)`. It routes to Google Identity Services on
the web, the GoogleSignIn SDK on iOS and GoogleSignIn with a Credential Manager fallback on Android, and returns the same
`{ user, credential }` shape from all three. What you do with the returned credential afterwards — hand it to Firebase,
or verify it on your own server — stays your decision.

| | `capacitor-auth-manager` | Firebase popup + a separate native plugin |
|---|---|---|
| Call sites for one button | one | two, behind a platform branch |
| Result shape | identical on all three platforms | differs per path |
| `firebase` dependency | none | required on web |
| Framework adapters | React, Vue, Angular included | write your own |
| Providers available today | Google | whatever each piece supports |

**Not the right tool when** — you need a provider other than Google today; you need a Google **refresh
token** in the browser (neither web flow issues one — use a backend exchange); or you already have a
Firebase-popup web flow that works and no native build to support.

<a id="features"></a>
## ✨ Features&nbsp;[#](#features)

- **One call per platform** — the same `signIn` on web, iOS and Android, returning the same shape.
- **Firebase-agnostic** — returns Google credentials, and pulls no `firebase` package into your tree.
- **Proven native SDKs** — GoogleSignIn on iOS and Android (the same Android path `@codetrix-studio/capacitor-google-auth` used), with Android Credential Manager as the automatic fallback.
- **Typed framework adapters** — a `useAuth` hook for React, composables for Vue, an injectable
  `AuthService` and route guards for Angular.
- **Observable auth state** — subscribe once with `onAuthStateChange` and let the UI follow.
- **Pluggable storage** — web and Capacitor Preferences backends ship with it, and it accepts your own
  `StorageInterface` when you need Keychain or Keystore.
- **No token strings in default JS storage** — cached profile metadata can restore locally; Android credentials stay in memory and iOS uses the Google SDK Keychain. Firebase owns the app session.

<a id="platform-support"></a>
## 📱 Platform Support&nbsp;[#](#platform-support)

| Platform | Supported | Notes |
|---|---|---|
| Web | ✅ | Google Identity Services. One-Tap / FedCM and Google's rendered button return an `idToken`; the OAuth2 popup fallback returns an `accessToken` (`webFlow`). |
| Android | ✅ | GoogleSignIn account chooser, falling back to Credential Manager (bottom sheet, then the Sign in with Google button) — `androidFlow`. `serverClientId` is required to receive an `idToken`. |
| iOS | ✅ | GoogleSignIn 10.x; iOS 16+. Returns `idToken`, `accessToken`, and `serverAuthCode` when configured. |
| Node / SSR | ✅ import | Importing is side-effect free since `3.0.0`; sign-in itself still needs a browser or a device. |

Local release checks compile a clean Capacitor 9 consumer for Android debug and minified release builds. On macOS, run the iOS simulator compile check. Test sign-in with your app's OAuth clients on deployed devices before rollout.

<a id="requirements"></a>
## 📋 Requirements&nbsp;[#](#requirements)

| Requirement | Version | Why |
|---|---|---|
| Node | `>=24.0.0` | build and install only; the package itself runs in a browser or a webview. Current + latest Node only — no legacy targets |
| `@capacitor/core` | `^9.0.0` | **required** peer — the native bridge imports it, including in web-only builds |
| `@capacitor/preferences` | `^9.0.0` | optional peer — only for `CapacitorPreferencesStorage` |
| `react` | `^16.8 \|\| ^17 \|\| ^18 \|\| ^19` | optional peer — only for `capacitor-auth-manager/react` |
| `vue` | `^3.0.0` | optional peer — only for `capacitor-auth-manager/vue` |
| `@angular/core`, `@angular/common`, `@angular/router` | `^22` | optional peers — Angular adapter |
| `rxjs` | `^7` | optional peer — Angular observables |
| Native build tools | JDK 21; Android API 26+; iOS 16+ with CocoaPods | Android and iOS consumers |

You also need Google OAuth client IDs: a **Web** client for every platform, plus an **Android** client
registered with your signing fingerprints and an **iOS** client if you ship those platforms.

<a id="installation"></a>
## 📦 Installation&nbsp;[#](#installation)

```bash
yarn add capacitor-auth-manager @capacitor/core
```

For the native plugin, sync it into the platform projects. Without this step iOS and Android never load it:

```bash
yarn cap sync
```

Then finish the per-platform OAuth setup, which cannot be done from JavaScript:

- **Android** — register the app's SHA-1 and SHA-256 fingerprints against an
  Android OAuth client, and pass your **Web** client ID as `serverClientId`; Google returns no `idToken`
  without it. Register **every** signing key: the debug key, the upload key (locally signed APKs) and the
  **Play App Signing** key (every Play-installed copy is re-signed with it). The plugin declares only `INTERNET`, without SMS or biometric permissions. It does not require a Firebase native SDK or `google-services.json` of its own.
- **iOS** — add `GIDClientID` to `Info.plist` (or pass `iosClientId`), and add the reversed client ID as a URL
  scheme under `CFBundleURLTypes`.

The [AI integration guide](https://github.com/aoneahsan/capacitor-auth-manager/blob/main/AI-INTEGRATION-GUIDE.md) covers the full React/Firebase setup. The bundled [command-line helper](#command-line) creates new JavaScript configuration files and prints native setup instructions.

<a id="quick-start"></a>
## 🚀 Quick Start&nbsp;[#](#quick-start)

Configure once at startup, then sign in from anywhere.

```ts
import { auth, AuthProvider } from 'capacitor-auth-manager';

auth.configure({
  providers: {
    [AuthProvider.GOOGLE]: {
      clientId: 'YOUR_WEB_OAUTH_CLIENT_ID',
      serverClientId: 'YOUR_WEB_OAUTH_CLIENT_ID', // required on Android for an idToken
      iosClientId: 'YOUR_IOS_OAUTH_CLIENT_ID',
    },
  },
  persistence: 'local',
});

const result = await auth.signIn(AuthProvider.GOOGLE);
// Hand credential.idToken OR credential.accessToken to Firebase; see Usage.
// Never log credential tokens.
```

`AuthProvider.GOOGLE` is the typo-safe form of the string `'google'`; either works.

<a id="usage"></a>
## 🛠️ Usage&nbsp;[#](#usage)

### Hand the credential to Firebase

Firebase accepts the One-Tap/native ID token or the web popup access token. Initialize Firebase in your app first.

```ts
import { getAuth, GoogleAuthProvider, signInWithCredential } from 'firebase/auth';

const result = await auth.signIn(AuthProvider.GOOGLE);
await signInWithCredential(getAuth(), GoogleAuthProvider.credential(result.credential.idToken ?? null, result.credential.accessToken ?? null));
```

### Verify on your own backend instead

```ts
const { credential } = await auth.signIn(AuthProvider.GOOGLE);
if (!credential.idToken) throw new Error('This backend requires an ID token; use webFlow one-tap or button');
await fetch('/api/session', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ idToken: credential.idToken }),
});
```

Always verify the token's signature server-side. This package does not verify it in the browser.
Use Firebase state for app sessions and protected routes; the package's state describes only the local Google flow.
Call `await auth.prepare(AuthProvider.GOOGLE)` during browser startup before enabling a sign-in button.
Call `auth.signOut()` and Firebase `signOut()` when signing out of the app.

### React

These hooks reflect the local Google session. For Firebase login and protected routes, use the [AI integration guide](https://github.com/aoneahsan/capacitor-auth-manager/blob/main/AI-INTEGRATION-GUIDE.md). Catch event-handler rejections and translate displayed messages through your app’s i18n.

```tsx
import { useAuth, AuthProvider } from 'capacitor-auth-manager/react';

function LoginButton() {
  const { user, signIn, signOut, isLoading, error } = useAuth();
  if (isLoading) return <span>Checking…</span>;
  if (user) return <button onClick={() => { void signOut().catch(() => undefined); }}>Sign out {user.email}</button>;
  return <>
    <button onClick={() => { void signIn(AuthProvider.GOOGLE).catch(() => undefined); }}>Sign in with Google</button>
    {error && <p role="alert">{error.message}</p>}
  </>;
}
```

Vue exposes the same surface as composables from `capacitor-auth-manager/vue`, and Angular as an injectable
`AuthService` plus `AuthGuard` from `capacitor-auth-manager/angular`.

### React to auth state anywhere

```ts
const unsubscribe = auth.onAuthStateChange((state) => {
  console.log(state.user ? `signed in as ${state.user.email}` : 'signed out');
});
```

### Migrating from `@codetrix-studio/capacitor-google-auth`

The token moves from `result.authentication.idToken` to `result.credential.idToken`; the native account
chooser and the Firebase handoff behave as before.

```ts
// before
await GoogleAuth.initialize({ clientId });
const u = await GoogleAuth.signIn();
const token = u.authentication.idToken;

// after
auth.configure({ providers: { [AuthProvider.GOOGLE]: { clientId, serverClientId, iosClientId } } });
const res = await auth.signIn(AuthProvider.GOOGLE);
const token = res.credential.idToken;
```

<a id="configuration"></a>
## ⚙️ Configuration&nbsp;[#](#configuration)

`auth.configure()` takes the manager options; each provider takes its own block.

| Option | Type | Default | What it does |
|---|---|---|---|
| `providers` | `Record<AuthProvider, ProviderOptions>` | `{}` | Per-provider configuration. |
| `persistence` | `'local' \| 'session' \| 'memory'` | `'local'` | Where auth state is kept between loads; `memory` clears on restart. |
| `storage` | `StorageInterface` | web storage | Custom backend — pass `CapacitorPreferencesStorage` or your own. |

Google provider options:

| Option | Platform | What it does |
|---|---|---|
| `clientId` | web (required), Android fallback | Web OAuth client ID; becomes the id token's `aud`. |
| `serverClientId` | Android (required), iOS | Web OAuth client ID. Google needs it to return an `idToken`. |
| `iosClientId` | iOS | iOS OAuth client ID, if not set as `GIDClientID` in `Info.plist`. |
| `scopes` | all | Extra OAuth scopes. Defaults to `openid email profile`. |
| `hostedDomain` | all | Restrict sign-in to one Google Workspace domain. |
| `loginHint` | all | Pre-fill an account. |
| `filterByAuthorizedAccounts` | Android | Show only previously authorised accounts. |
| `autoSelectEnabled` | Android | Allow one-tap auto-select for returning users. |
| `nonce` | web | Bind the request to an id-token `nonce` claim, which the package validates. |
| `webFlow` | web | `'auto'` (default: One-Tap, then the OAuth2 popup if One-Tap is not shown) · `'one-tap'` · `'button'` (wait for the rendered Google button's ID token) · `'popup'`. Also accepted per call in `signIn({ options })`. |
| `androidFlow` | Android | `'auto'` (default: GoogleSignIn, then Credential Manager if it fails for any reason other than a cancel) · `'legacy'` · `'credential-manager'` · `'bottom-sheet'` · `'button'`. Also accepted per call. |

The same Google options can live in `capacitor.config` under the plugin block instead of in application code.
Full reference: [Configuration](https://capacitor-auth-manager-docs.aoneahsan.com/getting-started/configuration).

<a id="api-reference"></a>
## 🔧 API Reference&nbsp;[#](#api-reference)

A signature index. Full documentation is on the
[docs site](https://capacitor-auth-manager-docs.aoneahsan.com/api/auth-singleton).

| Export | Signature | Docs |
|---|---|---|
| `auth.configure` | `(config: AuthManagerConfig) => void` | [→](https://capacitor-auth-manager-docs.aoneahsan.com/api/auth-singleton) |
| `auth.signIn` | `(provider: AuthProvider, options?: SignInOptions) => Promise<AuthResult>` | [→](https://capacitor-auth-manager-docs.aoneahsan.com/api/auth-singleton) |
| `auth.signOut` | `(options?: SignOutOptions) => Promise<void>` | [→](https://capacitor-auth-manager-docs.aoneahsan.com/api/auth-singleton) |
| `auth.getCurrentUser` | `() => AuthUser \| null` | [→](https://capacitor-auth-manager-docs.aoneahsan.com/api/auth-singleton) |
| `auth.isAuthenticated` | `() => boolean` | [→](https://capacitor-auth-manager-docs.aoneahsan.com/api/auth-singleton) |
| `auth.onAuthStateChange` | `(cb: AuthStateChangeCallback) => () => void` | [→](https://capacitor-auth-manager-docs.aoneahsan.com/api/auth-singleton) |
| `auth.getIdToken` | `(options?: GetIdTokenOptions) => Promise<string>` | [→](https://capacitor-auth-manager-docs.aoneahsan.com/api/auth-singleton) |
| `auth.refreshToken` | `(options?: RefreshTokenOptions) => Promise<AuthResult>` | [→](https://capacitor-auth-manager-docs.aoneahsan.com/api/auth-singleton) |
| `auth.revokeAccess` | `() => Promise<void>` | [→](https://capacitor-auth-manager-docs.aoneahsan.com/api/auth-singleton) |
| `auth.deleteAccount` | `() => Promise<void>` | [→](https://capacitor-auth-manager-docs.aoneahsan.com/api/auth-singleton) |
| `AuthError` · `isAuthError` | error class and type guard | [→](https://capacitor-auth-manager-docs.aoneahsan.com/api/errors) |
| `WebStorage` · `CapacitorPreferencesStorage` | `StorageInterface` implementations | [→](https://capacitor-auth-manager-docs.aoneahsan.com/api/storage) |

Subpath exports: `capacitor-auth-manager`, `/react`, `/vue`, `/angular`, `/core`, `/providers/web`.

<a id="types"></a>
## 🧩 Types&nbsp;[#](#types)

The shapes you actually touch. Every export is typed; see
[Types](https://capacitor-auth-manager-docs.aoneahsan.com/api/types) for the full set.

```ts
interface AuthResult {
  user: AuthUser;
  credential: AuthCredential;
}

interface AuthCredential {
  providerId: string;        // 'google.com'
  signInMethod: string;
  idToken?: string;          // web One-Tap, iOS, Android
  accessToken?: string;      // web popup flow, iOS
  serverAuthCode?: string;   // iOS, when serverClientId is set — exchange it on your server
}

interface AuthUser {
  uid: string;
  email: string | null;
  emailVerified: boolean;
  displayName: string | null;
  photoURL: string | null;
}

interface StorageInterface {
  get<T>(key: string): Promise<T | null>;
  set<T>(key: string, value: T): Promise<void>;
  remove(key: string): Promise<void>;
  clear(): Promise<void>;
}
```

<a id="command-line"></a>
## 💻 Command Line&nbsp;[#](#command-line)

An interactive Google-only helper for new configuration files; native OAuth wiring remains an app setup step.

```bash
yarn exec capacitor-auth-configure --help
yarn exec capacitor-auth-configure --dry-run
yarn exec capacitor-auth-configure
```

It asks for Web/iOS OAuth client IDs and creates `capacitor-auth.config.json` plus `src/auth-init.ts` only when neither exists. It prints native setup instructions and never rewrites native projects. `--dry-run` prints configuration without writing; `--help` is non-interactive. Run configuration in a real terminal; AI agents should follow the packaged integration guide.

<a id="advanced-features"></a>
## 🎛️ Advanced Features&nbsp;[#](#advanced-features)

- **Custom secure storage** — implement `StorageInterface` over Keychain or Keystore and pass it as
  `storage` instead of the default web storage.
- **Nonce validation** — supply `nonce` on web and the package checks the returned id token's claim against it.
- **Google's own button** — when One-Tap is in its cooldown window, render Google's official button
  yourself. `renderButton` lives on the web provider class, not on the `auth` singleton, so construct it
  directly:

  ```ts
  import { GoogleAuthProviderWeb } from 'capacitor-auth-manager/providers/web';

  const google = new GoogleAuthProviderWeb({ clientId: import.meta.env.VITE_GOOGLE_WEB_CLIENT_ID });
  // renderButton initializes the provider on demand; options default to { theme: 'outline', size: 'large' }
  await google.renderButton(document.getElementById('google-btn')!);
  // Start waiting before the user selects Google's button:
  const credentialPromise = google.signIn({ options: { webFlow: 'button' } });
  // After the user selects it:
  const result = await credentialPromise;
  ```

  The button returns an `idToken`. A `button` sign-in doesn't open One-Tap or the OAuth2 popup, and a
  One-Tap result that arrives late can't complete it. The wait lasts up to two minutes; `signOut()` or
  `dispose()` cancels it. If it ends before the user selects the button, start another `button` sign-in.
- **Log level control** — `defaultLogger.setLevel('debug')`, or the `VITE_LOG_LEVEL` / `LOG_LEVEL` build
  variables, without touching `console` directly.
- **Config in `capacitor.config`** — keep the Google block in native config instead of application code.

<a id="recovery-troubleshooting"></a>
## 🚑 Recovery & Troubleshooting&nbsp;[#](#recovery-troubleshooting)

| Symptom | Cause | Fix |
|---|---|---|
| `idToken` is `null` on Android | `serverClientId` missing, or the SHA fingerprint is not registered | Pass your **Web** client ID as `serverClientId` and register the app's SHA-1/SHA-256 on the Android OAuth client |
| `PROVIDER_NOT_ENABLED` | that provider is not enabled yet in `4.x` | Only Google is available today — see [Roadmap](#roadmap) |
| `window is not defined` on the server | you are on `< 3.0.0` | Upgrade — the singleton is lazy and storage is guarded since `3.0.0` |
| `Cannot find module '…/core/auth-manager'` under Node | you are on `< 3.0.0` | Upgrade — every relative specifier carries its `.js` extension since `3.0.0` |
| `POPUP_BLOCKED` on web with `webFlow: 'one-tap'` | One-Tap is suppressed (cooldown, FedCM opt-out, third-party cookies) | Use the default `webFlow: 'auto'` (falls back to the popup) or `'popup'`, or draw Google's button and use `webFlow: 'button'` — see [Advanced Features](#advanced-features) |
| `USER_CANCELLED` / `POPUP_CLOSED_BY_USER` | the user closed One-Tap or the popup | Expected — show your own "try again" |
| Android error names `signing SHA-1=…` | Google has no Android OAuth client for that package + certificate | Register that exact SHA-1 for the app (a Play-installed build reports the Play App Signing key). No new build is needed |
| Play builds fail with no account picker on `3.0.0` | Credential Manager refused the request (on Android 14+ it depends on the device's credential-provider settings) | Upgrade to `3.1.0`: the default flow uses GoogleSignIn first |
| `Cannot find module '@capacitor/core'` | the peer is not installed | `yarn add @capacitor/core` — it is a required peer |
| Native plugin never runs | `yarn cap sync` was not run after install | Run it, then rebuild the native project |

<a id="limitations"></a>
## 🚧 Limitations&nbsp;[#](#limitations)

Stated as plainly as the features, because each one otherwise costs an afternoon.

- **Google is the only working provider.** Fourteen others exist in the source and throw
  `PROVIDER_NOT_ENABLED` when called.
- **`@capacitor/core` is a required peer.** The native bridge imports it even in a web-only build.
- **Web returns one token per flow.** One-Tap and the rendered Google button yield an `idToken` and no `accessToken`; the OAuth2 popup
  yields an `accessToken` and no `idToken`. Firebase accepts either
  (`GoogleAuthProvider.credential(idToken ?? null, accessToken)`); an ID-token-only backend must explicitly select One-Tap or the rendered button and reject a missing ID token.
- **Android returns an `idToken` only.** Access tokens come from the separate Google Authorization API.
  Only iOS returns everything.
- **Android GoogleSignIn is deprecated by Google** and was removed in `play-services-auth` 22, so the
  package pins 21.x. Do not force `play-services-auth` 22 in your app, or `'auto'` falls through to Credential Manager.
- **No id-token verification in the browser.** Signature and claim checks belong to your server, or Firebase.
- **Consumer builds check compilation.** Test sign-in on a device before rolling out a new version.
- **`serverAuthCode` must never be exchanged client-side.** It is returned on iOS for your backend to use.

<a id="faq"></a>
## ❓ FAQ&nbsp;[#](#faq)

**Do I need Firebase to use this?**
No. It returns Google ID or access tokens and never imports `firebase`. Handing that token to Firebase is one supported
option among several.

**Can I use it on the web only, without a native build?**
Yes — skip `yarn cap sync`. You still need `@capacitor/core` installed, because the published bundle imports it.

**Which token does web return?**
One-Tap and Google's rendered button return `idToken`; popup returns `accessToken`. The default auto flow can return either. Firebase accepts both fields through `GoogleAuthProvider.credential(idToken ?? null, accessToken ?? null)`.

**Which client ID goes where?**
The **Web** client ID is used as `clientId` on web and as `serverClientId` on Android. The iOS client ID is
separate. This catches nearly everyone once.

**When will the other providers land?**
One at a time, each verified on a device first. See [Roadmap](#roadmap).

**Is it safe to use in a Next.js or Nuxt app?**
Server imports are safe. Configure/prepare/sign in in browser code or client components; a server import does not make interactive Google sign-in available on the server.

<a id="documentation"></a>
## 📚 Documentation&nbsp;[#](#documentation)

| Document | Read it when |
|---|---|
| [Introduction](https://capacitor-auth-manager-docs.aoneahsan.com/intro) | deciding whether this fits your app |
| [Installation](https://capacitor-auth-manager-docs.aoneahsan.com/getting-started/installation) | setting it up the first time |
| [Quick start](https://capacitor-auth-manager-docs.aoneahsan.com/getting-started/quick-start) | you want a working button in five minutes |
| [Configuration](https://capacitor-auth-manager-docs.aoneahsan.com/getting-started/configuration) | tuning manager or provider options |
| [Google provider](https://capacitor-auth-manager-docs.aoneahsan.com/providers/google) | wiring client IDs and scopes correctly |
| [Android](https://capacitor-auth-manager-docs.aoneahsan.com/platforms/android) · [iOS](https://capacitor-auth-manager-docs.aoneahsan.com/platforms/ios) · [Web](https://capacitor-auth-manager-docs.aoneahsan.com/platforms/web) | one platform behaves differently from the others |
| [React](https://capacitor-auth-manager-docs.aoneahsan.com/frameworks/react) · [Vue](https://capacitor-auth-manager-docs.aoneahsan.com/frameworks/vue) · [Angular](https://capacitor-auth-manager-docs.aoneahsan.com/frameworks/angular) · [Vanilla JS](https://capacitor-auth-manager-docs.aoneahsan.com/frameworks/vanilla-js) | integrating with your framework |
| [API reference](https://capacitor-auth-manager-docs.aoneahsan.com/api/auth-singleton) | you need an exact signature |
| [FAQ](https://capacitor-auth-manager-docs.aoneahsan.com/faq) | something surprised you |

<a id="changelog"></a>
## 🔄 Changelog&nbsp;[#](#changelog)

Latest release: **`4.0.1`** — a clearer npm description and search keywords, no code change. `4.0` added Capacitor 9 support with Android's current build toolchain and an iOS 16 deployment floor. Existing Capacitor 7/8 apps should stay on 3.x until they migrate. See the changelog for the full history.

Full history: [CHANGELOG.md](https://github.com/aoneahsan/capacitor-auth-manager/blob/main/CHANGELOG.md).

<a id="roadmap"></a>
## 🗺️ Roadmap&nbsp;[#](#roadmap)

- Re-enable the remaining providers one at a time, each hardened and then verified on a device.
- Android access-token and `serverAuthCode` support through the Google Authorization API.
- Additional providers only after their own native and web verification.

Dates are deliberately absent; each item ships when it is verified rather than when it is scheduled.

<a id="contributing"></a>
## 🤝 Contributing&nbsp;[#](#contributing)

Start with an issue describing the change. The
[contribution guide](https://github.com/aoneahsan/capacitor-auth-manager/blob/main/.github/CONTRIBUTING.md)
covers setup and local checks. Report security issues through
[SECURITY.md](https://github.com/aoneahsan/capacitor-auth-manager/blob/main/.github/SECURITY.md).

<a id="support"></a>
## 💬 Support&nbsp;[#](#support)

Questions and bugs: [open an issue](https://github.com/aoneahsan/capacitor-auth-manager/issues).

If this package saves you time, you can support its maintenance at
[aoneahsan.com/payment](https://aoneahsan.com/payment?project-id=capacitor-auth-manager&project-identifier=capacitor-auth-manager).

<a id="license"></a>
## 📄 License&nbsp;[#](#license)

MIT © Ahsan Mahmood — see
[LICENSE](https://github.com/aoneahsan/capacitor-auth-manager/blob/main/LICENSE).

<a id="author"></a>
## 👤 Author&nbsp;[#](#author)

**Ahsan Mahmood** — [aoneahsan.com](https://aoneahsan.com) · [GitHub](https://github.com/aoneahsan) ·
[LinkedIn](https://linkedin.com/in/aoneahsan) · [aoneahsan@gmail.com](mailto:aoneahsan@gmail.com)

<a id="links"></a>
## 🔗 Links&nbsp;[#](#links)

| | |
|---|---|
| Documentation | https://capacitor-auth-manager-docs.aoneahsan.com |
| npm | https://www.npmjs.com/package/capacitor-auth-manager |
| Repository | https://github.com/aoneahsan/capacitor-auth-manager |
| Issues | https://github.com/aoneahsan/capacitor-auth-manager/issues |
| Changelog | https://github.com/aoneahsan/capacitor-auth-manager/blob/main/CHANGELOG.md |
| Support the project | https://aoneahsan.com/payment |

<a id="keywords"></a>
## 🏷️ Keywords&nbsp;[#](#keywords)

*capacitor · authentication · google-sign-in · google-login · capacitor-google-auth · social-login · oauth · id-token · capacitor-plugin · react · vue · angular*
