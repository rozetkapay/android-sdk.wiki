# RozetkaPay SDK Documentation

RozetkaPay SDK simplifies the process of integrating payment flows into your application. The primary class used to manage payments is `PaymentSheet`. To initiate a payment, you must provide authentication information and specific payment parameters.

> UI representation of payment flow can be found here:  
> [Payment flow](https://github.com/rozetkapay/android-sdk/wiki/Payments-Flow)

---

## Client Authentication

To authenticate the client, you need to pass an instance of the `ClientAuthParameters` class. This class contains the following fields:

- **Authentication token** – a base64-encoded string composed of the login and password, separated by a colon (`:`). For more information, refer to: https://cdn.rozetkapay.com/public-docs/index.html#section/Authorization
- **Widget key** – key used for tokenization processes (payment cannot proceed without it).

> **Important:**  
> The login and password required for generating the authentication token should be provided by our support team.

---

## Payment Parameters

Payment configuration is encapsulated in the `PaymentParameters` class.

### Key Fields

- **`amountParameters`** – Specifies the payment amount in the smallest currency units (e.g., coins for UAH) and the ISO-4217 currency code.
- **`externalId`** – Unique external ID of the payment in your system (e.g., order ID).
- **`callbackUrl`** – (Optional) A URL to be called once the payment is complete.
- **`paymentType`** – A polymorphic configuration describing the payment behavior (see next section).

---

## Payment Types (`paymentType`)

The `paymentType` field defines **how** the payment will be executed. It is a `sealed interface` designed for extensibility. Currently supported types:

### 1. `RegularPayment` (default)

Used for traditional card entry and Google Pay-based flows.

**Fields:**
- `allowTokenization` – Whether to tokenize the card during payment (default: `true`).
- `cardFieldsParameters` – Customize card fields (e.g., show/hide email or name fields).
- `googlePayConfig` – Optional. If `null`, Google Pay will be disabled.

    > More about GooglePay configuration and how to use it is available here [GooglePay Integration](https://github.com/rozetkapay/android-sdk/wiki/Examples:-GooglePay-Integration)

### 2. `SingleTokenPayment`

Used when paying with a saved card token. No card entry will be presented to the user.

**Fields:**
- `token` – Card token to use.

> Note: This architecture is future-ready. Expect additional `PaymentTypeConfiguration` variants like Apple Pay, recurring billing, and others.

---

### `PaymentResult` Statuses

When performing a payment the result of the payment process is delivered via a callback. This result is encapsulated in the `PaymentResult` sealed class, which can have one of the following statuses:

**`PaymentResult.Cancelled`**

- **Description:** Indicates that the user has canceled the payment process before completing it.

**`PaymentResult.Failed`**

- **Description:** Indicates that the payment attempt failed due to an error. The failure could be due to various reasons such as insufficient funds, network issues, or other transaction errors.
- **Details Provided:**
    - `paymentId`: The unique identifier for the payment attempt, can be null.
    - `message`: An optional message providing more information about the failure.
    - `error`: The underlying exception or error that caused the failure.

**`PaymentResult.Complete`**

- **Description:** Indicates that the payment was successful.
- **Details Provided:**
  - `externalId`: The original identifier passed by your system during the payment request.
  - `paymentId`: The unique identifier of the processed payment.
  - `tokenizedCard`: (Nullable) If card tokenization was enabled and successful, this field contains the tokenized card details for storing and reusing the card in the future.

**`PaymentResult.Pending`**

- **Description:** Indicates that the payment process is still pending. This status occurs when the SDK cannot retrieve a definitive result from the bank or payment processor within a certain period (typically after 30 seconds). In such cases, the client must manually check the payment status using the provided `externalId` later.
- **Details Provided:**
  - `externalId`: The original identifier passed by your system during the payment request.
  - `paymentId`: The unique identifier of the processed payment.

---

## Jetpack Compose Integration

To integrate the payment flow in a Jetpack Compose UI, you can use the `PaymentSheet` class to handle the payment process. When working with Jetpack Compose, it's essential to use the `rememberPaymentSheet` function to create and retain an instance of `PaymentSheet`. This ensures that the `PaymentSheet` is properly managed within the Compose lifecycle.

The following example demonstrates how to set up a payment flow, including handling different payment outcomes such as success, failure, or cancellation.

```kotlin

val myThemeConfigurator = RozetkaPayThemeConfigurator(
    // customize theme here if needed
)

@Composable
fun PaymentScreen() {

    // create and remember the PaymentSheet instance
    val paymentSheet = rememberPaymentSheet(
        onResultCallback = { result ->
            when(result) {
                PaymentResult.Cancelled -> {
                    // handle cancelled payment
                }
                is PaymentResult.Failed -> {
                    // handle failed payment
                    val (paymentId, message, error) = result
                }
                is PaymentResult.Complete -> {
                    // handle successful payment
                    val (externalId, paymentId) = result
                }
                is PaymentResult.Pending -> {
                    // andle the case where the payment is still pending
                    val (externalId, paymentId) = result
                }
            }
        }
    )

    Button(onClick = {
        paymentSheet.show(
            clientAuthParameters = ClientAuthParameters(
                token = "auth_token",  // replace with your actual token
                widgetKey = "widget_key" // replace with your actual widget key
            ),
            parameters = PaymentParameters(
                amountParameters = PaymentParameters.AmountParameters(
                    amount = 10000,  // 100.00 UAH
                    currencyCode = "UAH"
                ),
                externalId = "unique_external_id",  // replace with your unique external id, order id can be used for example
                paymentType = RegularPayment(
                    allowTokenization = false,
                    cardFieldsParameters = CardFieldsParameters(
                        cardholderNameField = FieldRequirement.Optional
                    ),
                    googlePayConfig = GooglePayConfig.Production(
                        merchantName = "merchant_name", // replace with your actual merchant name
                        merchantId = "merchant_id", // replace with your actual merchant ID
                    )
                )
            ),
            themeConfigurator = myThemeConfigurator
        )
    }) {
        Text("Start payment")
    }
}
```

---

## Classic Android Views Integration
 
For applications using traditional Android Views, the `PaymentSheet` class is the core component for managing the payment process. Here's how you can implement the payment flow within an Android activity using standard views.

```kotlin

class SamplePaymentActivity :
    ComponentActivity(),
    PaymentResultCallback {

    private lateinit var paymentSheet: PaymentSheet

    private val myThemeConfigurator = RozetkaPayThemeConfigurator(
        // customize theme here if needed
    )

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.payment_activity)

        // initialize the PaymentSheet instance
        paymentSheet = PaymentSheet(this, this)

        val button = findViewById<Button>(R.id.payment_button)
        button.setOnClickListener {
            paymentSheet.show(
                clientAuthParameters = ClientAuthParameters(
                    token = "auth_token",  // replace with your actual token
                    widgetKey = "widget_key" // replace with your actual widget key
                ),
                parameters = PaymentParameters(
                    amountParameters = PaymentParameters.AmountParameters(
                        amount = 10000,  // 100.00 UAH
                        currencyCode = "UAH"
                    ),
                    externalId = "unique_external_id",  // replace with your unique external id, order id can be used for example
                    paymentType = RegularPayment(
                        allowTokenization = false,
                        cardFieldsParameters = CardFieldsParameters(
                            cardholderNameField = FieldRequirement.Optional
                        ),
                        googlePayConfig = GooglePayConfig.Production(
                            merchantName = "merchant_name", // replace with your actual merchant name
                            merchantId = "merchant_id", // replace with your actual merchant ID
                        )
                    )
                ),
                themeConfigurator = myThemeConfigurator
            )
        }
    }

    override fun onPaymentResult(result: PaymentResult) {
        when (result) {
            PaymentResult.Cancelled -> {
                // handle cancelled payment
            }
            is PaymentResult.Failed -> {
                // handle failed payment
                val (paymentId, message, error) = result
            }
            is PaymentResult.Complete -> {
                // handle successful payment
                val (externalId, paymentId) = result
            }
            is PaymentResult.Pending -> {
                // handle the case where the payment is still pending
                val (externalId, paymentId) = result
            }
        }
    }
}

```