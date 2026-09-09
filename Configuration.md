In the RozetkaPay SDK, all UI configuration parameters can be changed with each call of the SDK functions, allowing you to customize the user interface dynamically as needed. However, all business logic configurations, such as validation rules and the API language, are set during initialization and cannot be altered afterward

> For detailed information on UI configuration, including customizing colors, sizes, shapes, texts, and icons, please refer to the UI Configuration page: [UI Configuration](https://github.com/rozetkapay/android-sdk/wiki/UI-Configuration)

## Initialization parameters

```kotlin
class MyApp : Application() {

    override fun onCreate() {
        super.onCreate()

        // Initialize RozetkaPay SDK
        RozetkaPaySdk.init(
            appContext = this,
            mode = RozetkaPaySdkMode.Production,
            enableLogging = false,
            validationRules = RozetkaPaySdkValidationRules(),
            apiLanguage = RozetkaPayLanguage.System
        )
    }
}
```

### appContext

The `appContext` parameter is required and must be the application context. The SDK uses this context internally.

### mode

The `mode` parameter specifies the SDK's operating mode. It can be one of the following:

- `RozetkaPaySdkMode.Production`: Use this mode for production environments. It is the default mode.
- `RozetkaPaySdkMode.Development`: Use this mode for development and testing purposes. This mode should not be used in released applications.

### enableLogging

The `enableLogging` parameter enables or disables logging within the SDK. Logging can be helpful during development to debug issues, but it should be disabled in production to ensure security and performance. The default value is `false`.

### validationRules

The `validationRules` parameter allows you to define custom validation rules for card details. This configuration is set once during initialization and cannot be changed afterward. By default, `RozetkaPaySdkValidationRules` provides a standard set of validation rules.

The following validation parameters can be configured:

#### cardExpirationDateValidationRule

Rule to validate the card expiration date. You can find more examples here: [Examples](https://github.com/rozetkapay/android-sdk/wiki/Examples)


**Ready-to-Use Validation Rules:**

- **`DefaultCardExpirationDateValidationRule`:**
    Validates that the card expiration date is not in the past from the current date.
    
- **`MinimalDateCardExpirationDateValidationRule`:**
    Allows setting a minimal allowed expiration date as a parameter.
    
- **Custom Validation Rules:**
    You can create your own validation rules by implementing the `CardExpirationDateValidationRule` interface to suit your specific requirements.

### apiLanguage

> Available since version `0.3.14`.

The `apiLanguage` parameter controls the language of the localized status descriptions returned by the payment APIs (the `statusDescription` field of `CreatePaymentData`, `CheckPaymentData`, and their batch equivalents). Like the other business logic settings, it is applied once during initialization and cannot be changed afterward. The default value is `RozetkaPayLanguage.System`.

It accepts one of the `RozetkaPayLanguage` values:

- `RozetkaPayLanguage.System`: the default. The language is resolved automatically from the current application/device locale — `English` when the active locale language is `en`, otherwise `Ukrainian`.
- `RozetkaPayLanguage.Ukrainian`: always request Ukrainian status descriptions.
- `RozetkaPayLanguage.English`: always request English status descriptions.

If the backend does not return a localized value for the selected language, the SDK falls back to the default (non-localized) status description. This parameter affects only the API status descriptions; UI texts are localized separately (see [UI Configuration](https://github.com/rozetkapay/android-sdk/wiki/UI-Configuration)).