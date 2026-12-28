# Showcase screen (travel-all)

[Documentation home](../README.md) · [Getting started](getting-started.md) · [eSIM](esim.md) · [Flights](flights.md) · [Hotels](hotels.md) · **Showcase** · [Troubleshooting](troubleshooting.md)

`travel-all-<company>` bundles eSIM, Flights and Hotels and adds `Gate2TravelShowcase`, a Compose
screen that presents the products and lets the host launch each one with its own callbacks. It
wraps itself in the SDK theme; your app only needs Compose to place it.

> **Artifact:** `travel.gate2:travel-all-<company>:1.3.0`, if your agreement covers all three
> products. Install and initialize the SDK first: [Getting started](getting-started.md).

---

## Usage

```kotlin
import com.gate2.sdk.travel.Gate2TravelShowcase
import com.gate2.sdk.travel.Gate2ShowcaseConfig
import com.gate2.sdk.travel.Gate2CabinetConfig
import com.gate2.sdk.travel.Gate2Product

setContent {
    Gate2TravelShowcase(
        onProductSelected = { product ->
            when (product) {
                Gate2Product.ESIM    -> launchEsim()
                Gate2Product.FLIGHTS -> launchFlights()
                Gate2Product.HOTELS  -> launchHotels()
            }
        },
        onBack = { finish() },   // null = embeddable (no back arrow, no back interception)
        config = Gate2ShowcaseConfig(
            headerTitle    = "Travel with us",
            headerSubtitle = "Everything for your trip, in one place",
            promoImageUrl  = null,                           // used only when Gate2 has no top images for you
            language       = "en",                           // "en", "az" or "ru": language of the top images
            products       = Gate2ShowcaseConfig.defaultProducts(),
            cabinet        = Gate2CabinetConfig(
                onOpenOrders = { product ->
                    when (product) {
                        Gate2Product.FLIGHTS -> Gate2Flight.showMyFlights(this, sessionId, flightCallbacks, userId)
                        Gate2Product.ESIM    -> Gate2Esim.showMyEsims(this, sessionId, esimCallbacks, userId)
                        Gate2Product.HOTELS  -> Gate2Hotel.showMyHotels(this, sessionId, hotelCallbacks, userId)
                    }
                },
                onOpenTravelers = { Gate2Flight.showTravelers(this, sessionId, flightCallbacks, userId) },
                onOpenFaq       = { Gate2TravelSdk.showFaq(this) },   // the FAQ of every product
                supportWhatsApp = "+12025550123",
                supportEmail    = "support@gate2.travel",
            ),
        ),
    )
}
```

## Configuration

| Type | Fields |
|:--|:--|
| `Gate2ShowcaseConfig` | `headerTitle`, `headerSubtitle`, `promoImageUrl`, `products: List<Gate2ShowcaseProduct>` (your card for each product you offer; Gate2 picks which show, see below), `cabinet: Gate2CabinetConfig?`, `language: String?` (since 1.2.9) |
| `Gate2ShowcaseProduct` | `product: Gate2Product`, `title`, `subtitle`, `imageUrl`, `badge` (e.g. `"NEW"`), `enabled` (`false`: the card is dimmed and does nothing, and has no "My orders" row) |
| `Gate2CabinetConfig` | `onOpenOrders`, `onOpenTravelers`, `onOpenFaq`, `supportWhatsApp`, `supportEmail`. Rows appear only for the callbacks you provide. |
| `Gate2Product` | `ESIM`, `FLIGHTS`, `HOTELS` |

### Which products appear

Since 1.3.0 Gate2 decides which products the screen offers, from the merchant settings it keeps for
you, so a product can be switched on or off without an app release:

- **Shown:** a product the merchant settings list **and** your `products` has a card for. Your card
  supplies its title, subtitle, image and badge; list each product once (only the first card of a
  product is used).
- **Order:** the order Gate2 gives, not the order of your list.
- **Hidden:** a product Gate2 has switched off, even if your list has a card for it, and a product
  your list has no card for. Leave a product out of `products` if your app does not offer it.
- **Loading.** Until the settings arrive, a shimmer fills the card area. An answer loaded earlier in
  the same app process shows at once.
- **Errors.** If the settings cannot be loaded, the screen shows what went wrong (for example "No
  internet connection") and a **Try Again** button instead of the cards, in English, Azerbaijani or
  Russian (the screen's `language`). The back arrow, and "My cabinet" in designs that have it, keep
  working.
- **My cabinet.** The "My orders" rows follow the same list, and update when it arrives while the
  cabinet is open. While the list is still loading, or could not be loaded, there is a row for every
  enabled card in `products`, so a customer can always reach an order they paid for.

Ask Gate2 to switch a product on or off for your merchant. Staging and production are configured
separately, per token.

`Gate2Travel.handleDeepLink` is not affected: a link opens the product it names.

### Images at the top

Since 1.2.9 the images at the top of the screen come from the merchant settings Gate2 keeps for
you (the "main page" images), so you can change them without an app release:

- **One or more images.** Several images become a swipeable carousel that also turns by itself,
  in the order Gate2 lists them.
- **Language.** Images tagged with a language show only in that language; untagged images show in
  every language. Pass the screen's language in `language` (`"en"`, `"az"` or `"ru"`); it also
  becomes the SDK language, as with the products' `start` calls. `null` keeps the current one.
- **Loading.** A shimmer fills the image area until the images arrive. If the request fails, or
  none are configured, the screen shows `promoImageUrl` if you set one (brand designs with their
  own header artwork show that), without an error.
- **Shapes.** The default design shows each image in a wide card (16:7) and crops what does not
  fit. Brand designs with a full-width header show an image whole, over a blurred copy of itself,
  when cropping would cut off too much. Wide images with the important part in the middle suit
  every design.

Ask Gate2 to add, remove or reorder your images.

The rendered design is brand-specific: some brand builds ship a redesigned home with a "My cabinet"
section, others use the default card picker. The API is identical.

`Gate2Travel.handleDeepLink` opens any product's page from a link (search with prefill, orders, one
order, FAQ, saved travelers); see [Deep links](getting-started.md#deep-links). For `onOpenFaq`,
`Gate2TravelSdk.showFaq(activity)` shows the FAQ of every product.

---

**Next:** [Theming](theming.md) · [Troubleshooting](troubleshooting.md) · [API reference](api-reference.md)
