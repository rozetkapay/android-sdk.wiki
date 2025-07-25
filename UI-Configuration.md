# RozetkaPay SDK UI Customization

The RozetkaPay SDK allows you to customize its user interface to match your app’s theme and design preferences. You can configure the following aspects of the SDK’s UI:

- **Colors:** Customize light and dark theme colors.
- **Sizes:** Adjust sizes and shapes for various UI components.
- **Typography:** Configure font family and text styles for titles, subtitles, body, labels, inputs, and legal text.

You can use the class `RozetkaPayThemeConfigurator` to configure UI elements of the SDK. This class contains all possible configurable parameters for the UI.

```kotlin
data class RozetkaPayThemeConfigurator(
    val mode: ThemeMode = ThemeMode.System,
    val lightColorScheme: DomainColorScheme = RozetkaPayDomainThemeDefaults.lightColors(),
    val darkColorScheme: DomainColorScheme = RozetkaPayDomainThemeDefaults.darkColors(),
    val sizes: DomainSizes = RozetkaPayDomainThemeDefaults.sizes(),
    val typography: DomainTypography = RozetkaPayDomainThemeDefaults.typography(),
) : Parcelable
```

# Colors

You can set the color scheme for both light and dark themes to ensure that the SDK integrates seamlessly with your app’s design.

![Colors](https://github.com/user-attachments/assets/79682df4-3f9d-4ac0-983b-4ffb61902ed4)

| Parameter | Description |
| --- | --- |
| `surface` | The background color of the main surface |
| `onSurface` | Base text color on the surface |
| `appBarIcon` | Color of icons in the app bar |
| `title` | Color of the title text |
| `subtitle` | Color of subtitle text |
| `error` | Color used for error messages and error inputs |
| `primary` | The primary color used in the UI (buttons, checkboxes, etc) |
| `onPrimary` | Color of text, icons, or other elements over the primary background |
| `placeholder` | Color of placeholder text |
| `componentSurface` | Background color for components (inputs, blocks, etc) |
| `componentDivider` | Color of dividers between components |
| `onComponent` | Color of text and icons on component backgrounds |

# Sizes and Shapes

You can adjust the sizes and shapes of various UI components to fit your design requirements.

<img width="800" alt="Shapes" src="https://github.com/user-attachments/assets/60aeb3e2-3dad-44d9-8663-4204bad0932a">

| Parameter | Description |
| --- | --- |
| `sheetCornerRadius` | Corner radius for modal sheets |
| `componentCornerRadius` | Corner radius for general UI components |
| `buttonCornerRadius` | Corner radius for buttons |
| `borderWidth` | Width of borders around components |
| `buttonHeight` | Height of main buttons |
| `googlePayButtonHeight` | Height of Google Pay button |
| `inputHeight` | Height of input fields |
| `mainButtonTopPadding` | Top padding for main button |

# Typography

You can customize the font family and text styles for various UI elements to match your app’s branding.

| Parameter | Description |
| --- | --- |
| `fontFamily` | Font family used throughout the SDK |
| `titleTextStyle` | Style for title text (font size, line height, weight) |
| `subtitleTextStyle` | Style for subtitle text |
| `bodyTextStyle` | Style for body text |
| `labelSmallTextStyle` | Style for small labels |
| `labelLargeTextStyle` | Style for large labels |
| `inputTextStyle` | Style for input field text |
| `legalTextTextStyle` | Style for legal/disclaimer text |

# Applying Configuration

To ensure that your theme settings are applied, you must pass the `themeConfigurator` each time you start an SDK operation, such as tokenization or payment.

```kotlin
private val myThemeConfigurator = RozetkaPayThemeConfigurator(
    mode = ThemeMode.Light, // or ThemeMode.Dark, ThemeMode.System
    lightColorScheme = RozetkaPayDomainThemeDefaults.lightColors(
        // customize light colors here
    ),
    darkColorScheme = RozetkaPayDomainThemeDefaults.darkColors(
        // customize dark colors here
    ),
    sizes = RozetkaPayDomainThemeDefaults.sizes(
        // customize sizes here
    ),
    typography = RozetkaPayDomainThemeDefaults.typography(
        // customize typography here
    )
)

@Composable
fun MyScreen() {
    val tokenizationSheet = rememberTokenizationSheet(
        onResultCallback = { result ->
            // TODO: handle tokenization result
        }
    )
    Button(
        onClick = {
            tokenizationSheet.show(
                client = ClientParameters(),
                themeConfigurator = myThemeConfigurator
            )
        }
    ) {
        Text("Start tokenization")
    }
}
```

# Texts and Icons

All text and icons used in the SDK UI are available as Android resources and can be customized in your client application. 

- **Text Resources:** All SDK string resources start with the prefix `rozetka_pay_`. The SDK supports two languages by default: English (as default language) and Ukrainian. If you need to support additional languages, you can add the necessary string resources manually in your client application.
- **Icon Resources:** Icons are also provided as Android resources and can be customized if needed. Ensure that any custom icons align with the overall design and functionality of your app.

> 🗒️ **Note**  
> Customizing texts and icons might affect the consistency and usability of the SDK’s user interface. We recommend using the default resources to ensure a seamless integration with the SDK.

