
### Pay By Card
---

### ExpressCardPay
> **`ExpressCardPay` class allows you to implement payment via CREDIT/DEBIT CARD by following easy steps:**


**Step 1:  Create an instance of `ExpressCardPay`**
```
let expressCardPay = ExpressCardPay()
```


**Step 2:  Create an instance of `ExpressPaySaleOrder`**
```
 /* Required */
let order = ExpressPaySaleOrder(
    id: UUID().uuidString,
    amount: Double("0.10") ?? 0,
    currency: "SAR",
    description: "Test Order"
)
```


**Step 3:  Create an instance of `ExpressPayPayerOptions` (Optional)**
```
/*
Optional
[if you don't want to pass these detail keep it nil ]
*/
let payerOptions = ExpressPayPayerOptions(
    middleName: "Muhammd Iqbal",
    birthdate: Foundation.Date.formatter.date(from: "1987-03-30"),
    address2: "Hyderabad Pakistan",
    state: "Sindh"
) 
```


**Step 4:  Create an instance of `ExpressPayPayer`**
```
/* Required (all fields are mandatory except `options`)*/
let payer = ExpressPayPayer(
    firstName: "Zohaib",
    lastName: "Kambrani",
    address: "Riyadh Olaya KSA",
    country: "SA",
    city: "Riyadh",
    zip: "12271",
    email: "a2zzuhaib@gmail.com",
    phone: "+966500409598",
    ip: "188.54.52.147", // Utils to fetch your public IP -> ExpressPayPublicIP
    options: payerOptions // Optional
)
```


**Step 5: Set order, payer, payerOptions details** to the `ExpressCardPay` instance.
```
expressCardPay
    .set(order: order)
    .set(payer: payer)
```

**Step 6: Set the callbacks** to the `ExpressCardPay` instance to notify you of the different statuses.
> `.on(transactionFailure: @escaping ExpressPaySDK.TransactionCallback)`
_This will be called when the process receives any type of failure during processing payment_  **(must inspect the 'res' before proceeding)**
```
expressCardPay.on(transactionFailure: { res, data in
    <#code#>
})
```

> `.on(transactionSuccess: @escaping ExpressPaySDK.TransactionCallback)`
_This will be called when the process is completed with success status_ **(must inspect the 'res' before proceeding)**
```
expressCardPay.on(transactionSuccess: { res, data in
    <#code#>
})
```

**Step 7.1: Initialize/Start the Card Payment**
> `.initialize(target: UIViewController, onError: @escaping ExpressPaySDK.ErrorCallback, onPresent: (() -> Void)?)`
Facing Issue? [Call/Message](https://wa.me/966500409598) | [Email](mailto:a2zzuhaib@gmail.com)
```
expressCardPay.initialize(
    target: self, // UIViewController
    onError: { err in
        <#code#>
    },
    onPresent: {
        <#code#>
    }
)
```

**Step 7.2: Self-Present Card Payment View Controller**
> `ExpressCardPay.viewController(target: payer: order: transactionSuccess: transactionFailure: onError: onPresent:)`
Facing Issue? [Call/Message](https://wa.me/966500409598) | [Email](mailto:a2zzuhaib@gmail.com)
```
payer.options = payerOptions // (optional)
let vc =  ExpressCardPay.viewController(
    target: self,
    payer: payer,
    order: order,
    transactionSuccess: { res, data in
        <#code#>

    }, transactionFailure: { err, data in
        <#code#>

    }, onError: { err in
        <#code#>

    }, onPresent: {
        <#code#>
    }
)
present(vc, animated: true)
```


