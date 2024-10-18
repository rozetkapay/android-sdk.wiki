RozetkaPay SDK offers seamless integration with Google Pay, allowing users to complete payments using their saved cards directly through Google Pay. This integration follows the official Google Pay setup guide, which you can find [here](https://developers.google.com/pay/api/android/guides/setup). The SDK includes all necessary dependencies and AndroidManifest configurations, so no additional setup is required on your part.

## Enabling Google Pay in Payment Flow

To enable Google Pay for a payment, you need to pass an instance of `GooglePayConfig` to the `PaymentParameters` object when initiating the payment flow. The `GooglePayConfig` allows you to configure the integration for both test and production environments.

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
        token = "auth_token"
    ),
    parameters = PaymentParameters(
        amountParameters = PaymentParameters.AmountParameters(
            amount = 10000,  // 100.00 UAH
            currencyCode = "UAH"
        ),
        orderId = "unique_order_id",
        
        googlePayConfig = GooglePayConfig.Production(
            merchantId = "your_merchant_id",  // gateway_merchant_id
            merchantName = "Your Merchant Name"
        )
    )
)
```

### Important Notes

- **Test vs Production**: Ensure that you use the test configuration only for testing purposes. It should not be included in production builds.
- **Merchant ID**: The `merchantId` (gatewayMerchantId) is a critical part of the Google Pay integration. It must be a unique identifier, which you can obtain from RozetkaPay’s Support team. Using an incorrect or invalid `merchantId` could lead to payment failures.