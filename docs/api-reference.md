# API reference

[Documentation home](../README.md) · [Getting started](getting-started.md) · [eSIM](esim.md) · [Flights](flights.md) · [Hotels](hotels.md) · [Showcase](showcase.md) · [Troubleshooting](troubleshooting.md)

Every public symbol a host app uses, by package. The Maven group is `travel.gate2`; the Kotlin
packages are `com.gate2.sdk.*`. That is expected.

| Symbol | Package | Guide |
|:--|:--|:--|
| `Gate2TravelSdk.initialize` / `.isInitialized` / `.updateTheme` / `.setThemeMode` / `.getThemeMode` / `.showFaq` / `.getInstance().getVersion()` | `com.gate2.sdk.core` | [Getting started](getting-started.md#initialize-the-sdk), [Light and dark mode](theming.md#light-and-dark-mode), [FAQ](getting-started.md#faq) |
| `Gate2SdkConfig`, `Gate2ThemeMode`, `SdkLogLevel`, `SdkLogEntry` | `com.gate2.sdk.core.config` | [Getting started](getting-started.md#gate2sdkconfigbuilder), [Logging](logging-and-security.md#logging) |
| `Gate2Theme` and its colour / shape / spacing / typography / component configs | `com.gate2.sdk.core.config` | [Theming](theming.md) |
| `Gate2DeepLink`, `Gate2DeepLinkProduct`, `Gate2DeepLinkPage` | `com.gate2.sdk.core.deeplink` | [Deep links](getting-started.md#deep-links) |
| `Gate2FaqProduct` | `com.gate2.sdk.core.faq` | [FAQ](getting-started.md#faq) |
| `Gate2Esim.start` / `.resumeAfterPayment` / `.showMyEsims` / `.showOrder` / `.showFaq` / `.handleDeepLink` / `.isAvailable` / `.isDeviceEsimCapable`, `EsimCallbacks` | `com.gate2.sdk.esim` | [eSIM](esim.md), [Callbacks and events](callbacks.md) |
| `EsimPaymentRequest`, `EsimError`, `EsimErrorCode`, `EsimException` | `com.gate2.sdk.esim.api` | [eSIM](esim.md#errors) |
| `Gate2Flight.start` / `.resumeAfterPayment` / `.showMyFlights` / `.showOrder` / `.showTravelers` / `.showFaq` / `.handleDeepLink`, `FlightCallbacks` | `com.gate2.sdk.flights` | [Flights](flights.md) |
| `FlightPaymentRequest` | `com.gate2.sdk.flights.api` | [Flights](flights.md#payment) |
| `Gate2Hotel.start` / `.resumeAfterPayment` / `.showMyHotels` / `.showOrder` / `.showFaq` / `.handleDeepLink`, `HotelCallbacks` | `com.gate2.sdk.hotels` | [Hotels](hotels.md) |
| `HotelPaymentRequest` | `com.gate2.sdk.hotels.api` | [Hotels](hotels.md#payment) |
| `Gate2TravelShowcase`, `Gate2ShowcaseConfig`, `Gate2ShowcaseProduct`, `Gate2CabinetConfig`, `Gate2Product`, `Gate2Travel.handleDeepLink` | `com.gate2.sdk.travel` (travel-all only) | [Showcase](showcase.md), [Deep links](getting-started.md#deep-links) |

Deprecated: `Gate2TravelSdk.notifyPaymentResult()` (use `resumeAfterPayment()`),
`Gate2SdkConfig.Builder.clientCertificate(...)` (mTLS is embedded) and, since 1.2.6,
`Gate2Flight.startMyFlights` / `.startTravelers` / `.startFaq` (use `showMyFlights` / `showTravelers` / `showFaq`).
