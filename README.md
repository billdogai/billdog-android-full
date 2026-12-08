<!--
  Published copy of native-sdks/android/distribution/full/README.md in the billdog monorepo.
  Edit it there; scripts/sync-distribution-readmes.sh pushes it here on every release.
-->
# BillDog Android SDK

![Maven Central](https://img.shields.io/maven-central/v/io.billdog/billdog-core?label=version)
![Platform](https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white)
![minSdk](https://img.shields.io/badge/minSdk-23-orange)
![Maven Central](https://img.shields.io/badge/Maven%20Central-io.billdog-blue?logo=apachemaven)
![License](https://img.shields.io/badge/license-MIT-green)
[![Docs](https://img.shields.io/badge/docs-billdog.io%2Fdocs%2Fandroid-black)](https://billdog.io/docs/android)

[**BillDog**](https://billdog.io) is an all-in-one **Monetization, Engagement, and Data** platform built for mobile applications. It combines **Paywalls & Billing**, **Product Analytics**, **In-App Messaging**, and **Surveys** into a single, modular package.

> The **full** BillDog SDK (compiled AAR artifacts, closed source) is published to **Maven Central** under the `io.billdog` group at version **`1.2.1-beta.1`** — no account or token required.
>
> Looking for the Eng edition? See **[billdog-android-eng](https://github.com/billdogai/billdog-android-eng)**.

---

## 🏗️ Architecture

BillDog uses a **highly modular architecture** — pull in only what you need to keep your app binary lean (e.g. `billdog-compose` for paywalls, or specific modules for surveys and analytics).

```text
billdog                  → Full-suite umbrella; bundles the core modules in one dependency
billdog-core             → Shared foundation, customer identity, and custom billing APIs
billdog-auth             → Native auth, hosted auth cards, and session management
billdog-paywall          → Google Play Billing: store products, purchases and restores
billdog-compose          → Jetpack Compose native paywall renderer
billdog-webview          → Fallback HTML/CSS paywall renderer
billdog-analytics        → Event tracking, autocapture, and user property updates
billdog-ab-test          → Experiment assignment and A/B testing
billdog-caching          → Offline caching of offerings and API responses
billdog-replay           → Screenshot-based session replay with privacy masking
billdog-survey           → Headless survey engine with branching logic
billdog-survey-compose   → Jetpack Compose survey UI
billdog-inappmessages    → Trigger-based in-app banners, dialogs, and modals
billdog-notifications    → Push notification manager & deep-link routing
billdog-virtual-currency → Server-synced wallet balances
billdog-bom              → Bill of Materials for version alignment
```

### Capability matrix

| Capability | `billdog` (Full) | `billdog-eng` |
| :--- | :---: | :---: |
| **Core** — configuration, identity, consent, custom billing | ✅ | ✅ |
| **Auth** — authentication, hosted auth cards, sessions, and token refresh | ✅ | ✅ |
| **Paywall** — Jetpack Compose native paywall rendering + billing | ✅ | ❌ |
| **Caching** — offline-first paywall/survey/asset cache | ✅ | ❌ |
| **WebView** — HTML/CSS paywall renderer fallback | ✅ | ❌ |
| **Survey** — in-app surveys with branching logic | ✅ | ✅ |
| **Analytics** — events, autocapture, super properties, user properties | ✅ | ✅ |
| **Session Replay** — screenshot-based replay with privacy masking | ✅ | ✅ |
| **A/B Test & Feature Flags** — experiments and flag resolution | ✅ | ✅ |
| **Notifications** — push tokens, consent, deep links | ✅ | ✅ |
| **In-App Messages** — trigger-based modals and banners | ✅ | ✅ |
| **Virtual Currency** — server-synced wallet balances | ✅ | ❌ |

---

## 🚀 Installation

### 1. Add the registry

The SDK is on **Maven Central** — no account, credentials, or token required. Just make sure `mavenCentral()` is in your `settings.gradle.kts` (it is by default in new Android Studio projects):

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
    }
}
```

### 2. Declare dependencies

```kotlin
dependencies {
    // Core + native Compose paywalls (pulls in billdog-core automatically)
    implementation("io.billdog:billdog-compose:1.2.1-beta.1")
    // Google Play Billing. billdog-compose does not include it: without this
    // line every purchase fails.
    implementation("io.billdog:billdog-paywall:1.2.1-beta.1")

    // Optional feature modules
    implementation("io.billdog:billdog-auth:1.2.1-beta.1")
    implementation("io.billdog:billdog-analytics:1.2.1-beta.1")
    implementation("io.billdog:billdog-replay:1.2.1-beta.1")
    implementation("io.billdog:billdog-survey-compose:1.2.1-beta.1")
    implementation("io.billdog:billdog-inappmessages:1.2.1-beta.1")
    implementation("io.billdog:billdog-notifications:1.2.1-beta.1")
    implementation("io.billdog:billdog-virtual-currency:1.2.1-beta.1")
}
```

### 3. (Optional) Use the BOM

Import the BOM to align all module versions and omit them on each dependency:

```kotlin
dependencies {
    implementation(platform("io.billdog:billdog-bom:1.2.1-beta.1"))
    implementation("io.billdog:billdog-compose")
    implementation("io.billdog:billdog-paywall")   // Google Play Billing
    implementation("io.billdog:billdog-analytics")
}
```

---

## ⚡ Quick start

Initialize once, in your `Application`, with your project's **public** key (`bd_public_test_…` or `bd_public_live_…`):

```kotlin
import android.app.Application
import io.billdog.analytics.BillDogAnalytics
import io.billdog.core.BillDog

class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        BillDog.configure(this, "YOUR_API_KEY")

        // use and initializeAutoTracking are both needed, or every event is dropped
        val analytics = BillDogAnalytics()
        BillDog.use(analytics)
        analytics.initializeAutoTracking(this)
    }
}
```

Name the class in `AndroidManifest.xml` (`<application android:name=".MyApp" …>`), or it never runs.

Then, anywhere in your app:

```kotlin
// Track a product / analytics event
BillDog.trackEvent("checkout_started", mapOf("plan" to "pro"))

lifecycleScope.launch {
    // After your own sign-in. Use an id like user_<uuid>, the same one on every device.
    BillDog.logIn("user_3f2b8c1e-5d47-4a90-9b6e-2c7f10a8d934")
        .onFailure { Log.w("BillDog", "Login failed", it) }   // retry before you sell anything

    // Check access
    val hasPremium = BillDog.getCustomerInfo().getOrNull()?.hasEntitlement("premium") == true
}

// Preload paywalls, by PLACEMENT name
BillDog.preloadPaywalls(listOf("onboarding", "settings_upsell"))
```

```kotlin
// When the user signs out. Also lock paid features in your own UI: offline, the
// SDK sends no update.
BillDog.logOut()
```

If your app must ask for consent first, call `BillDog.setConsentRequired(true)` before `configure`, then `BillDog.setConsentGiven(userAccepted)` with the user's own answer. With a `minSdk` below 26, that also needs [core library desugaring](https://developer.android.com/studio/write/java8-support#library-desugaring).

Before you sell, connect Google Play and attach your products to an entitlement ([Google Play setup](https://billdog.io/docs/play-store-setup)). Until then a customer can pay and get no access. Purchase and restore samples: [Android guide](https://billdog.io/docs/android).

Paywalls render through **`billdog-compose`** (the `PaywallScreen` composable / `presentPaywall(...)`) or the **`billdog-webview`** fallback renderer.

### SDK events

`BillDogEventBus.subscribe(eventType) { event -> }` delivers the SDK's own
events in-process (`BillDogEventBus.EventTypes`). `purchase_failed` carries
`error_code` (the wire code: `STORE_ERROR`, `NETWORK_ERROR`, `REAUTH_REQUIRED`,
…) next to `error`; a failed restore is `restore_failed` (`error_code`,
`message`; bus only, analytics does not record it); a checkout link that did
not end in a redeemed token is `web_checkout_failed` with a `reason`.

### Web checkout

`BillDog.purchaseViaWeb(activity, productId, appUserId)`, a paywall's web
checkout and a paywall's custom checkout follow Google Play's external purchase
rules. Google Play needs a billing program for every link-out, the US included,
so web checkout is unavailable until you enrol in Play Console and BillDog
support turns on external purchase compliance for your app. With it on, Play's
information dialog is shown first; declining it fails the call with
`ExternalPurchaseCancelledException` and the paywall reports a cancel. When web
checkout is unavailable, nothing is created and the call fails with
`ExternalPurchaseUnavailableException` (`reason`: `storefront_disabled`,
`program_unavailable`, `play_billing_unavailable`, …): hide your web checkout
button. The billing programs need Play Billing 8.2+; `billdog-paywall` brings
`com.android.billingclient:billing` 8.3.0.

```kotlin
// Default ExternalPurchasesMode.FOLLOW_DASHBOARD (your app's compliance setting)
BillDog.configure(
    this, "YOUR_API_KEY",
    config = BillDogConfig(apiKey = "YOUR_API_KEY", externalPurchases = ExternalPurchasesMode.OFF),
)
```

Full guide: [billdog.io/docs/web-checkout](https://billdog.io/docs/web-checkout#external-purchase-rules).

---

## ✅ Requirements

- **minSdk 23** (Android 6.0+): Google Play Billing needs it
- **JDK 17**, with `jvmTarget` 17 in your app module
- Jetpack Compose (for `billdog-compose` / `billdog-survey-compose`)

---

## 📦 Modules at a glance

| Artifact | Purpose |
|---|---|
| `billdog` | Full-suite umbrella |
| `billdog-core` | Identity + billing foundation |
| `billdog-auth` | Native authentication and session management |
| `billdog-paywall` | Google Play Billing |
| `billdog-compose` | Compose paywall renderer |
| `billdog-webview` | HTML/CSS paywall renderer |
| `billdog-analytics` | Events + user properties |
| `billdog-ab-test` | A/B testing |
| `billdog-caching` | Offline caching |
| `billdog-replay` | Session replay |
| `billdog-survey` / `billdog-survey-compose` | Surveys (engine + UI) |
| `billdog-inappmessages` | In-app messaging |
| `billdog-notifications` | Push notifications |
| `billdog-virtual-currency` | Virtual currency wallet |
| `billdog-bom` | Version alignment |

---

## 🔗 Eng edition

`io.billdog:billdog-eng` is on Maven Central too: see **[billdog-android-eng](https://github.com/billdogai/billdog-android-eng)**. Use it or the full `billdog` suite, never both.

---

## Documentation and resources

- [Android SDK guide](https://billdog.io/docs/android) — install, configure and ship the full SDK
- [Android Eng SDK guide](https://billdog.io/docs/android-eng) — analytics, flags, surveys and messaging without billing
- [Quickstart](https://billdog.io/docs/quickstart)
- [Google Play Console setup](https://billdog.io/docs/play-store-setup) — service account, RTDN, products
- [Paywall builder](https://billdog.io/docs/paywall-builder) — native paywalls without an app release
- [A/B experiments](https://billdog.io/docs/experiments)
- [Product analytics](https://billdog.io/docs/product-analytics)
- [Feature flags](https://billdog.io/docs/feature-flags)
- [Session replay](https://billdog.io/docs/session-replay)
- [Migrating from RevenueCat](https://billdog.io/vs/revenuecat)
- [Support](https://billdog.io/support) — questions, bugs and feature requests

## Other BillDog SDKs

| Platform | Package | Docs |
|---|---|---|
| iOS (Swift) | [billdog-ios-spm](https://github.com/billdogai/billdog-ios-spm) | [iOS guide](https://billdog.io/docs/ios) |
| Android (Kotlin) | [billdog-android-full](https://github.com/billdogai/billdog-android-full) · [billdog-android-eng](https://github.com/billdogai/billdog-android-eng) | [Android guide](https://billdog.io/docs/android) |
| React Native · Flutter · Web | npm · pub.dev | [React Native](https://billdog.io/docs/react-native) · [Flutter](https://billdog.io/docs/flutter) · [Web](https://billdog.io/docs/web) |
| Superwall bridge (iOS) | [billdog-ios-superwall](https://github.com/billdogai/billdog-ios-superwall) | [Superwall integration](https://billdog.io/docs/superwall-integration) |
| Server (Go, PHP, Node, Python…) | [billdogeng-go](https://github.com/billdogai/billdogeng-go) · [billdogeng-php](https://github.com/billdogai/billdogeng-php) | [Server SDKs](https://billdog.io/docs/server-sdk) |
| AI coding agents (MCP) | [billdog-mcp](https://github.com/billdogai/billdog-mcp) | [MCP server](https://billdog.io/docs/mcp-server) |

Not sure which one you need? See [choosing an SDK](https://billdog.io/docs/sdk-selection).

## 📄 License

MIT — see the published POM metadata. Artifacts are compiled AARs; **source is not distributed**.

<sub>© BillDog.io</sub>
