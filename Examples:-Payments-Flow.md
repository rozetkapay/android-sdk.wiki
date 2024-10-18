RozetkaPay SDK simplifies the process of integrating payment flows into your application. The primary class used to manage payments is `PaymentSheet`. To initiate a payment, you must provide authentication information and specific payment parameters.

> UI representation of payment flow can be found here
> [Payment flow](https://github.com/rozetkapay/android-sdk/wiki/Payments-Flow)


### Client Authentication

To authenticate the client, you need to pass an instance of the `ClientAuthParameters` class. This class contains the authentication token, which is a Base64-encoded string composed of the login and password, separated by a colon (`:`). For more detailed information on authorization, refer to the https://cdn.rozetkapay.com/public-docs/index.html#section/Authorization.

> **Important**  
> The login and password required for generating the authentication token should be provided by our support team.

### Payment Parameters

When starting a payment, you need to provide the necessary payment details via the `PaymentParameters` class. 

**Key Parameters:**

- **`amountParameters`:** Specifies the payment amount in the smallest currency units (e.g., cents for USD, coins for UAH) and the currency code (ISO-4217 format).
- **`orderId`:** A unique identifier for the order in your system.
- **`callbackUrl`:** (Optional) A URL to be called once the payment is complete.
- **`allowTokenization`:** (Optional) Determines whether the card should be tokenized during the payment process. Defaults to `true`.
- **`googlePayConfig`:** (Optional) Configuration for Google Pay. If `null`, Google Pay will be disabled.

    > More about GooglePay configuration and how to use it is available here [GooglePay Integration](https://github.com/rozetkapay/android-sdk/wiki/Examples:-GooglePay-Integration)
    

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
    - `orderId`: The unique identifier for the order.
    - `paymentId`: The unique identifier for the payment.

**`PaymentResult.Pending`**

- **Description:** Indicates that the payment process is still pending. This status occurs when the SDK cannot retrieve a definitive result from the bank or payment processor within a certain period (typically after 30 seconds). In such cases, the client must manually check the payment status using the provided `orderId` later.
- **Details Provided:**
    - `orderId`: The unique identifier for the order.
    - `paymentId`: The unique identifier for the payment.


## For Jetpack Compose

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
                    val (orderId, paymentId) = result
                }
                is PaymentResult.Pending -> {
                    // andle the case where the payment is still pending
                    val (orderId, paymentId) = result
                }
            }
        }
    )

    Button(onClick = {
        paymentSheet.show(
            clientAuthParameters = ClientAuthParameters(
                token = "auth_token"  // replace with your actual token
            ),
            parameters = PaymentParameters(
                allowTokenization = true,
                amountParameters = PaymentParameters.AmountParameters(
                    amount = 10000,  // 100.00 UAH
                    currencyCode = "UAH"
                ),
                orderId = "unique_order_id",  // replace with your unique order ID
            ),
            themeConfigurator = myThemeConfigurator
        )
    }) {
        Text("Start payment")
    }
}
```

## For classic Android views

For applications using traditional Android Views, the `PaymentSheet` class is the core component for managing the payment process. Here's how you can implement the payment flow within an Android activity using standard views.

```kotlin
class SamplePaymentActivity :
    ComponentActivity(),
    PaymentSheetResultCallback {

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
                    token = "auth_token"  // replace with your actual token
                ),
                parameters = PaymentParameters(
                    allowTokenization = true,
                    amountParameters = PaymentParameters.AmountParameters(
                        amount = 10000,  // 100.00 UAH
                        currencyCode = "UAH"
                    ),
                    orderId = "unique_order_id",  // replace with your unique order ID
                ),
                themeConfigurator = myThemeConfigurator
            )
        }
    }

    override fun onPaymentSheetResult(result: PaymentResult) {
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
                val (orderId, paymentId) = result
            }
            is PaymentResult.Pending -> {
                // handle the case where the payment is still pending
                val (orderId, paymentId) = result
            }
        }
    }
}

```