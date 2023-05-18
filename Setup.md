This page describes the ExpressPay iOS SDK Setup guide.

## 1. Info Setup

You should get the following information from the administrator to begin working with the Payment Platform. 

| Info | Description |
|-|-|
| CLIENT_KEY | Unique key to identifying the account in Payment Platform (used as request parameter) |
| CLIENT_PASS | Password for Client authentication in Payment Platform (used for calculating hash parameter) |
| PAYMENT_URL | URL to request the Payment Platform | 

Where to get this information? Follow the [introduction guide](https://github.com/ExpresspaySa/expresspay-ios-sdk-framework/wiki/Introduction).

## 2. iOS Setup

The ExpressPay iOS SDK credentials are the mirror of the Payment Platform fields. See above.

1. Call the SDK initialization in the `AppDelegate`:

```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    ...
    let credentials = ExpressPayCredential(clientKey: "merchant-client-key",
                                          clientPass: "merchant-client-pass",
                                          paymentUrl: "merchant-payment-url")
    ExpressPaySDK.config(credentials)
    ...
}
```

### One more thing

1. In case the SDK is not initialized the `fatalError("SDK is not configured")` will be thrown.

2. To use the testing environment, please use [test cards](https://github.com/ExpresspaySa/expresspay-ios-sdk-framework/wiki/Testing).

#### [Go to Adapters](https://github.com/ExpresspaySa/expresspay-ios-sdk-framework/wiki/Adapters)
