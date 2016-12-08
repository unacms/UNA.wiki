By default UNA has Payment module with PayPal and Stripe integrations in it. This module is used to add subscriptions and single time payments via shopping cart and process accepted payments. For example, default UNA's Permissions (via Paid Levels App) and Market App are integrated with Payment module. So, if you want to sell something in Market or sell Paid membereship levels on your site you need to start from setting up the Payment module.

1. First of all you need to install Payment module via Studio -> Apps Market. 
2. When the module was installed you need to find Payments App in the Studio home page and open it. You may change the default currency for your site there. Also it has 'Site administrator' setting. It's essential to assign some Personal profile as site administratior if you plan to sell Paid membership levels. This profile will be used as seller for paid levels. You may use your Administrator account here.
3. Now you need to go to User End and configure necessary payment providers. You may do it via Account popup -> Orders -> Settings. **Note**. If you decided to use a separate profile for 'Site administrator' described in point #2 then you need to configure payment providers for both sellers (Market seller and Paid Levels seller) separately.
4. On the settings page you may see about six payment providers but currently only two of them are fully functional. They are PayPal and Stripe.

## Configuring PayPal:
Open the PayPal slider and take a look at the form parts:
* **Mode.** You may use PayPal in 2 modes (_live _and _test_). If you want to test payments on your site before going live you need to select _test_ mode and enter your sandbox email address in the last field of the form (**Sandbox**). If you are ready to go live, select _live_ mode. In this mode sandbox email is not needed.
* **Business**. You need to specify your PayPal email address here.
* **Process type**. You may use one of three types here. They are _Direct_, _PDT_ and _IPN_. The easiest way is to use _Direct_ mode. In this mode you don't need to do any changes in your PayPal account. The second one is _PDT_. If you want to use it, you need to enable PDT in your PayPal account and get a token there. Then you need to put it in the **Identity token** field. This method is more secure then the _Direct_ one. The last one is _IPN_ mode. In this mode you need to configure your PayPal account too. Use URL like the following http://www.your_domain.com/[path_to_una]/m/payment/finalize_checkout/paypal/[number] as notification URL in your PayPal. You may find necessary URL in **Data return URL** field. In this mode PayPal will notify UNA script about processed payment automatically when the payment was completed. It's useful when you have a lot of payments with eCheck or pending payments which are not processed immediately.
* Check **Active** checkbox and save the form. Now you should be able to accept payments via PayPal.
**Note.** Current PayPal integration allows to accept Single Time payments only.

## Configuring Stripe:
Open the Stripe slider and take a look at the form parts:
* **Mode.** You may use Stripe in 2 modes (_live _and _test_). If you want to test payments on your site before going live you need to select _test_ mode and enter your Public and Secret test keys in **Public Key (test)** and **Secret Key (test)** fields accordingly. If you are ready to go live, select _live_ mode and fill in **Public Key (live)** and **Secret Key (live)** fields. In this mode test keys are not needed.
* Check **Enable amount checking** checkbox if you don't plan to change payments, subscriptions or use coupons, discounts directly via your Stripe account.
* Check **Enable SSL** checkbox if your site has SSL certificate. It's recommended to use SSL to reduce the number of rejected payments.
* Check **Active** checkbox and save the form. Now you should be able to accept payments via Stripe.
**Note.** Stripe integration allows to accept both Single Time and Subscription payments.
