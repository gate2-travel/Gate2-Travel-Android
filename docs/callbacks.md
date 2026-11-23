# Callbacks and events

[Documentation home](../README.md) · [Getting started](getting-started.md) · [eSIM](esim.md) · [Flights](flights.md) · [Hotels](hotels.md) · [Showcase](showcase.md) · [Troubleshooting](troubleshooting.md)

This page covers every signal the eSIM flow sends to your app: what triggers it, which thread it
arrives on, how many times it can fire and what your code should do with it. Use it to drive your own
navigation, analytics and monitoring.

The behaviour described here is for SDK 1.2.4.

- [At a glance](#at-a-glance)
- [Rules that apply to every callback](#rules-that-apply-to-every-callback)
- [What fires when](#what-fires-when)
- [`onProcessPayment`](#onprocesspayment)
- [`onApiResponse`](#onapiresponse)
- [`onLog`](#onlog)
- [Analytics recipe](#analytics-recipe)
- [Flights and hotels](#flights-and-hotels)

---

## At a glance

`EsimCallbacks` carries five optional callbacks: four are outcomes and one is a per-request stream.
`onLog` is configured once for the whole SDK.

| Callback | Fires when | Thread | Per launch | Closes the SDK screen |
|:--|:--|:--|:--|:--|
| `onProcessPayment(EsimPaymentRequest)` | The user confirmed a plan and the SDK created the order | Main | At most once | Yes, as soon as your callback returns |
| `onComplete()` | The order is confirmed and the user taps **Done** on the confirmation screen | Main | At most once | Yes |
| `onCancel()` | The user leaves without finishing (see [What fires when](#what-fires-when)) | Main | At most once | Yes |
| `onFail(EsimError)` | A launch check failed, or loading or ordering failed | Main, or your calling thread for launch checks | At most once | Yes |
| `onApiResponse(statusCode, errorMessage)` | Every HTTP response the SDK receives while its screen is open | Background (network thread) | Many | No |
| `onLog(SdkLogEntry)` | Every SDK log line at or above your `logLevel` | The thread that logged | Many | No; set once at initialization |

`onProcessPayment`, `onComplete`, `onCancel` and `onFail` are **terminal**: each launch produces at
most one of them.

---

## Rules that apply to every callback

**1. One terminal callback per launch.** Every call to `Gate2Esim.start()`,
`Gate2Esim.resumeAfterPayment()` or `Gate2Esim.showMyEsims()` is a launch. A launch delivers at most
one terminal callback, then the SDK closes its screen and releases the `EsimCallbacks` object. Nothing
reaches that object afterwards, so pass a fresh `EsimCallbacks` to each launch. In particular, the
callbacks you gave `start()` are gone once `onProcessPayment` fires. The result of the purchase
arrives on the callbacks you give `resumeAfterPayment()`.

**2. Never `finish()` your own Activity in a callback.** The eSIM UI runs in its own Activity, and the
SDK closes it for you. The user lands back on the screen that launched it. If you call `finish()` in
`onComplete` or `onCancel`, your app looks like it exits.

**3. Some exits fire no callback at all.**

- System back on the post-payment screen, while the order is being confirmed or on the confirmation
  screen, closes it silently.
- If Android kills your process while the eSIM screen is open, the screen closes on recreation and
  nothing fires. Callbacks live in memory only.

So never wait for a callback to clean up state. The `orderId` and `sessionId` you persisted in
`onProcessPayment` are the source of truth (see
[Store both `orderId` and `sessionId`](esim.md#store-both-orderid-and-sessionid)).

**4. Don't throw from a callback.** Exceptions thrown inside `onApiResponse` and `onLog` are caught
and ignored. Exceptions thrown inside the four terminal callbacks are not caught: they crash your app
like any other main-thread exception.

**5. Annotate the `onFail` parameter.** Write `{ error: EsimError -> … }`, or
`{ message: String -> … }` for the string form. Without the type the call is ambiguous (see
[Callbacks](esim.md#callbacks)).

---

## What fires when

### `Gate2Esim.start()`: the purchase flow

| What happens | Callback |
|:--|:--|
| `sessionId` is blank, the SDK isn't initialized, or the eSIM module isn't enabled for your key | `onFail` immediately, inside the `start()` call. No screen opens |
| The user goes back from the first screen (welcome or destination search) | `onCancel` |
| Loading plans or creating the order fails | `onFail` |
| The user confirms a plan and the order is created | `onProcessPayment`, then the screen closes |

Back presses deeper in the flow, for example from the plan list to the search screen or out of a
bottom sheet, stay inside the SDK and fire nothing.

### `Gate2Esim.resumeAfterPayment()`: after you take the payment

| What happens | Callback |
|:--|:--|
| The SDK isn't initialized or the module isn't enabled. Or `orderId` is blank, longer than 100 characters or contains characters other than `A–Z a–z 0–9 - _`. Or `sessionId` is blank | `onFail` immediately, inside the call. No screen opens |
| The order is confirmed and the user taps **Done** | `onComplete` |
| Confirmation fails and the user taps **Close** on the "Order failed" screen | `onCancel` (**not** `onFail`) |
| The user presses system back while confirming or on the confirmation screen | Nothing (see [rule 3](#rules-that-apply-to-every-callback)) |

When confirmation fails with a retryable error, the "Order failed" screen offers **Start over**,
which tries again up to three times (after 1 s, 2 s and 4 s). After that only **Close** is left.

> **`onCancel` after a payment is not a cancelled purchase.** By the time `resumeAfterPayment()`
> runs, you have already charged the customer. If `onCancel` fires here, treat the outcome as
> *unknown*: keep the `orderId` and `sessionId`, reconcile on your backend or send them to support,
> and don't show the user a "purchase cancelled" message.

### `Gate2Esim.showMyEsims()`: the purchased-eSIMs list

| What happens | Callback |
|:--|:--|
| `sessionId` or `userId` is blank, the SDK isn't initialized, or the module isn't enabled | `onFail` immediately, inside the call. No screen opens |
| The user goes back from the list | `onCancel` |
| Loading the list or an eSIM's details fails | `onFail` |

`onComplete` and `onProcessPayment` never fire from this entry point.

---

## `onProcessPayment`

Fires on the main thread once the SDK has created the order on the Gate2 backend. It receives an
[`EsimPaymentRequest`](esim.md#esimpaymentrequest) with the `orderId`, `sessionId`, `amount`,
`currency` and plan details.

- **Persist `orderId` and `sessionId` first**, durably, before you open any payment UI.
- **Start your payment UI from inside the callback.** The SDK screen closes as soon as your callback
  returns, and the user is back on your Activity.
- `onApiResponse` for this launch stops at this point too.
- When the payment finishes, call `Gate2Esim.resumeAfterPayment()` with the stored IDs and a new
  `EsimCallbacks`. See [Payment](esim.md#payment) for the full sequence.

Without `onProcessPayment`, no purchase can complete.

---

## `onApiResponse`

```kotlin
onApiResponse = { statusCode: Int, errorMessage: String? -> /* … */ }
```

| Argument | Value |
|:--|:--|
| `statusCode` | The HTTP status code of the response |
| `errorMessage` | `null` for a 2xx response. Otherwise the `message` field of the backend's JSON error body, or `"HTTP <code>"` if there isn't one |

- **It runs on a background network thread, inline with the request.** The SDK waits for your
  callback before it uses the response. Keep it fast: no disk or network I/O, and post to the main
  thread before you touch UI.
- **It fires once per HTTP attempt, not once per logical request.** The SDK retries a request after
  a 5xx response or a connection failure, up to 3 times. So you can see one or more 5xx calls followed
  by a 200 for the same request. Requests that create, top up or refund an order are never retried.
- **It doesn't fire when no response arrives** (timeout, no connectivity). Those failures surface
  as `EsimErrorCode.NETWORK_ERROR`: through `onFail` in the purchase flow and "My eSIMs", or on the
  "Order failed" screen after payment.
- **It carries no URL or endpoint.** Use it for health metrics such as error rates and status-code
  counts. For per-endpoint detail, use `onLog` (below).
- **It's active only while that launch's SDK screen is open.** It starts when you launch. It stops at
  the terminal callback, at `onProcessPayment`, or when the screen closes for any other reason. A new
  launch replaces the previous one's `onApiResponse`.

---

## `onLog`

`onLog` isn't part of `EsimCallbacks`. You set it once on `Gate2SdkConfig.Builder` and it receives log
lines from every product:

```kotlin
Gate2TravelSdk.initialize(
    Gate2SdkConfig.builder()
        .context(this)
        .apiKey(BuildConfig.GATE2_ACCESS_TOKEN)
        .logLevel(SdkLogLevel.INFO)
        .onLog { entry: SdkLogEntry ->
            crashReporter.breadcrumb("${entry.level} ${entry.tag}: ${entry.message}")
        }
        .build()
)
```

Each `SdkLogEntry` has `level`, `tag`, `message` and `timestampMs`. Only entries at or above
`logLevel` are delivered. The default `NONE` delivers nothing. Exceptions thrown inside `onLog` are
caught and never crash the SDK.

Entries that are useful as events:

| Level | Message | Meaning |
|:--|:--|:--|
| `DEBUG` | `SDK initialized (v1.2.4)` | `initialize()` succeeded |
| `DEBUG` | `eSIM flow started` | `start()` passed its checks and is opening the screen |
| `DEBUG` | `Resuming eSIM flow after payment` | `resumeAfterPayment()` passed its checks |
| `INFO` | `API <alias> <METHOD> OK\|FAIL <code> (<ms>ms)` | One line per HTTP request, after retries, with a short endpoint alias and its duration |
| `WARN` | `start() failed: …`, `resumeAfterPayment() failed: …`, `showMyEsims() failed: …` | Why a launch was rejected, logged just before `onFail` |

The message text is meant for diagnostics. It can change between versions, so don't parse it to drive
app logic: use the callbacks for that. See [Logging](logging-and-security.md#logging) for log levels
and what to switch off before release.

---

## Analytics recipe

Map each callback to an analytics event. Use a separate event name for each entry point, so that a
cancel before payment and a cancel after payment don't land in the same bucket:

```kotlin
fun purchaseCallbacks(analytics: Analytics, startPayment: (EsimPaymentRequest) -> Unit) =
    EsimCallbacks(
        onProcessPayment = { request ->
            analytics.track("esim_payment_requested", mapOf(
                "order_id" to request.orderId,
                "amount" to request.amount,
                "currency" to request.currency,
                "top_up" to request.isTopUp,
            ))
            startPayment(request)               // persist IDs, then open your payment UI
        },
        onCancel = { analytics.track("esim_purchase_abandoned") },
        onFail = { error: EsimError -> analytics.track("esim_purchase_failed", error.toProps()) },
        onApiResponse = { status, message ->
            if (status >= 400) analytics.track("esim_http_error", mapOf("status" to status, "message" to message))
        },
    )

fun resumeCallbacks(analytics: Analytics, orderId: String) =
    EsimCallbacks(
        onComplete = { analytics.track("esim_purchase_completed", mapOf("order_id" to orderId)) },
        onCancel = { analytics.track("esim_confirmation_unresolved", mapOf("order_id" to orderId)) },
        onFail = { error: EsimError -> analytics.track("esim_resume_failed", error.toProps() + ("order_id" to orderId)) },
    )

private fun EsimError.toProps() = mapOf(
    "code" to code.name,
    "http_status" to httpStatusCode,
    "retryable" to isRetryable,
)
```

| Event | Source | Meaning |
|:--|:--|:--|
| `esim_payment_requested` | `start()` → `onProcessPayment` | Order created; your payment step begins |
| `esim_purchase_abandoned` | `start()` → `onCancel` | The user left before choosing a plan |
| `esim_purchase_failed` | `start()` → `onFail` | Launch rejected, or loading or ordering failed |
| `esim_purchase_completed` | `resumeAfterPayment()` → `onComplete` | Paid, confirmed, the user saw the eSIM details |
| `esim_confirmation_unresolved` | `resumeAfterPayment()` → `onCancel` | Paid but not confirmed: reconcile this order |
| `esim_resume_failed` | `resumeAfterPayment()` → `onFail` | Resume rejected (bad or missing IDs, SDK state) |

`esim_purchase_completed` means the order is done. It doesn't tell you whether the user has installed
the eSIM on the device yet: installing is a separate step on the confirmation screen, and users can
also do it later from "My eSIMs".

Keep personal data out of analytics: `EsimPaymentRequest` also carries `userId` and, for top-ups, the
`iccid`.

---

## Flights and hotels

Flights and hotels have their own callback classes, `FlightCallbacks` and `HotelCallbacks`, with
different signatures. See [Flights › Callbacks](flights.md#callbacks) and [Hotels](hotels.md). The
`onLog` stream above covers every product.
