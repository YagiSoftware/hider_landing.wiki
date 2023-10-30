The app normal configuration lets you hide the express checkout payment buttons for new customer (which has not created account, and does not have saved address) :

<img width="847" alt="a0" src="https://github.com/YagiSoftware/hider_landing/assets/3954625/d426fbec-a3a1-4bc1-b6f2-f3251d5bf38e">

This is because the app uses the filled shipping address field, to determine that the customer has already completed the shipping information step, and only show available payment methods after the shipping information is filled.
  
  

If shipping information not filled -> hide all payments method.



If shipping information filled (saved address can also auto fill this before customer reach the shipping information step) -> app shows all payments, which include express checkout payments.


There is a workaround to confirm that the customer has completed the shipping information step, even though they already have a saved address.

## Hide express checkout payments for returning customer (with saved address)

To hide the express checkout payments for returning customer with saved address, you will need to create a placeholder shipping method, 
<img width="1005" alt="aa2" src="https://github.com/YagiSoftware/hider_landing/assets/3954625/a9ff884d-6041-4fd2-b4d5-0e1c6e8f7a6a">

Then in the app, enable the "Enable placeholder shipping method", and input the shipping rate name (exact same like the shipping rate you created in your store shipping setting)

<img width="858" alt="aa" src="https://github.com/YagiSoftware/hider_landing/assets/3954625/b07023c4-204a-4d8a-bc91-237e6625ab0d">

Then the app will automatically make this placeholder shipping rate as the first (default selected) shipping rate in the shipping rate selection list when customer check out, this way, the app can know when a customer has completed the shipping information step and have selected a shipping method. (As the customer have to select another shipping method to proceed)

When the placeholder shipping rate is selected, the app will remove all payment methods, stopping the customer from completing order.

Demo video : [https://www.youtube.com/watch?v=a5vSHIToVQI](https://www.youtube.com/watch?v=a5vSHIToVQI)


By default, Shopify will show "This store isn't accepting payment right now, please come back later" error message when there is no available payment methods, you can change this text to something like "Please select a shipping method" to notify customer to select a shipping method.

<img width="930" alt="translate1" src="https://github.com/YagiSoftware/hider_landing/assets/3954625/2796bb30-2fda-4eaa-a50b-7ba32367da56">

<img width="941" alt="change" src="https://github.com/YagiSoftware/hider_landing/assets/3954625/8bc46703-ec76-4c54-9d82-0afb91cf0b8b">


<img width="650" alt="translate3" src="https://github.com/YagiSoftware/hider_landing/assets/3954625/ec5c0458-36e4-41b4-90b6-503f2abe7635">





