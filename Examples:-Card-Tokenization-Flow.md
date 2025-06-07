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