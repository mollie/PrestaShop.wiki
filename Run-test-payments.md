The Mollie module enables you to purchase items from your shop in test
mode. This means you can check whether your payment methods work
properly for every possible payment status.

> Apple Pay Direct and Bancontact only work in live mode. This means you must test them
using a real transaction. See [Test Apple Pay Direct](#test-apple-pay-direct) and [Test the Bancontact QR code](#test-the-bancontact-qr-code).

## Test a payment method

1. Log in to PrestaShop and select **Mollie** in the left
navigation panel. This opens the **General settings** configuration tab.

2. Select **Test** in the **Environment** dropdown and click **Save** at the bottom of
the page.

3. Click <img src="https://user-images.githubusercontent.com/98745402/169966846-67409220-2f34-47be-8616-9292d9824e18.png" height="18px" /> **View my shop** in the top navigation bar.

4. Select an item from your shop to run a test payment and click **Add to
cart** > **Proceed to checkout**.

5. Complete the **Personal information** and **Addresses** forms and select a
shipping method.

6. Select the payment method that you want to test.

7. Accept the terms and conditions and click **Place order**. The test payment
page appears.

   <img src="https://user-images.githubusercontent.com/98745402/169967333-795f276b-a7c9-4ec5-bc73-dd46c01f69e6.png" width="300px" />

8. Select the payment status that you want to test and click **Continue**. This takes you to a page that provides information about the payment's status. For example, if you selected **Paid**, the page confirms a
successful payment.


You can follow this procedure to test every payment method and status
separately. For more information about payment statuses, read [Payment
status changes](https://docs.mollie.com/payments/status-changes).

## Test Apple Pay Direct

After adding Apple Pay Direct to your shop, you can check whether it
works using a real transaction.

### Before you start

  - Make sure you're using the Safari browser on a device that supports Apple Pay.
  - Set up your Apple Wallet.

### Check whether Apple Pay Direct works

1. Log in to PrestaShop and select **Mollie** in the left
navigation panel. This opens the **General settings** configuration tab.

2. Select **Live** in the **Environment** dropdown and click **Save** at the bottom of
the page.

3. Click <img src="https://user-images.githubusercontent.com/98745402/169966846-67409220-2f34-47be-8616-9292d9824e18.png" height="18px" /> **View my shop** in the top navigation bar.

4. Select an item from your shop to open its product page.

5. On the product page, click the Apple Pay button next to **Add to cart**.

   <img width="300" alt="1628b75b787e36" src="https://user-images.githubusercontent.com/98745402/169967616-cab28135-17c9-4d03-a1ea-9afe64e4d754.png">

6. Follow the prompts from your device to complete the payment.

## Test the Bancontact QR code

After enabling the Bancontact QR code in your shop, you can check
whether it works using a real transaction.

### Before you start

  - Make sure you have the Bancontact application on your device with an
    active account.

### Check whether the Bancontact QR code works

1. Log in to PrestaShop and select Mollie in the left
navigation panel. This opens the **General settings** configuration tab.

2. Select **Live** in the **Environment** dropdown and click **Save** at the bottom of
the page.

3. Click <img src="https://user-images.githubusercontent.com/98745402/169966846-67409220-2f34-47be-8616-9292d9824e18.png" height="18px" /> **View
my shop** in the top navigation bar.

4. Select an item from your shop to run a test payment and click **Add to cart** > **Proceed to checkout**.

5. Complete the **Personal information** and **Addresses forms** and select a
shipping method.

6. Select **Bancontact**. This opens a window that contains a QR code.

7. Scan the QR code using the Bancontact app on your device.

Follow the prompts from your Bancontact app to complete the payment.