For the new Shopify One Page Checkout, the Yagi Express Payment Hider app has a limitation which it can only show both PayPal express button at the top and the PayPal option at the bottom payment method list, or hide both. The app is unable to only hide the top PayPal express button due to technical limitation, sorry about this.

**But!**

As a workaround, You can create a manual payment method named "PayPal" as a placeholder (not the real PayPal), so that when customer first open the One Page Checkout, they will still see the placeholder "PayPal" method, you can see this [demo video](https://youtu.be/yQ6BDbW_K2I).

Go to your store settings > Payment  
  
![Store Payment Settings](https://user-images.githubusercontent.com/3954625/277181121-73783cbc-7cae-4ec6-a7a1-3db0a871be74.png)

Create a manual payment method 

![Create manual payment method](https://user-images.githubusercontent.com/3954625/277181126-52e1db53-d938-43ab-9201-75f22a5bc9a0.png)

Ensure the payment method name is "**PayPal**" (two P is capitalized)

![PayPal as manual payment method name](https://user-images.githubusercontent.com/3954625/277181128-880b709b-9d67-4caa-8683-5584651b4fd7.png)

## Uninstallation note

If you decide to uninstall the Yagi Express Payment Hider app, please make sure to deactivate / remove the manual payment method "PayPal" first before uninstalling the app. Else the customer will be able to place an order using this manual payment method (which is not the real PayPal).
  
To deactivate it, kindly go to your store Settings > Payment > Manual Payment method,
  
click the "Manage" link beside "PayPal" , and click "Deactivate"

![Manage PayPal manual method](https://user-images.githubusercontent.com/3954625/277181156-8996d7a0-9958-417a-bf8d-df60cf955631.png)

![Deactivate the method](https://user-images.githubusercontent.com/3954625/277181157-a0e68ece-acd7-433e-9e77-ebe711736a2c.png)