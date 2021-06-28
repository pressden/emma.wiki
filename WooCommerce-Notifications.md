This is a living document - add new notifications as found since documentation is sparse.

**Multi Page Notifications**

- If a product is in your cart, then changed so it is no longer valid (e.g. changed from simple to variable product) a message will appear on the next loaded page about the product no longer being valid.

![image](https://user-images.githubusercontent.com/45110062/123686318-ae02c380-d81d-11eb-9d50-8cf88dab205a.png)

**Product Page Notifications**

- Product added to cart

![image](https://user-images.githubusercontent.com/45110062/123686431-cbd02880-d81d-11eb-9cf3-ebc826dd8b1c.png)
- Message about needing product options to be chosen (this appears when you resubmit a page such that it tried to add a product to the cart, after that product has been changed from simple to variable)

![image](https://user-images.githubusercontent.com/45110062/123686250-99bec680-d81d-11eb-9127-94096d7371d1.png)
- Not enough stock notification

![image](https://user-images.githubusercontent.com/45110062/123686674-0a65e300-d81e-11eb-9811-79065cefa8cb.png)

**Cart Page Notifications**
- Cart empty

![image](https://user-images.githubusercontent.com/45110062/123687644-27e77c80-d81f-11eb-8fba-a4b0ed0a609e.png)
- Please enter coupon code (when attempting to submit empty coupon code)

![image](https://user-images.githubusercontent.com/45110062/123686932-52850580-d81e-11eb-86a6-7b56cbc3c523.png)
- Successful coupon code attempt

![image](https://user-images.githubusercontent.com/45110062/123686977-616bb800-d81e-11eb-9fc7-c2e66f854a87.png)
- Invalid coupon code attempt

![image](https://user-images.githubusercontent.com/45110062/123687084-7fd1b380-d81e-11eb-8846-647620e2e98e.png)
- Removing a product from cart

![image](https://user-images.githubusercontent.com/45110062/123687352-d6d78880-d81e-11eb-960c-d2b8c12e31ea.png)
- Update quantity

![image](https://user-images.githubusercontent.com/45110062/123687428-ec4cb280-d81e-11eb-9ce9-742fb74fee04.png)
- Attempted quantity change above available inventory

![image](https://user-images.githubusercontent.com/45110062/123687523-05edfa00-d81f-11eb-8353-7337eb9feac5.png)

**Checkout Page Notifications**
- Coupon entry

![image](https://user-images.githubusercontent.com/45110062/123687738-464d7800-d81f-11eb-9352-cdd187bd49b9.png)
- Invalid coupon code attempt

![image](https://user-images.githubusercontent.com/45110062/123687840-5feebf80-d81f-11eb-91eb-a95c328e2b02.png)
- Successful coupon code attempt

![image](https://user-images.githubusercontent.com/45110062/123687884-6f6e0880-d81f-11eb-9a6a-bc6ad182bfbb.png)
- Required field errors

![image](https://user-images.githubusercontent.com/45110062/123688025-91678b00-d81f-11eb-803c-ad2aefaa6268.png)
- No payment methods available

![image](https://user-images.githubusercontent.com/45110062/123687970-8280d880-d81f-11eb-8815-eb6847c523ca.png)

**My Account > Orders**
- No orders made yet

![image](https://user-images.githubusercontent.com/45110062/123688139-ae9c5980-d81f-11eb-9c92-f7e4efbe1b76.png)

**My Account > Downloads**
- No downloads available yet

![image](https://user-images.githubusercontent.com/45110062/123688220-c4118380-d81f-11eb-9a60-5bbfc864ab90.png)

**Others**
There are a few other places in areas like `My Account` and the `Login Form` that have error messages when you leave required fields blank. All error messages seem to work because they do not have any issues with the `grid` CSS that other notifications that have buttons use.