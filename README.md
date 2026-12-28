# Paysum for Invision Community

A hosted checkout gateway for one-time Commerce invoices in Invision Community 4.7.

```sh
tar -cf paysum-invision.tar -C applications/paysum Application.php Checkout.php data extensions hooks modules
```

Install the archive in the AdminCP under **System → Applications**. Add Paysum as a Commerce payment method and enter your API key and webhook signing secret. Test an invoice before enabling the gateway for members.

## Verify the first invoice

Keep the Commerce transaction ID alongside the Paysum session ID. The gateway looks for a client reference in the form `ips:<transaction ID>`. It checks the signed completion event and retrieves the session to compare its reference, currency and amount with the pending transaction.

If an invoice stays open, check the [webhook setup](https://docs.paysum.io/webhooks) and [review the payment record](https://help.paysum.io/help/orders) before creating another invoice. Keep API keys, signing secrets and customer details out of public issue reports.
