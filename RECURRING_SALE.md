This page describes the ExpressPay iOS SDK RECURRING_SALE Adapter.

## Overview

Recurring payments are commonly used to create new transactions based on already stored cardholder information from previous operations. 
 
RECURRING_SALE request has same logic as SALE request, the only difference is that you need to provide primary transaction id, and this request will create a secondary transaction with previously used cardholder data from primary transaction. 

![](https://github.com/ExpresspaySa/expresspay-android-sdk/blob/master/media/recurring-sale.gif)

## RECURRING_SALE

1. The RECURRING_SALE Adapter operation method based on the cardholder data:

```swift
/**
 * @param payerEmail customer’s email. String up to 256 characters.
 * @param cardNumber the credit card number.
 * @param auth indicates that transaction must be only authenticated, but not captured.
 * @param callback the [ExpressPaySaleCallback].
 */
func execute(order: ExpressPayOrderProtocol,
             options: ExpressPayRecurringOptions,
             payerEmail: String,
             cardNumber: String,
             auth: Bool,
             callback: @escaping ExpressPaySaleCallback) -> URLSessionDataTask
```

2. The RECURRING_SALE Adapter operation method based on the hash data:

```swift
/**
 * @param hash special signature to validate your request to payment platform.
 * @param auth indicates that transaction must be only authenticated, but not captured.
 * @param callback the [ExpressPaySaleCallback].
 */
func execute(order: ExpressPayOrderProtocol,
             options: ExpressPayRecurringOptions,
             hash: String,
             auth: Bool,
             callback: @escaping ExpressPaySaleCallback) -> URLSessionDataTask
```

Response from Payment Platform is the same as by SALE command, except for the value of the difference parameter "action=RECURRING_SALE".

3. The `ExpressPaySaleCallback` results:

| Result | Description |
|-|-|
| `ExpressPaySaleResult.success` | success result. |
| `ExpressPaySaleResult.decline` | result with the decline reason. |
| `ExpressPaySaleResult.recurring` | result with the recurring parameters. |
| `ExpressPaySaleResult.secure3D` | result with the redirect parameters. |

#### [Go to SALE](https://github.com/ExpresspaySa/expresspay-ios-sdk-framework/wiki/SALE)