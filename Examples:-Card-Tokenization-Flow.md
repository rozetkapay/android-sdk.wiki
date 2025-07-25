## TokenizationSheet

Class `TokenizationSheet` is used to manage all tokenization processes.

Keys required to perform requests provided by RozetkaPay:
- `widget_key`

### For Jetpack Compose

To integrate the RozetkaPay SDK for tokenization within a Jetpack Compose UI, you can use the following approach. This example demonstrates how to start the tokenization process and handle its results.

```kotlin
val myThemeConfigurator = RozetkaPayThemeConfigurator(
    // customize theme here if needed
)

@Composable
fun TokenizationScreen() {
    val tokenizationSheet = rememberTokenizationSheet(
        onResultCallback = { result ->
            when (result) {
                is TokenizationResult.Complete -> {
                    val tokenizedCard = result.tokenizedCard
                    // card successfully tokenized
                }

                is TokenizationResult.Failed -> {
                    // tokenization failed
                    val (message, error) = result
                }

                TokenizationResult.Cancelled -> {
                    // tokenization was cancelled by user
                }
            }
        }
    )
    Button(onClick = {
        tokenizationSheet.show(
            client = ClientWidgetParameters(
                widgetKey = "rozetka_pay_widget_key",
            ),
             parameters = TokenizationParameters(
                cardFieldsParameters = CardFieldsParameters( // optional
                    cardNameField = FieldRequirement.Optional,
                    emailField = FieldRequirement.Optional,
                    cardholderNameField = FieldRequirement.Optional,
                ),
            ),
            themeConfigurator = myThemeConfigurator,  // optional
        )
    }) {
        Text("Start card tokenization")
    }
}
```

### For classic Android views

You can use the following approach to integrate the RozetkaPay SDK for tokenization within classic Android views. This example demonstrates how to start the tokenization process and handle its results.

```kotlin
class SampleTokenizationActivity :
    ComponentActivity(),
    TokenizationSheetResultCallback {
        
    private lateinit var tokenizationSheet: TokenizationSheet

    private val myThemeConfigurator = RozetkaPayThemeConfigurator(
        // customize theme here if needed
    )

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.tokenization_activity)
        
        tokenizationSheet = TokenizationSheet(this, this)
        
        val button = findViewById<Button>(R.id.tokenization_button)
        button.setOnClickListener {
            tokenizationSheet.show(
                client = ClientWidgetParameters(
                    widgetKey = "rozetka_pay_widget_key",
                ),
                parameters = TokenizationParameters(
                    cardFieldsParameters = CardFieldsParameters( // optional
                        cardNameField = FieldRequirement.Optional,
                        emailField = FieldRequirement.Optional,
                        cardholderNameField = FieldRequirement.Optional,
                     ),
                ),
                themeConfigurator = myThemeConfigurator,  // optional
            )
        }
    }

    override fun onTokenizationSheetResult(result: TokenizationResult) {
        when (result) {
            is TokenizationResult.Complete -> {
                val tokenizedCard = result.tokenizedCard
                // card successfully tokenized
            }

            is TokenizationResult.Failed -> {
                // tokenization failed
                val (message, error) = result
            }

            TokenizationResult.Cancelled -> {
                // tokenization was cancelled by user
            }
        }
    }
}
```

---

## TokenizationForm

`TokenizationForm` is a composable UI component for built-in tokenization, allowing you to embed the tokenization flow directly into your existing Compose UI.

### Parameters

All configuration options available for `TokenizationSheet` are also supported in `TokenizationForm`. Additionally, you can add custom composable content below the button and control the visibility and text of certain elements. All these options are provided via `TokenizationFormParameters`.

### Usage Example

```kotlin

@Composable
fun MyScreen() {
    TokenizationForm(
        client = ClientWidgetParameters(
            widgetKey = "rozetka_pay_widget_key",
        ),
        parameters = TokenizationFormParameters(
            cardFieldsParameters = CardFieldsParameters(  // optional
                cardNameField = FieldRequirement.Optional,
                emailField = FieldRequirement.Optional,
                cardholderNameField = FieldRequirement.Optional,
            ),
            stringResourcesProvider = object: TokenizationStringResourcesProvider{ // optional
                override val saveButtonTitle: String
                    get() = "Save Card"
            },
            showCardFormTitle = false, // optional
            showLegalBlock = true // optional
        ),
        themeConfigurator = RozetkaPayThemeConfigurator(), // optional
        onResult = { result ->
            when (result) {
                is TokenizationResult.Complete -> {
                    val tokenizedCard = result.tokenizedCard
                    // card successfully tokenized
                }

                is TokenizationResult.Failed -> {
                    // tokenization failed
                    val (message, error) = result
                }

                TokenizationResult.Cancelled -> {
                    // tokenization was cancelled by user
                }
            }
        }
    )
}
```

You can place `TokenizationForm` anywhere in your Compose UI tree where you want to provide card tokenization functionality inline, without showing a separate sheet or dialog.

