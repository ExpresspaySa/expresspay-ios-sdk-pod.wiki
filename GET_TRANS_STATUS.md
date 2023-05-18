This page describes the ExpressPay iOS SDK GET_TRANS_STATUS Adapter.

## Overview

Gets order status from Payment Platform.

![](https://github.com/ExpresspaySa/expresspay-android-sdk/blob/master/media/get-trans-status.gif)

## GET_TRANS_STATUS

1. The GET_TRANS_STATUS Adapter operation method based on the cardholder data:

```swift
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param payerEmail customer’s email. String up to 256 characters.
 * @param cardNumber the credit card number.
 * @param callback the [ExpressPayGetTransactionStatusCallback].
 */
func execute(transactionId: String,
             payerEmail: String,
             cardNumber: String,
             callback: @escaping ExpressPayGetTransactionStatusCallback) -> URLSessionDataTask
```

2. The GET_TRANS_STATUS Adapter operation method based on the hash data:

```swift
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param hash special signature to validate your request to payment platform.
 * @param callback the [ExpressPayGetTransactionStatusCallback].
 */
func execute(transactionId: String,
             hash: String,
             callback: @escaping ExpressPayGetTransactionStatusCallback) -> URLSessionDataTask
```
 
3. The `ExpressPayGetTransactionStatusCallback` results:

| Result | Description |
|-|-|
| `ExpressPayGetTransactionStatusResult.success` | success result. |

#### [Go to GET_TRANS_DETAILS](https://github.com/ExpresspaySa/expresspay-ios-sdk-framework/wiki/GET_TRANS_DETAILS)