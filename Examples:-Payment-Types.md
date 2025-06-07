# Supported Payment Types

RozetkaPay SDK supports multiple payment types to cover a wide range of user scenarios — from manual card entry to using saved card tokens or fast checkout options.

Each payment type represents a different strategy for how a payment is performed and what kind of input (if any) the user provides.

---

## 1. `RegularPayment`

This is the standard method for card-based payments and supports both manual card entry and Google Pay.

### Features

- **Card Entry UI** – Users can enter card details directly in the SDK.
- **Tokenization Support** – Card details can optionally be saved and reused in future payments.
- **Google Pay Integration** – Can be enabled as an additional payment option.

### Configuration Fields

- `allowTokenization`: `Boolean`  
  Enables storing the card as a token for reuse (default: `true`).

- `cardFieldsParameters`: `CardFieldsParameters`  
  Customizes which fields are visible (e.g., name, email).

- `googlePayConfig`: `GooglePayConfig?`  
  Enables Google Pay integration if not null.

> Learn more about Google Pay setup:  
> [GooglePay Integration](https://github.com/rozetkapay/android-sdk/wiki/Examples:-GooglePay-Integration)

---

## 2. `SingleTokenPayment`

This method allows users to pay using an existing card token. It’s a seamless, fast option that requires no user interaction.

### Features

- **No UI Required** – Card input is skipped entirely.
- **One-Click Payments** – Great for returning users or recurring transactions.

### Configuration Fields

- `token`: `String`  
  The card token generated from a previous successful payment or created using card tokenization flow

---
