This page describes the ExpressPay iOS SDK CAPTURE Adapter.

## Overview

CAPTURE request is used to submit previously authorized transaction (created by SALE request with parameter auth = Y).

Hold funds will be transferred to Merchants account. 

![](https://github.com/ExpresspaySa/expresspay-android-sdk/blob/master/media/capture.gif)

## CAPTURE

1. The CAPTURE Adapter operation method based on the cardholder data:

```swift
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param payerEmail customer’s email. String up to 256 characters.
 * @param cardNumber the credit card number.
 * @param amount the amount for capture. Only one partial capture is allowed. Numbers in the form XXXX.XX (without leading zeros).
 * @param callback the [ExpressPayCaptureCallback].
 */
func execute(transactionId: String,
             payerEmail: String,
             cardNumber: String,
             amount: Double?,
             callback: @escaping ExpressPayCaptureCallback) -> URLSessionDataTas
```

2. The CAPTURE Adapter operation method based on the hash data:
```swift
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param hash special signature to validate your request to payment platform.
 * @param amount the amount for capture. Only one partial capture is allowed. Numbers in the form XXXX.XX (without leading zeros).
 * @param callback the [ExpressPayCaptureCallback].
 */
func execute(transactionId: String,
             hash: String,
             amount: Double?,
             callback: @escaping ExpressPayCaptureCallback) -> URLSessionDataTask
```
 
3. The `ExpressPayCaptureCallback` results:

| Result | Description |
|-|-|
| `ExpressPayCaptureResult.success` | success result. |
| `ExpressPayCaptureResult.decline` | result with the decline reason. |

#### [Go to CREDITVOID](https://github.com/ExpresspaySa/expresspay-ios-sdk-framework/wiki/CREDITVOID)