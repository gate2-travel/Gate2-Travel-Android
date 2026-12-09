# Hotels

[Documentation home](../README.md) · [Getting started](getting-started.md) · [eSIM](esim.md) · [Flights](flights.md) · **Hotels** · [Showcase](showcase.md) · [Troubleshooting](troubleshooting.md)

Hotel search, results, hotel detail, room pre-booking, guest details, payment hand-off and
confirmation, plus "My hotels" (booking details and cancellation) and FAQ.

> **Artifact:** `travel.gate2:hotels-<company>:1.2.7` (or `travel-all-<company>`), if Hotels is in
> your agreement. Install and initialize the SDK first: [Getting started](getting-started.md).

- [Launch](#launch)
- [Callbacks](#callbacks)
- [Payment](#payment)
- [My hotels, bookings and FAQ](#my-hotels-bookings-and-faq)
- [What the user sees](#what-the-user-sees)

---

## Launch

```kotlin
import com.gate2.sdk.hotels.Gate2Hotel

Gate2Hotel.start(
    activity         = this,
    sessionId        = sessionId,
    callbacks        = hotelCallbacks,
    userId           = currentUser.id,   // required to place an order
    language         = "en",
    guestNationality = "AZ"              // ISO country code, default "AZ"
)
```

| Parameter | Default | Notes |
|:--|:--|:--|
| `activity`, `sessionId`, `callbacks` | — | As for eSIM; see [Sessions and users](getting-started.md#sessions-and-users) |
| `userId: String?` | `null` | Sent as `X-User-Id`. **Required to place an order:** bookings are per user. |
| `language: String` | `"en"` | Activity locale + `Accept-Language`; built-in strings are English in this version |
| `accentColor: Int` | brand colour | ARGB override for this launch |
| `guestNationality: String` | `"AZ"` | Guests' citizenship (ISO 3166-1 alpha-2), sent with searches and bookings; it affects prices |

---

## Callbacks

```kotlin
import com.gate2.sdk.hotels.HotelCallbacks

val hotelCallbacks = HotelCallbacks(
    onProcessPayment   = { request -> /* required to book; see Payment */ },
    onComplete         = { bookingNumber -> /* booked; may be null */ },
    onCancel           = { /* user backed out. Do NOT finish() your own Activity here */ },
    onFail             = { message -> showError(message) },
    onBookingCancelled = { bookingNumber -> /* the user cancelled a booking: refund it */ }
)
```

| Callback | When |
|:--|:--|
| `onProcessPayment(HotelPaymentRequest)` | The order is created and the SDK screen closes. **Required to book.** |
| `onComplete(bookingNumber: String?)` | The booking is done: confirmed, or accepted and awaiting the hotel's answer. Show the booking number (e.g. `HO-20261203-4F7K2Q`) to the user or support; it may be null. |
| `onCancel()` | The user left the flow, or closed a page opened with `showMyHotels`, `showOrder` or `showFaq` |
| `onFail(message: String)` | An error ended the flow. After a successful payment this includes a booking the hotel refused: **refund that order**. |
| `onBookingCancelled(bookingNumber: String)` | The user cancelled a booking. Cancelling does not refund the payment: refunds (minus any cancellation fee) are yours. |

---

## Payment

Hotels use the same hand-off as eSIM and Flights (see [Payments](getting-started.md#payments)):
nothing is booked until you have taken the payment and called `resumeAfterPayment`.

1. The user picks a room and enters the guests. The SDK creates the order, calls
   `onProcessPayment` with a `HotelPaymentRequest` and finishes its Activity.
2. **Persist `orderId` and `sessionId`**, then take the payment with your provider. Your payment
   backend reports the result (`SUCCEEDED` or `FAILED`) to Gate2 within 15 minutes of the order,
   as set up with Gate2.
3. Call `Gate2Hotel.resumeAfterPayment` with fresh callbacks. The SDK waits until the payment is
   recorded, books the room and waits for the hotel's answer (up to about 3 minutes; a booking
   still unanswered then completes as "awaiting the hotel"), then calls `onComplete` or `onFail`.

```kotlin
data class HotelPaymentRequest(
    val orderId: String,       // pay against this (UUID)
    val sessionId: String,     // pass back on resume
    val userId: String,
    val amount: Double,        // the order's server-side amount is authoritative
    val currency: String,      // normally "AZN"
    val hotelName: String,     // for your payment screen
    val roomName: String,
    val checkIn: String,       // yyyy-MM-dd
    val checkOut: String,      // yyyy-MM-dd
    val nights: Int,
    val rooms: Int,
    val guests: Int,
    val payAtHotel: String?    // paid at the hotel on arrival (e.g. "EUR 6"), not charged now
)

Gate2Hotel.resumeAfterPayment(
    activity  = this,
    orderId   = request.orderId,
    sessionId = request.sessionId,
    callbacks = HotelCallbacks(
        onComplete = { bookingNumber -> /* booked */ },
        onFail     = { message -> /* not booked: refund the order */ }
    ),
    userId    = request.userId
)
```

The room offer behind an order is held for 30 minutes from when the user opened the hotel.
Calling `resumeAfterPayment` again for the same order is safe: an order is never booked twice.

---

## My hotels, bookings and FAQ

These open one page directly, with the same `HotelCallbacks`:

| Call | Opens | `userId` |
|:--|:--|:--|
| `Gate2Hotel.showMyHotels(activity, sessionId, callbacks, userId, language)` | The user's paid and confirmed bookings (upcoming and past), each with its details and, while confirmed, cancellation | **required** |
| `Gate2Hotel.showOrder(activity, sessionId, orderId, callbacks, userId, language)` | One booking (`orderId` from `HotelPaymentRequest`): status, hotel, stay, guests, price, cancellation terms | **required** |
| `Gate2Hotel.showFaq(activity, sessionId, callbacks, language)` | Hotel questions plus the general ones | — |

The empty "My hotels" page offers "Find a hotel", which opens the search: pass `onProcessPayment`
if bookings may start there. Deep links open the same pages: see
[Deep links](getting-started.md#deep-links).

---

## What the user sees

```
Welcome (T&C, first launch only) → Search → Results (sort, filters) → Hotel detail
    → Room pre-book (price re-confirmed) → Guest details → [host payment] → Booking result
```

Check-in and check-out are picked together on one calendar.

---

**Next:** [Showcase](showcase.md) · [Theming](theming.md) · [Troubleshooting](troubleshooting.md)
