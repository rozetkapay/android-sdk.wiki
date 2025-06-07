RozetkaPay SDK supports **batch payments**, which allow customers to pay for multiple orders to different merchants in a single transaction. Each order in a batch will be processed separately, but the payment will be initiated once for all orders. This is useful for marketplaces, aggregators, or any case where a customer pays multiple vendors at once.

---

## Batch Payment Flow

The flow for batch payment is similar to regular payments, but instead of a single merchant order, you pass multiple `Order` items in a `BatchPaymentParameters` object.

The payment flow will guide the user through selecting a card or using a token, and will return one of the possible `BatchPaymentResult` values.

---

## Showing Batch Payment Sheet

To start a batch payment flow, use either `BatchPaymentSheet` (in Activity) or `rememberBatchPaymentSheet` (in Compose). Below are examples for both cases.

---

### Activity example

```kotlin
class BatchPaymentActivity : ComponentActivity() {
    private lateinit var batchPaymentSheet: BatchPaymentSheet

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        batchPaymentSheet = BatchPaymentSheet(
            activity = this,
            callback = ::handlePaymentResult
        )

        // Show sheet
        batchPaymentSheet.show(
            clientAuthParameters = PaymentCredentials.clientParametersProd,
            parameters = BatchPaymentParameters(
                currencyCode = "UAH",
                externalId = "batch-payment-123",
                orders = listOf(
                    BatchPaymentParameters.Order(
                        apiKey = "<merchant_1_api_key>",
                        externalId = "order-123",
                        amount = 10000,
                        description = "Order 1 description"
                    ),
                    BatchPaymentParameters.Order(
                        apiKey = "<merchant_2_api_key>",
                        externalId = "order-456",
                        amount = 20000,
                        description = "Order 2 description"
                    )
                ),
                paymentType = RegularPayment(
                    allowTokenization = true,
                    cardFieldsParameters = CardFieldsParameters()
                )
            )
        )
    }

    private fun handlePaymentResult(result: BatchPaymentResult) {
        when (result) {
            is BatchPaymentResult.Complete -> { /* handle success */ }
            is BatchPaymentResult.Pending -> { /* handle pending */ }
            is BatchPaymentResult.Failed -> { /* handle failure */ }
            BatchPaymentResult.Cancelled -> { /* handle cancel */ }
        }
    }
}
```

---

### Jetpack Compose example

```kotlin
@Composable
fun BatchPaymentScreen() {
    val batchPaymentSheet = rememberBatchPaymentSheet(
        onResultCallback = { result ->
            when (result) {
                is BatchPaymentResult.Complete -> { /* handle success */ }
                is BatchPaymentResult.Pending -> { /* handle pending */ }
                is BatchPaymentResult.Failed -> { /* handle failure */ }
                BatchPaymentResult.Cancelled -> { /* handle cancel */ }
            }
        }
    )

    Button(onClick = {
        batchPaymentSheet.show(
            clientAuthParameters = PaymentCredentials.clientParametersProd,
            parameters = BatchPaymentParameters(
                currencyCode = "UAH",
                externalId = "batch-payment-123",
                orders = listOf(
                    BatchPaymentParameters.Order(
                        apiKey = "<merchant_1_api_key>",
                        externalId = "order-123",
                        amount = 10000,
                        description = "Order 1 description"
                    ),
                    BatchPaymentParameters.Order(
                        apiKey = "<merchant_2_api_key>",
                        externalId = "order-456",
                        amount = 20000,
                        description = "Order 2 description"
                    )
                ),
                paymentType = RegularPayment(
                    allowTokenization = true,
                    cardFieldsParameters = CardFieldsParameters()
                )
            )
        )
    }) {
        Text("Start payment")
    }
}
```

---

## BatchPaymentParameters

Use this class to define all the data required for a batch payment.

```kotlin
data class BatchPaymentParameters(
    val currencyCode: String,
    val externalId: String,
    val callbackUrl: String? = null,
    val paymentType: PaymentTypeConfiguration = RegularPayment(),
    val orders: List<Order>
)
```

### Properties

| Name           | Type                          | Required | Description                                                                 |
|----------------|-------------------------------|----------|-----------------------------------------------------------------------------|
| currencyCode   | `String`                      | Yes      | Currency code in ISO-4217 format (e.g., `UAH`, `USD`)                      |
| externalId     | `String`                      | Yes      | Unique ID of the batch transaction in your system                          |
| callbackUrl    | `String?`                     | No       | Optional backend callback URL to be notified of payment result             |
| paymentType    | `PaymentTypeConfiguration`    | Yes       | Type of payment: `RegularPayment` or `SingleTokenPayment`                  |
| orders         | `List<BatchPaymentParameters.Order>` | Yes | List of individual merchant orders                                          |

---

## Order

Each batch payment must contain one or more orders. Each `Order` represents a payment to a specific merchant.

```kotlin
data class Order(
    val apiKey: String,
    val amount: Long,
    val externalId: String,
    val description: String
)
```

### Properties

| Name         | Type      | Required | Description                                                   |
|--------------|-----------|----------|---------------------------------------------------------------|
| apiKey       | `String`  | Yes      | Merchant API key. Each order can have a different merchant    |
| amount       | `Long`    | Yes      | Amount in the smallest unit of currency (e.g., 100 UAH = 10000) |
| externalId   | `String`  | Yes      | Order ID or other unique identifier                           |
| description  | `String`  | Yes      | Description of order (product names etc.). Cannot be empty.   |

---

## BatchPaymentResult

Result of the batch payment is returned as an instance of the sealed class `BatchPaymentResult`.

```kotlin
sealed class BatchPaymentResult : Parcelable {
    data class Complete(
        val externalId: String,
        val ordersPayments: List<BatchOrderPaymentResult>,
        val tokenizedCard: TokenizedCard?
    ) : BatchPaymentResult()

    data class Pending(
        val externalId: String,
        val ordersPayments: List<BatchOrderPaymentResult>
    ) : BatchPaymentResult()

    data class Failed(
        val ordersPayments: List<BatchOrderPaymentResult>? = null,
        val message: String? = null,
        val error: Throwable? = null
    ) : BatchPaymentResult()

    data object Cancelled : BatchPaymentResult()
}
```

### Result Types

| Type     | Description                                                                                     |
|----------|-------------------------------------------------------------------------------------------------|
| Complete | All orders completed successfully. May return a tokenized card if saved                         |
| Pending  | Payment was created but not completed yet. Final status will be updated via callback or later  |
| Failed   | One or more orders failed. You can inspect `message` and `error` for details                    |
| Cancelled| Payment flow was cancelled by the user                                                          |

---

## Handling Result

Example of handling result after batch payment:

```kotlin
val onResultCallback = { result: BatchPaymentResult ->
    when (result) {
        is BatchPaymentResult.Complete -> {
            Log.d("Batch", "Payment completed with token: ${result.tokenizedCard}")
        }
        is BatchPaymentResult.Pending -> {
            Log.d("Batch", "Payment is pending: ${result.externalId}")
        }
        is BatchPaymentResult.Failed -> {
            Log.e("Batch", "Payment failed: ${result.message}", result.error)
        }
        BatchPaymentResult.Cancelled -> {
            Log.d("Batch", "Payment was cancelled by user")
        }
    }
}
```

---

## Notes

- `description` in each order must not be empty, or an error will be shown.
- You must pass **valid merchant API keys** in `Order.apiKey`.
- Orders are processed independently but paid in one session.
- Use `SingleTokenPayment` if you want to use an already-tokenized card.

---
