RozetkaPay SDK offers seamless integration with Google Pay, allowing users to complete payments using their saved cards directly through Google Pay. This integration follows the official Google Pay setup guide, which you can find [here](https://developers.google.com/pay/api/android/guides/setup). The SDK includes all necessary dependencies and AndroidManifest configurations, so no additional setup is required on your part.

## Enabling Google Pay in Payment Flow

To enable Google Pay for a payment, you need to pass an instance of `GooglePayConfig` to the `RegularPayment` object when initiating the payment flow. The `GooglePayConfig` allows you to configure the integration for both test and production environments.

### Key Components:

- `GooglePayConfig.Test` - test configuration:

    > This configuration should only be used for testing and not in production applications.

    - `merchantId`: The merchant identifier for the RozetkaPay gateway in the Google Pay environment.
    - `merchantName`: Your merchant name, defaults to "RozetkaPay Test Merchant" for test purposes.
    - `gateway`: GooglePay gateway name, default value provided, but can be changed for test purposes
    
- **Production Configuration**:
    
    > Used only in the production environment. More about using GooglePay in a production environment can be found [here](https://developers.google.com/pay/api/android/guides/test-and-deploy/publish-your-integration)
    
    - `merchantId`: Same as *gatewayMerchantId*. The merchant identifier provided by RozetkaPay. The `merchantId` is a unique identifier that can be obtained from our Support team.
    - `merchantName`: The name of your business as it should appear in Google Pay.

### Usage Example

Here’s an example of how to pass the `GooglePayConfig` when initiating a payment:

```kotlin
paymentSheet.show(
    clientAuthParameters = ClientAuthParameters(
        token = "auth_token", 
        widgetKey = "widget_key" 
    ),
    parameters = PaymentParameters(
        amountParameters = PaymentParameters.AmountParameters(
            amount = 10000, 
            currencyCode = "UAH"
        ),
        externalId = "unique_external_id",  
        paymentType = RegularPayment(
            allowTokenization = false,
            googlePayConfig = GooglePayConfig.Production(
                merchantName = "merchant_name", // replace with your actual merchant name
                merchantId = "merchant_id", // replace with your actual merchant ID
            )
        )
    )
)
```

### Important Notes

- **Test vs Production**: Ensure that you use the test configuration only for testing purposes. It should not be included in production builds.
- **Merchant ID**: The `merchantId` (gatewayMerchantId) is a critical part of the Google Pay integration. It must be a unique identifier, which you can obtain from RozetkaPay’s Support team. Using an incorrect or invalid `merchantId` could lead to payment failures.

## Standalone Google Pay Button

By default, Google Pay is offered as one of the options inside the SDK's own payment sheet (see above). If you'd rather place a real, Google-branded Pay button directly in your own app's UI — a product page, a cart screen, etc. — and have it pay immediately on tap, with no card form or method-selection sheet shown first, use the SDK's standalone `GooglePayButton` composable together with the [`GooglePayPayment`](https://github.com/rozetkapay/android-sdk/wiki/Examples:-Payment-Types) payment type.

Tapping this button goes through the exact same flow — including 3DS confirmation — as picking Google Pay from inside a `RegularPayment` sheet; it's simply started already in "Google Pay only" mode.

### `GooglePayButton`

`GooglePayButton` is a pure UI component: it checks Google Pay availability and renders the native button (rendering nothing if Google Pay isn't available on the current device), but it does **not** launch a payment sheet itself. You wire its `onClick` to your own existing `PaymentSheet`/`BatchPaymentSheet`, passing `GooglePayPayment` as the `paymentType`:

```kotlin
val paymentSheet = rememberPaymentSheet(
    onResultCallback = { result ->
        // handle PaymentResult
    }
)

GooglePayButton(
    googlePayConfig = googlePayConfig,
    onClick = {
        paymentSheet.show(
            clientAuthParameters = ClientAuthParameters(
                token = "auth_token",
                widgetKey = "widget_key"
            ),
            parameters = PaymentParameters(
                amountParameters = PaymentParameters.AmountParameters(
                    amount = 10000,
                    currencyCode = "UAH"
                ),
                externalId = "unique_external_id",
                paymentType = GooglePayPayment(
                    googlePayConfig = googlePayConfig,
                )
            )
        )
    }
)
```

The same pattern applies to batch payments — wire `onClick` to `batchPaymentSheet.show(...)` with a `BatchPaymentParameters` whose `paymentType` is `GooglePayPayment`, using `rememberBatchPaymentSheet` instead. See [Batch Payment Flow](https://github.com/rozetkapay/android-sdk/wiki/Examples:-Batch-Payments-Flow) for details on batch payments.

### Parameters

- `googlePayConfig`: `GooglePayConfig`  
  Same `Test`/`Production` configuration described above — used both to check Google Pay availability and to render the button.

- `themeConfigurator`: `RozetkaPayThemeConfigurator` (optional)  
  Pass the same theme configurator you use for `.show(...)` so the button's rounded corners and sizing stay in sync with your sheet's theme.

- `onClick`: `() -> Unit`  
  Called when the user taps the button. This is where you launch your `PaymentSheet`/`BatchPaymentSheet` with `GooglePayPayment`, as shown above.

> If Google Pay isn't available on the user's device, `GooglePayButton` renders nothing, so make sure your layout doesn't depend on the button always being present.
