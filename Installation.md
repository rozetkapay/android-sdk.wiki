To integrate the RozetkaPay SDK into your Android app, follow the steps below. Ensure your project meets the minimum requirements and add the necessary dependencies to your project.

# Installation

## Requirements

Before integrating RozetkaPay, make sure your project meets the following requirements:

- **Minimum SDK Version:** 23 (Android 6.0)

## Dependencies

### 1. Preconditions

We use GitHub Packages to store our dependencies. You should add this repository to your project's repositories to gain access to these dependencies. 

This repository is available only for authorized GitHub users, but since the project is public, any GitHub account will suffice. Here are instructions on how to create a personal access token for your GitHub account: [Managing your personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens). Your token should have permission for `read:packages`.

> [!IMPORTANT]
> We do not recommend storing your username and token in the project in plain view. Instead, you can use environment variables or a properties file, or a combination of both, as shown in the example below:
> ```kotlin
> val githubProperties = File(rootDir, "github.properties").let { file ->
>     Properties().apply {
>         if (file.exists()) file.inputStream().use { load(it) }
>     }
> }
> credentials {
>     username = githubProperties["github_user"] as String? ?: System.getenv("GITHUB_USER")
>     password = githubProperties["github_token"] as String? ?: System.getenv("GITHUB_TOKEN")
> }
> ```
> 
> Ensure you add your `github.properties` file to `.gitignore`.

### 2. Add Repository to Your Project

Add the following code to your project's `settings.gradle` (or `settings.gradle.kts`) file in the `repositories` section:

```kotlin
repositories {
	maven {
		url "https://maven.pkg.github.com/rozetkapay/android-sdk"
		credentials {
			username = "<YOUR_GITHUB_USERNAME>"
			password = "<YOUR_PERSONAL_ACCESS_TOKEN>"
		}
	}
}
```

### 3. Add dependency

Add the following dependency to your application's `build.gradle` (or `build.gradle.kts`) file or use `toml`:

```kotlin
implementation("com.rozetkapay:sdk:{version}")
```

Number of the last version of the library you can find here [Releases](https://github.com/rozetkapay/android-sdk/releases) or here ![GitHub Release](https://img.shields.io/github/v/release/rozetkapay/android-sdk)

## **Jetpack Compose**

RozetkaPay SDK uses Jetpack Compose internally and expects consumers to use a compatible version:

| RozetkaPay SDK versions | Expected Compose BOM version |
| --- | --- |
| 1.0.0 | 2024.06.00 |
|  |  |

# Initialization

Before using any APIs from the RozetkaPay SDK, you must initialize the SDK. This setup should occur as early as possible in your app's lifecycle, preferably within the `onCreate` method of your application's class.

## Initializing RozetkaPay SDK

To initialize the RozetkaPay SDK, call the `RozetkaPaySdk.init()` function using the necessary parameters. This function requires an application context and allows you to configure the SDK's mode and logging options.

## Code Example

Here’s how you can initialize the SDK:

```kotlin
class MyApp : Application() {

    override fun onCreate() {
        super.onCreate()

        // init RozetkaPay SDK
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

## Parameters

- `appContext: Context`: The application context. It should be the context of the app's main application class.
- `mode: RozetkaPaySdkMode`: Optional parameter, `Production` by default, the operational mode of the SDK. Possible values are:
    - `RozetkaPaySdkMode.Production`: Use this mode for live environments and released applications.
    - `RozetkaPaySdkMode.Development`: Use this mode for development and testing only. This mode is not suitable for production apps and should not be included in any released application.
- `enableLogging: Boolean`: Optional parameter, `false` by default, enable or disable logging. Logging can be helpful for debugging during development but should be disabled in production environments to ensure security and performance.
- `validationRules`: Custom validation rules for card details. The default is `RozetkaPaySdkValidationRules()`.
- `apiLanguage: RozetkaPayLanguage`: Optional parameter, `RozetkaPayLanguage.System` by default (available since `0.3.14`). Sets the language of the localized status descriptions returned by the payment APIs. Possible values are:
    - `RozetkaPayLanguage.System`: resolves the language from the current app/device locale (`English` for `en`, otherwise `Ukrainian`).
    - `RozetkaPayLanguage.Ukrainian`: always use Ukrainian.
    - `RozetkaPayLanguage.English`: always use English.

    See [Configuration](https://github.com/rozetkapay/android-sdk/wiki/Configuration#apilanguage) for details.