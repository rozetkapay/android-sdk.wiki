To create custom card expiration date validation rules, you can set the cardExpirationDateValidationRule field inside the validationRules object during the SDK initialization. This allows you to define your own rules for validating card expiration dates, ensuring that they meet your specific requirements.

> You can find more about SDK initialization here [Configuration](https://github.com/rozetkapay/android-sdk/wiki/Configuration)

To implement a custom rule, you need to implement the `CardExpirationDateValidationRule` interface:

```kotlin
fun interface CardExpirationDateValidationRule {
    fun validate(
        currentDate: LocalDate,
        expYear: Int,
        expMonth: Int,
    ): Boolean
}
```

Here is an example of a custom rule implementation that allows only cards expiring in odd months:

```kotlin
class OnlyOddMonthExpirationDateValidationRule : 
	CardExpirationDateValidationRule {
    
    override fun validate(
	    currentDate: LocalDate, 
	    expYear: Int, 
	    expMonth: Int
	  ): Boolean {
        return expMonth % 2 != 0
    }
    
}
```